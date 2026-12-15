---
title: When services are shared
---

# When services are shared

You replace a service in a test. Asking the container for it gives you the new
object, but a report you created earlier still uses the old one. Both results make
sense once you know **when** the report received its dependency.

The same question comes up when several controllers use a shared service, or a
worker handles more than one job. Let's trace what the default NAF container
does with two reports and a setting that changes between them.

## Try it in one process

Start from [Your first application](../first-app.md). Create the `bin/` directory
if needed and add this standalone script. It loads the application's bootstrap
and runs locally, so you can keep the web server running or leave it stopped.

```php title="bin/report-settings.php"
<?php

declare(strict_types=1);

use function Naf\app;

require dirname(__DIR__) . '/bootstrap.php';

final class ReportSettings
{
    public function __construct(public readonly string $currency) {}
}

final class Report
{
    public function __construct(public readonly ReportSettings $settings) {}
}

$container = app()->container();
$container->set(ReportSettings::class, static fn() => new ReportSettings('EUR'));

$first = $container->make(Report::class);
$second = $container->make(Report::class);

echo $first === $second ? 'Same report' : 'Different reports', PHP_EOL;
echo $first->settings === $second->settings ? 'Shared settings' : 'Separate settings', PHP_EOL;

$container->set(ReportSettings::class, static fn() => new ReportSettings('GBP'));
$third = $container->make(Report::class);

echo $first->settings->currency, ' / ', $third->settings->currency, PHP_EOL;
```

Run the script from the project root.

```bash
php bin/report-settings.php
```

Expected output

```text
Different reports
Shared settings
EUR / GBP
```

## Why the first two reports share settings

The first `set()` gives NAF a factory. At this point no report has asked for
settings, so the factory hasn't run yet.

When you call `make(Report::class)`, NAF sees the constructor's `ReportSettings`
type and finds a registration under that class name. It runs the factory, keeps
the result and passes that object to the constructor. The next `make()` builds
a new report and supplies the same settings object. That's why the two identity
comparisons give different answers.

The distinction helps when you choose between `get()` and `make()`.

- `get(ReportSettings::class)` asks for the registered settings. The first lookup
  can invoke the factory. Later lookups reuse the object.
- `make(Report::class)` asks NAF to construct a report. Its dependencies can still
  be shared. Calling `make()` this way leaves `Report::class` unregistered, so a
  subsequent `get(Report::class)` would throw `ServiceNotFoundException`.

If you called `make(ReportSettings::class)` directly, you would be asking for a
fresh instance. Its constructor needs a currency string. Supply that value explicitly
or use the registered settings through `get()`.

## Why the first report keeps EUR

The second `set()` replaces the factory and clears the cached settings for that
key. The next report therefore receives the GBP settings. The first report still
holds the original settings object. It can read the currency without asking
the container for that object again.

This also applies to a dependency several levels down. If a controller holds a
report and the report holds settings, replacing the settings alone leaves the
existing controller and report untouched. In a test, register your replacement
**before building the object you want to exercise**. If you've already built a
shared consumer, make sure the test gets a fresh consumer as well.

## Choose a lifetime that fits the data

Consider where the currency comes from. A single currency configured for an entire
installation can be shared. If each export chooses its own currency, give the export
operation that value when you call it. A worker can then process a EUR export and a
GBP export in sequence without changing any shared settings.

A typical PHP-FPM request starts a new application. A [queue worker](../queues.md)
or a host calling [`handle()` repeatedly](../lifecycle.md#handle-a-supplied-request)
can reuse one application and its container. In those processes, a shared object may
outlive the request or job that first needed it. Check what it holds, including
the objects passed into its constructor.

For the full resolution order, nullable types and explicit arguments, see
[Dependency injection](../dependency-injection.md#constructor-parameters).
[Testing applications](../testing.md) shows where to exercise services on their own
and where a request test gives you more information.
