---
title: Queues and workers
requires:
  - naf/queue
---

# Queues and workers

After a signup, the visitor may be ready for the next page while your application
still has work to do. With `naf/queue` the request can record a job and return a
response. A separate process, the **worker**, picks up the job and calls `execute()`.

Queue installs CLI. The default driver stores jobs in a writable local directory.
If the worker is stopped, jobs can accumulate there until it starts again. The
example below lets you observe those two steps separately.

```mermaid
flowchart TD
    H["HTTP handler or command"] -- "queue()->push()" --> Q[("Queue storage")]
    Q -- reserve --> W["queue:consume worker"]
    W -- "execute()" --> J["Your job"]
    W -- "attempts exhausted" --> D[("Deadletter")]
    D -- "queue:retry-failed" --> Q
```

## A job

Start from [Your first application](first-app.md), install Queue, and create this file. The
example writes a confirmation to worker output without sending mail or modifying accounts.

```php title="app/Jobs/RecordSignup.php"
<?php

declare(strict_types=1);

namespace App\Jobs;

use Naf\CLI\Core\Output;
use Naf\Queue\Core\QueueJobInterface;

final class RecordSignup implements QueueJobInterface
{
    public function __construct(private array $payload) {}

    public function execute(Output $output): void
    {
        $id = $this->payload['user_id'] ?? null;
        if (!is_int($id) || $id < 1) {
            throw new \InvalidArgumentException('A positive user_id is required.');
        }

        $output->writeLine('Recorded signup for user ' . $id);
    }
}
```

The worker builds the `QueueJobInterface` implementation by calling
`make(RecordSignup::class, $payload)`. The constructor's `array $payload` receives
the queued data. You can also declare [service dependencies](dependency-injection.md#constructor-parameters)
in the constructor.

A job may run much later, so passing a user ID lets the worker load current data
when it needs it. Keep the payload serializable. If the job fails, throw an
exception so the worker can apply its retry policy. Drivers with deadletter
support can retain failed jobs for inspection.

## Queueing it

Create this CLI script to submit the example job:

```php title="bin/enqueue-demo.php"
<?php

declare(strict_types=1);

require dirname(__DIR__) . '/bootstrap.php';

use App\Jobs\RecordSignup;
use function Naf\Queue\queue;

queue()->push(RecordSignup::class, ['user_id' => 42]);
echo "Job queued.\n";
```

Start in the project root with an empty queue and no other worker running.

```bash
composer dump-autoload
php bin/enqueue-demo.php
```

You should see `Job queued.`. At this point the script has stored the job.
Now ask a worker to process one job and exit.

```bash
vendor/bin/naf queue:consume --once
```

The worker prints `Recorded signup for user 42`. Keeping a worker running lets
it pick up future jobs too. In that case, consider
[which services live across jobs](deep-dive/service-lifetimes.md).

## Channels

Channels separate workloads. Add this fragment to a handler or application service after
loading the application:

```php-inline
use App\Jobs\RecordSignup;
use function Naf\Queue\queue;

queue('accounts')->push(RecordSignup::class, ['user_id' => 42]);
```

Run workers for the channels they should consume:

```bash
vendor/bin/naf queue:consume --channel=accounts
vendor/bin/naf queue:consume --channels=default,accounts,thumbnails
```

The unqualified `queue()` uses the default channel. A job in another channel waits until a
worker consumes that channel. Channel support depends on the selected driver.

## Running the worker

```bash
vendor/bin/naf queue:consume
```

| Option | Effect |
|---|---|
| `--once` | Consume at most one available job and exit |
| `--max-jobs=N` | Exit after N processed jobs |
| `--max-runtime=N` | Exit after N seconds |
| `--channel=name` | Consume one channel |
| `--channels=a,b,c` | Consume several channels |
| `--verbose`, `-v` | Print additional worker output |

With `--once`, a failed job or missing job class produces a nonzero exit status. Use this in
CI and operational checks. Supervise persistent workers and bound their lifetime to limit
accumulated memory and stale state. Restart workers after deployments.

```ini
[program:naf-queue]
directory=/var/www/my-app
command=php /var/www/my-app/vendor/bin/naf queue:consume --channels=default,accounts --max-jobs=500
autostart=true
autorestart=true
```

Replace the application path and run the supervisor with access to the same configuration
and storage as the HTTP application. See [Deployment](deployment.md).

### One-off background attempts

`pushAndRun($class, $payload = [])` enqueues a job and launches a detached
`vendor/bin/naf queue:consume --once` process. It always launches the unqualified worker;
it does not pass the queue's selected channel. A named-channel job can therefore remain
queued, and the process can consume an earlier default-channel job instead. Its output
is discarded and the caller does not wait for completion. Use supervised channel-aware
workers for dependable execution and visible failures.

## Jobs that failed

The worker defaults to three attempts with a five-second retry delay. Configure
`queue:max_attempts` and `queue:retry_delay` in `app/config.php` to change these values.
With the file driver, a failed attempt is requeued until the limit, then moved to deadletter
storage. `--once` exits nonzero after one failed attempt even if another attempt remains.
In Queue 0.2.6+, `--verbose` shows the job class, attempt number and exception class.
The file driver also logs exhausted failures.

Inspect the error and correct its cause before retrying exhausted jobs:

```bash
vendor/bin/naf queue:retry-failed
vendor/bin/naf queue:retry-failed --keep
```

`--keep` retains the original deadletter entry. The command has no channel option and calls
`retryFailed()` on the unqualified queue driver. With the default FileDriver, that retries
the default channel only. Channel-specific retries require the driver's `retryFailedFrom()`
API; do not assume an unsupported `--channel` option selects them.

A driver without deadletter support returns an error from this command. Deadletter
inspection and retention are operational responsibilities.

### Inspect and retry a failed database job

Queue 0.2.6+ records a history for [PDO jobs](#the-database-driver-for-more-than-one-machine).
By default the PDO driver keeps failed jobs in `naf_queue_jobs` with `state='failed'`.
Run `$driver->install()` once outside a transaction in a queue database migration
and restart your workers. This adds the `naf_queue_job_attempts` history and indexes
without replacing existing jobs. On an older schema the worker still processes jobs,
but the history starts only after the migration. Earlier attempts cannot be reconstructed.

Find the failed job and inspect its history. Replace `42` with its database ID in both
the second query and the retry command.

```sql
SELECT id, job_class, attempts, created_at, last_error
FROM naf_queue_jobs WHERE state = 'failed' ORDER BY id;

SELECT attempt, started_at, recorded_at, outcome, error, retry_job_id
FROM naf_queue_job_attempts WHERE job_id = 42 ORDER BY id;
```

Check the underlying cause and retry one failed row by its numeric database ID.

```sh
vendor/bin/naf queue:retry-failed --id=42
```

Omit `--id` to retry all eligible failures. With `--keep`, the failed row stays
available for future retries. A successful retry creates a new ready job with a fresh
attempt budget. Its ID appears in the original job's `requeued` event. Follow that ID
to see later failures or a `recovered` event after acknowledgement. If another active job
already holds the same deduplication key, the failed row stays in place. A targeted
command returns a nonzero exit status when it cannot retry that row.

The history stores the original class, payload, creation time, attempt number, start
time when known, and event time as Unix seconds. Outcomes include `retry`, `expired`,
`failed`, `requeued` and `recovered`. Ordinary first-attempt successes leave no history.
The worker counts expired reservations towards `queue:max_attempts`. Custom consumers can
call `$driver->reserve(maxAttempts: 3)` to enforce the same limit. A job that exhausts this budget
after a crash, or a payload that cannot decode to an array, moves to failed storage.
Direct callers receive `Naf\Queue\Drivers\JobDeadletteredException`. The built-in
worker continues to the next job in continuous mode. Repair malformed payloads before retrying.

Use small identifiers in job payloads. Limit access to the history and include it in your
database backup and retention policy. The PDO driver records the exception class and numeric
code by default. For a safe diagnostic such as a failure category, implement
`Naf\Queue\Drivers\QueueFailureDetailsInterface::queueFailureDetails(): string`
on your exception. Return a fixed description without secrets, input data or stack traces.

### Delay automatic retries

By default, the delay stays fixed. In Queue 0.2.6+, set `queue:retry_max_delay` to a
positive number of seconds to enable exponential backoff with jitter for leased jobs.
With `queue:retry_delay` set to 10 and a maximum delay of 60, the first retry waits 5–10 seconds, the second waits
10–20, the third waits 20–40 and later retries wait 30–60. Set the attempt budget
high enough for the retries you want.

## Where the jobs live

The default file driver stores jobs in `storage/queue/` and failed jobs in
`storage/queue/deadletter/`, with channel-specific subdirectories. Preserve these locations
between releases and grant write access to producers and workers. In Queue 0.2.7+ you can
set the failed job directory in configuration. To change the pending directory, use the
[custom binding](#custom-file-locations) below.

Local files are not automatically shared across machines. Queue also ships SQLite and PDO
drivers. Custom drivers implement `QueueDriverInterface`; channel, deadletter and lease
capabilities use additional interfaces.

### Store failed jobs separately

In Queue 0.2.7+, set `queue:deadletters` in `app/config.php`. With the PDO driver,
choose a dedicated table. Merge this entry into your existing configuration.

```php-inline
return [
    'queue' => [
        'deadletters' => 'naf_queue_deadletters',
    ],
];
```

Use up to 63 ASCII letters, digits and underscores, beginning with a letter or underscore.
Run `$driver->install()` outside a transaction in a migration with the same configuration
as the workers. In a standalone migration pass `deadletters: 'naf_queue_deadletters'`
to the `PDODriver` constructor. Restart the workers. Installation moves existing failed
rows with their IDs and leaves ready and reserved jobs in place. A second run collects
inline failures left by old workers.

```sql
SELECT id, job_class, attempts, last_error, failed_at, errors
FROM naf_queue_deadletters ORDER BY id;
```

The `errors` JSON array records failures alongside the original payload. For older jobs
only the last error may be available, with an unknown failure time. The
[retry command](#inspect-and-retry-a-failed-database-job) accepts the same job ID.
The worker uses the original constructor arguments and a fresh attempt budget. Keep
`naf_queue_job_attempts` through recovery so the driver can follow earlier job IDs.
Update backups and monitoring to include the new table.

With FileDriver, use a local directory such as `'deadletters' => 'storage/failed'`.
Relative configuration paths start at the application root. Keep the directory separate
from pending jobs and outside the public web root. An explicit constructor path takes
precedence. The older `queue:deadletterPath` remains a fallback. Each file keeps errors
outside `payload` and returns to its original channel on retry. Limit access to the
files because they can contain exception messages and traces.

Before switching an existing custom table or directory, recover or move its contents.
The installer migrates only inline PDO failures.

### Custom file locations

For example, keep pending and failed jobs in separate application directories. Add this
fragment to root `bootstrap.php`, after Composer autoloading and before `app()->run()`:

```php-inline
use Naf\Queue\Core\Queue;
use Naf\Queue\Drivers\FileDriver;
use function Naf\app;

$container = app()->container();
$container->set(Queue::class, static fn() => new Queue(new FileDriver(
    BASE_PATH . '/storage/jobs/pending',
    BASE_PATH . '/storage/jobs/failed',
)));
```

Create both directories with `mkdir -p storage/jobs/pending storage/jobs/failed` and make
them writable by the producer and worker. The driver adds channel subdirectories itself.
Repeat the enqueue and consume commands above: jobs now pass through `storage/jobs/pending/`;
exhausted failures go to `storage/jobs/failed/`. Run every producer, ticker, worker and retry
command with this same binding. Register it before any service retains a Queue instance;
replacing a binding cannot change an object already held by another service.
If you include `app/schedule.php` from the Scheduling guide, put this binding before that
include: registering a schedule resolves the scheduler, which retains its Queue instance.

### The database driver, for more than one machine

Use `PDODriver` for a queue shared through a database. This fragment belongs in an explicit
installation/migration step, with a configured PDO connection:

```php-inline
use Naf\Queue\Drivers\PDODriver;

(new PDODriver($pdo, 300))->install();
```

Then add the lazy binding to application `bootstrap.php`, before consumers resolve Queue.
The second constructor argument is the lease duration in seconds:

```php-inline
use Naf\Queue\Core\Queue;
use Naf\Queue\Drivers\PDODriver;
use function Naf\app;

$container = app()->container();
$container->set(Queue::class, static fn() => new Queue(
    new PDODriver($container->get(PDO::class), 300),
));
```

With Database 0.2.4+, the configured connection is bound under `PDO::class`. Alternatively,
bind your own connection. Do not create queue tables during every request.

A reserved job remains leased until acknowledgement. After a crash, another worker can reclaim
the job when the lease expires if the attempt budget allows it. The driver rejects
acknowledgements from an obsolete reservation.
Supported database locking prevents two active claims on the same unexpired reservation;
lease expiry can still cause concurrent execution if the first worker continues running.

Claim outside an application transaction. Enqueueing can participate in a caller transaction,
but a job must finish within its lease or renew it. Delivery is at least once: make side
effects tolerate a repeated job. The worker acknowledges after success; custom consumers
must acknowledge their own reservations.

When a business write and its job must succeed together, bind `PDODriver` to the **same PDO
instance** used for the write and call `queue()->push()` before committing that transaction.
Rolling back removes both changes. The default file driver cannot participate in a database
transaction, and using another PDO connection does not make the writes atomic. Do not hold
the transaction open while a worker performs network requests or other slow work.

`PDODriver` also deduplicates pending jobs when their payload includes `_job_id`
(Queue 0.2.4+):

```php-inline
use App\Jobs\RecordSignup;
use function Naf\Queue\queue;

queue()->push(RecordSignup::class, ['user_id' => 42, '_job_id' => 'signup:42']);
```

This uses the job above and the PDO binding in this section. The key is scoped to the job
class; repeating the same class and key keeps the existing job and its original payload.
Choose an ID for one logical operation. A successful acknowledgement deletes the job and
frees the key, so deduplication is not a permanent record of completed work. A crash after an
external effect can still repeat that effect on retry. Use application-level idempotency for
saved replies, payments or other effects that must not be duplicated.

FileDriver uses `_job_id` as a job filename within its channel. Reusing it can replace the
pending file and its payload; it does not keep the original job or scope the key to its
class. File keys must pass `safePath`, so the colon-containing example above is for
`PDODriver`. Do not assume the two drivers have the same duplicate-key semantics.

Set `queue:heartbeat_file` to an application-specific writable path for a worker heartbeat.
Monitor its age together with failures and backlog; it proves polling, not successful jobs.

## Pause jobs during a service outage

Queue 0.2.7+ can leave jobs waiting for a service while other jobs continue. Use the
PDO driver on MariaDB, MySQL, PostgreSQL or SQLite. Run `$driver->install()` to create
`naf_queue_services` and restart your workers. The file and legacy SQLite drivers
reject dependent jobs before removing the message.

For multiple workers, use Queue 0.2.8 or later. Each worker releases the locks for
a blocked class before scanning for another job. This avoids a deadlock between
workers that skip the same service. Upgrading from 0.2.7 only requires updating the
package and restarting workers.

### Match a job to a service

Suppose a mounted catalog file can become unavailable. This job declares its dependency
and reports an outage if the file disappears after reservation.

```php title="app/Jobs/ReadCatalog.php"
<?php

declare(strict_types=1);

namespace App\Jobs;

use Naf\CLI\Core\Output;
use Naf\Queue\Core\QueueJobInterface;
use Naf\Queue\Dependency\DependencyUnavailableException;
use Naf\Queue\Dependency\RequiresService;

#[RequiresService('catalog')]
final class ReadCatalog implements QueueJobInterface
{
    public function execute(Output $output): void
    {
        $stream = @fopen(BASE_PATH . '/storage/catalog.csv', 'rb');
        if (!$stream) {
            throw new DependencyUnavailableException('catalog');
        }

        try {
            if (fgets($stream) === false) {
                throw new \RuntimeException('Expected a catalog header.');
            }
            $output->writeLine('Read catalog header.');
        } finally {
            fclose($stream);
        }
    }
}
```

Use the exact same name in `app/config.php`. Merge the `services` entry into the
existing `queue` settings.

```php-inline
return [
    'queue' => [
        'services' => [
            'catalog' => [
                'probe' => static function (): bool {
                    $file = BASE_PATH . '/storage/catalog.csv';
                    clearstatcache(true, $file);

                    return is_readable($file);
                },
                'interval' => 60,
                'maxConcurrentJobs' => 1,
            ],
        ],
    ],
];
```

After bootstrap, enqueue with `queue()->push(\App\Jobs\ReadCatalog::class)`. With
the file missing, the first attempt opens the circuit. Add a header line to
`storage/catalog.csv`. After the next successful check the worker prints
`Read catalog header.` An empty file is a job error and uses the ordinary retry budget.

Use lowercase service names starting with a letter. Names can include digits, dots,
underscores and hyphens, up to 64 characters. Repeat `#[RequiresService]` for jobs
that need several services. All must be available. The worker reads attributes on
the PHP class, including for jobs inserted by other producers. Payload fields cannot
override them. A missing registration leaves the job queued and produces a configuration
error. Correct the name and restart the workers.

### Choose a probe and recovery policy

A probe can be a zero-argument callback returning a boolean or an implementation of
`Naf\Queue\Dependency\HealthCheckInterface`. `HttpHealthCheck` checks for HTTP 2xx
without following redirects. `TcpHealthCheck` checks whether a port accepts connections.
These checks accept a `timeout` in seconds. Bound any I/O in callbacks yourself and
set the probe lease longer than the timeout.

| Setting | Default | Effect |
|---|---|---|
| `probe` | required | Checks whether the service is available |
| `failureThreshold` | `1` | Consecutive service failures that open the circuit |
| `interval` | `60` | Recovery interval in seconds |
| `maxInterval` | `null` | Optional cap for exponential backoff with jitter |
| `healthInterval` | `0` | Positive seconds enable checks during normal operation |
| `leaseSeconds` | `10` | Exclusive probe lease in seconds |
| `maxConcurrentJobs` | `null` | Optional limit on simultaneous job reservations across classes sharing a service |

A new service starts CLOSED. A declared service outage refunds the current attempt.
Below the failure threshold the affected job waits one interval. A successful job
resets the failure count. While OPEN, the queue skips blocked classes before reserving
work, including manually retried jobs. Delivery still requires idempotent operations.
A network timeout can occur after a remote write has succeeded.

A due recovery check moves the circuit to HALF_OPEN. One worker holds the probe lease.
Another can take over after expiry. A stale response cannot overwrite a newer result.
A successful probe closes the circuit. Other jobs continue throughout recovery.

The worker checks due services before reservation, including while idle. If you already
use a [scheduler](scheduling.md), set `queue:probe_on_reserve` to `false` and call
`$driver->checkServices()` from an independent recurring job. The first scheduled call
at or after the due time runs the check. Keep that job independent of the services
it checks. Run probes outside database transactions.

Read `$driver->serviceStatus()` to see each service's state, outage duration, check
times, failure count, diagnostic code, probe lease and number of blocked due jobs.
One job can contribute to several service counts. Timestamps are Unix seconds.

## Persist a job for later

Queue 0.2.5+ adds `pushAfter()` for drivers implementing
`Naf\Queue\Drivers\DelayedQueueDriverInterface`. The PDO driver supports it; the file,
legacy SQLite and channel drivers do not advertise this optional capability.

After host boot, with the PDO binding above, delay the `RecordSignup` job defined in this
chapter:

```php-inline
use App\Jobs\RecordSignup;
use function Naf\Queue\queue;

queue()->pushAfter(30, RecordSignup::class, [
    'user_id' => 42,
    '_job_id' => 'signup:42',
]);
```

`pushAfter(int $delaySeconds, string $class, array $payload = []): void` persists the job
immediately and makes it eligible after the non-negative delay. Zero is valid. Negative
delays or timestamp overflow throw `InvalidArgumentException`. An unsupported driver throws
`LogicException`; it does not execute immediately or sleep in the worker.

`DelayedQueueDriverInterface` extends `QueueDriverInterface` with
`enqueueAt(string $class, array $payload, int $availableAt): void`. A non-negative Unix
timestamp in the past is immediately eligible. The PDO driver uses its existing
`available_at` column, so no schema migration is needed. Ordinary `push()` remains immediate.

Delayed enqueue participates in the caller's PDO transaction. Rolling back removes the job.
Coalescing retains the first pending job and its original due time; another enqueue with the
same class and `_job_id` does not reschedule it. Other ready work can run while it waits.
Leases, acknowledgements, retries and deadletter recovery retain their existing behavior.
The due time is the earliest reservation time, not a completion deadline.

Use delayed jobs for individual events and [Scheduling](scheduling.md) for recurring checks.
The job must recheck current application state and access when it executes. Queue eligibility
does not cancel business work that has become obsolete.

## Configuration

| Key | Type | Default | Effect |
|---|---|---|---|
| `queue:max_attempts` | int | `3` | Attempt limit including expired PDO reservations in the worker |
| `queue:retry_delay` | int | `5` | Base delay in seconds before retrying a failed job |
| `queue:retry_max_delay` | int | `0` | Positive values enable capped exponential backoff with jitter for leased jobs |
| `queue:heartbeat_file` | string | — | File the worker updates with a timestamp on every polling pass |

## If the result is different

| What you see | What to check |
|---|---|
| Jobs are queued but never run | A worker consumes the job's channel: `queue:consume` reads `default` unless you pass `--channel` or `--channels` |
| A job fails with `RuntimeException` before it starts | Run `composer dump-autoload`, check the class name and namespace, and verify that the job implements `Naf\Queue\Core\QueueJobInterface` |
| A targeted retry exits with an error | Check the numeric ID, the failed state, the JSON payload and any pending job with the same key |
| A job keeps failing, then disappears | It reached `queue:max_attempts` and moved to deadletter storage; inspect it, fix the cause, run `queue:retry-failed` |
| `Cannot write queue heartbeat.` | The directory of `queue:heartbeat_file` exists and is writable for the worker |
| Workers on two machines do not share jobs | The file driver is local; use the [database driver](#the-database-driver-for-more-than-one-machine) |
