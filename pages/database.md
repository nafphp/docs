---
title: Database
requires:
  - naf/database
---

# Database

If you're comfortable writing SQL, you can keep using PDO in a NAF application.
`naf/database` takes care of opening the connection from your configuration and
tracking schema changes through migrations. You can also use its query helpers
or add [ORM](orm.md) when you'd like to work with model objects.

Starting with an empty database? The [SQLite tutorial](recipes/json-api.md#configure-the-database)
takes you from a connection setting to a table and your first saved article.
To use the examples below with your own schema, enable the matching PDO driver
and [configure a connection](#configuration) in `app/config.php`. The migration
commands also need `naf/cli`.

## Getting the connection

If you already have a `users` table, the following query returns its rows as
associative arrays. The plugin uses the schema you provide.

```php-inline
use function Naf\Database\database;

$rows = database()->query('SELECT * FROM users')->fetchAll();
```

The helper returns your configured `PDO` connection, so you can use the usual
query and transaction methods. Its return type is `?PDO`. If the result is `null`,
check that your configuration includes a `database` section.

Since `naf/database` 0.2.4, the plugin also registers the configured connection as
`PDO::class` in the container for constructor injection. Resolving that binding without
database configuration throws `DatabaseException`; the `database()` helper remains nullable.

## Read rows and run transactions

With Database 0.2.6+, inject `Naf\Database\Core\Connection` into a service or call
`Naf\Database\db()`. Both resolve the container's PDO binding. Access it through
`$db->pdo` when you need driver-specific operations. Resolving the wrapper requires a
connection. Existing callers of `database()` still receive the configured PDO or null.

```php-inline
use function Naf\Database\db;

$db = db();
$user = $db->row('SELECT id, name FROM users WHERE id = ?', [42]);
$users = $db->rows('SELECT name FROM users WHERE active = :active', ['active' => 1]);
$count = $db->value('SELECT COUNT(*) FROM users');

$changed = $db->transaction(function () use ($db) {
    return $db->query('UPDATE users SET active = ? WHERE id = ?', [1, 42])->rowCount();
});
```

`query()` prepares and executes SQL and returns the PDO statement. Bind values through
the second argument. Allow-list identifiers such as sort columns separately. `row()` returns
one associative row or null, and `rows()` returns a list, possibly empty. `value()` reads
the first column of the first row. Both missing rows and SQL NULL yield null.

`transaction()` commits and returns the callback result. A thrown error rolls back an
active transaction and propagates. Keep all writes on the same connection. The wrapper
does not nest transactions or create savepoints. Avoid statements that implicitly commit.

## PDO defaults { #two-defaults-that-change-how-you-write-queries }

The connection is created with:

```php-inline
PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION
PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC
```

With Database **0.2.5+**, MySQL also receives `PDO::ATTR_EMULATE_PREPARES => false`.
PostgreSQL and SQLite retain their driver defaults; this MySQL option is not passed to them.
Native prepares keep bound values separate from SQL. Continue to bind all input values and
allow-list dynamic table/column names; identifiers cannot be parameterized.

??? note "Upgrading MySQL queries to Database 0.2.5"

    Use a distinct named placeholder for each occurrence, or positional placeholders.
    Reusing one named placeholder in several positions depends on emulation and is not
    portable to native MySQL prepares. For example, use `:sender` and `:recipient` rather
    than using `:user` twice. See the [PDO prepare contract](https://www.php.net/manual/en/pdo.prepare.php).

**A failed query raises `PDOException`.** If the application can recover, catch
the exception where you have enough context to decide what to do. Otherwise,
let the [error handler](errors.md) handle it. Checking `if (!$stmt)` after a
failed query won't catch an exception.

**Rows use column names as keys.** With the default fetch mode you can read
`$user['name']` directly when a row exists, without repeating `PDO::FETCH_ASSOC`
on each query.

```php-inline
$stmt = database()->prepare('SELECT * FROM users WHERE id = :id');
$stmt->execute(['id' => 1]);      // throws on failure; its bool return is not the row
$user = $stmt->fetch();
```

## Prepared statements { #queries-with-values-in-them }

```php-inline
$stmt = database()->prepare('SELECT * FROM users WHERE email = :email');
$stmt->execute(['email' => $email]);
$user = $stmt->fetch();
```

Here `:email` marks the place for a value. Supplying the address through
`execute()` keeps it separate from the SQL instructions, even if the address
contains a quote. Use either named placeholders or positional `?` placeholders
throughout one statement.

Table names and sort directions are part of the SQL itself. If a visitor can
choose a sort order, map that choice to a fixed list of allowed columns and
directions in your application.

## Transactions

```php-inline
$pdo = database();
$pdo->beginTransaction();

try {
    $pdo->prepare('UPDATE accounts SET balance = balance - :n WHERE id = :from')
        ->execute(['n' => 100, 'from' => 1]);
    $pdo->prepare('UPDATE accounts SET balance = balance + :n WHERE id = :to')
        ->execute(['n' => 100, 'to' => 2]);
    $pdo->commit();
} catch (\Throwable $e) {
    $pdo->rollBack();
    throw $e;
}
```

PDO exceptions enter the `catch` block, which rolls back and rethrows. Production transfer
logic must also validate amounts, authorization and affected rows; a transaction alone does
not enforce those business rules.

## Migrations

A migration records a schema change so another installation can apply the
same change. Its `up()` and `down()` methods receive the PDO connection.
Application migrations may live in `app/Migrations` or `src/Migrations`; both directories
are discovered when present. The commands require the optional CLI package:

```bash
composer require naf/cli
```

### Create a migration

```bash
vendor/bin/naf db:migration:create
```

The command takes no name. It writes `app/Migrations/Migration<timestamp>.php` (always
under `app/`, even in a `src/` layout) with this skeleton:

```php
<?php

declare(strict_types=1);

namespace App\Migrations;

use Naf\Database\Core\AbstractMigration;
use PDO;

class Migration1760000000 extends AbstractMigration
{
    public function up(PDO $connection): void
    {
    }

    public function down(PDO $connection): void
    {
    }
}
```

Fill in both directions. `down()` must undo exactly what `up()` created:

```php-inline
public function up(PDO $connection): void
{
    $connection->exec('CREATE TABLE products (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        name VARCHAR(200) NOT NULL,
        price_cents INTEGER NOT NULL
    )');
}

public function down(PDO $connection): void
{
    $connection->exec('DROP TABLE products');
}
```

You may rename the class and its file to something descriptive, such as
`CreateProductsTable`; keep the class name, file name and namespace consistent. Migrations
are tracked by fully qualified class name and run in file-name order, so keep a sortable
prefix (for example the timestamp) when you rename them. The SQL above uses SQLite syntax;
write the DDL your database expects. The [JSON API tutorial](recipes/json-api.md#create-the-schema-with-a-migration)
shows a complete, tested migration.

### Run and roll back

```bash
vendor/bin/naf db:migrate up       # apply every migration that has not run yet
vendor/bin/naf db:migrate up --name=CreateProductsTable
vendor/bin/naf db:migrate down --name=CreateProductsTable
```

Pass the direction as the positional argument `up` or `down`. `--name` (short `-n`) selects
exactly one migration by class name or file name without `.php`, or by fully qualified class
name; a name that matches nothing or several migrations fails without running anything.

!!! danger "`db:migrate down` without `--name` reverts every applied migration"
    Without `--name`, `down` runs `down()` for **all** applied migrations in reverse order,
    including the tables that plugins contributed (sessions, OAuth, RBAC and others). This
    usually deletes data. Roll back a single migration with `--name`, and take a backup
    before running `down` against a database that matters.

### Plugins bring their own

`app/Migrations` is not the only source. A plugin that needs a table registers its own
directory, so `naf/session` with database storage, `naf/oauth-client` and `naf/oauth-server`
all contribute migrations that `db:migrate up` runs alongside yours.

That is why a fresh install of one of those packages usually ends with a migration step, and
why you do not have to copy anybody's schema into your own migrations folder.

To inspect what would run without applying it, use database 0.2.4+ with an existing migration
tracker:

```php-inline
use Naf\Database\Core\MigrationRunner;
use Naf\Database\Support\MigrationRegistry;
use function Naf\Database\database;

$pdo = database() ?? throw new RuntimeException('Database is not configured.');
$pending = (new MigrationRunner($pdo))->pending(MigrationRegistry::getPaths());
```

`$pending` is a list of fully qualified migration class names in the runner's global order.
Inspection uses the same `shouldRun()` rules as execution. It does not create the tracker,
run migrations or rewrite legacy names; a missing tracker or database error is reported.

### Migrations and transactions

Migrations run in the order every registered path agrees on, are tracked by class name, and
roll back in the reverse of the order they were applied.

How much of that is transactional depends on the engine, and the difference matters when one
fails halfway:

| Engine | Behaviour |
|---|---|
| PostgreSQL, SQLite | schema changes and the tracking happen in one transaction — a failure leaves nothing behind |
| MySQL, MariaDB | DDL commits implicitly, so a failed migration can leave part of its work applied |

Write MySQL migrations so that running them again after a failure is safe. There is no
transaction to undo the statements that already committed.

!!! warning "Do not run migrations inside your own transaction"
    The runner manages its own, and nesting one inside an application transaction leaves the
    tracking and the schema able to disagree with each other.

## Configuration

The `database` array in `app/config.php` selects the driver and connection:

| Key | Type | Default | Effect |
|---|---|---|---|
| `database:driver` | string | `mysql` | `mysql`, `pgsql` or `sqlite`; any other value throws `DatabaseException` |
| `database:host` | string | `127.0.0.1` | Server host (MySQL, PostgreSQL) |
| `database:port` | int | `3306` / `5432` | Server port; the default depends on the driver |
| `database:database` | string | `''`; SQLite `:memory:` | Database name, or the SQLite file path |
| `database:username` | string | `null` | Login name |
| `database:password` | string | `null` | Password; use an `ENV:` reference |
| `database:charset` | string | `utf8mb4` | MySQL connection character set |
| `database:migrationPaths` | list of directories | `[]` | Additional directories scanned for migrations |

Without a `database` array, `database()` returns `null` and migration commands report
`Database connection not found.`

=== "MySQL / MariaDB"

    ```php-inline
    'database' => [
        'driver'   => 'mysql',
        'host'     => '127.0.0.1',
        'database' => 'naf',
        'username' => 'naf',
        'password' => 'ENV:DB_PASSWORD',
        'charset'  => 'utf8mb4',
    ],
    ```

=== "PostgreSQL"

    ```php-inline
    'database' => [
        'driver'   => 'pgsql',
        'host'     => '127.0.0.1',
        'port'     => 5432,
        'database' => 'naf',
        'username' => 'naf',
        'password' => 'ENV:DB_PASSWORD',
    ],
    ```

=== "SQLite"

    ```php-inline
    'database' => [
        'driver'   => 'sqlite',
        'database' => BASE_PATH . '/storage/app.sqlite',   // or ':memory:'
    ],
    ```

Enable the matching PDO extension (`pdo_mysql`, `pdo_pgsql` or `pdo_sqlite`). SQLite takes a
file path instead of a host and defaults to an in-memory database when you give none; its
parent directory must be writable.

An in-memory database lasts only for the connection. Use a persistent file path for data
that must survive requests or process restarts.

Keep credentials in protected environment values. Use `ENV:DB_PASSWORD` in configuration
with framework 0.2.8+ when values may come from the process environment. Direct `$_ENV` reads
only see values in that array. `env()` returns the application environment name.

## Connection errors { #when-the-connection-fails }

A connection that cannot be made throws `Naf\Database\Exceptions\DatabaseException`,
with the generic message `Database connection failed.` (Database 0.2.5+). The original
`PDOException` remains available through `getPrevious()` for protected operator diagnostics;
never send that cause or an exception trace to a client. It happens while the container builds the
connection. The failure appears when a consumer first resolves it; eager resolution during
boot can therefore fail before the first query.

## If the result is different

| What you see | What to check |
|---|---|
| `database()` returns `null`, or `Database connection not found.` | `app/config.php` returns a `database` array |
| `Database connection failed.` | Inspect the previous exception in protected logs; verify the PDO extension, host, port, database and credentials |
| `Invalid connection parameter: …` | Network DSN fields cannot contain semicolons or NUL bytes; keep connection configuration under application control |
| `Unsupported PDO driver: …` | `database:driver` is `mysql`, `pgsql` or `sqlite` |
| `Migration name must select exactly one migration` | The `--name` value matches one class or file name |
| `Applied migration source is missing` | A migration that has run was deleted or renamed; restore it before rolling back |
| `Run migrations outside application transactions.` | Do not call the runner inside your own transaction |
