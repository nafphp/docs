---
title: Deploying applications
---

# Deploying applications

The application you tested locally should reach production with the same
dependency versions. Commit `composer.lock` with the release, then supply
production configuration and persistent storage on the target host.

Point your production web server at `public/` so it can serve the entry point
and static assets while the rest of the project stays private. Keep PHP's
development server for local use.

## Install a tested release

Run [application tests](testing.md) against the lock file. Check PHP 8.3+ and package-specific
extensions on the target. From the deployed project root:

```bash
composer install --no-dev --prefer-dist --no-interaction --optimize-autoloader
composer check-platform-reqs --no-dev
```

Use `composer update` when intentionally changing dependencies in development. Deployment
uses `install` to reproduce the tested lock. Keep CLI in production dependencies when migrations
or workers need it. Attach protected configuration and persistent storage before starting PHP.

## Production configuration

Set `APP_ENV=prod`. Disable PHP `display_errors` and `display_startup_errors` in production,
and protect application/PHP logs. NAF loads `.env.local` instead of `.env` when it exists.
Use the exact value `prod`. Only `dev` enables detailed HTTP diagnostics; unknown or missing
values fail closed. Framework 0.2.14+ also protects bootstrap failures when the process
supplies `prod`; see [Errors and aborting](errors.md#default-output).

Framework 0.2.8+ preserves process environment values over file values. Use `ENV:NAME` references
when configuration may come from the process environment. See [Configuration](configuration.md).
Keep source, dependencies, environment files and private storage outside the document root.

Use HTTPS and configure public application URLs. Behind a TLS-terminating proxy, configure
both trusted addresses and header handling for [sessions](sessions.md#behind-a-proxy).

## Web server routing

Every web server needs the same four rules:

1. Serve the project's `public/` directory as the document root, and nothing above it.
2. Serve existing static files directly.
3. Send every other request to `public/index.php`, keeping the original path and query.
4. Run only `index.php` as PHP, and refuse hidden files except `/.well-known/`, which OAuth
   and OpenID Connect metadata use.

The examples assume the project in `/var/www/my-app` and PHP-FPM listening on
`/run/php/php-fpm.sock`. Replace the host name, paths and socket with your server's values,
and configure TLS separately.

=== "Nginx"

    ```nginx
    server {
        listen 80;
        server_name app.example.com;
        root /var/www/my-app/public;
        index index.php;

        location / {
            try_files $uri $uri/ /index.php?$query_string;
        }

        location = /index.php {
            include fastcgi_params;
            fastcgi_param SCRIPT_FILENAME $document_root/index.php;
            fastcgi_pass unix:/run/php/php-fpm.sock;
        }

        location ~ \.php$ {
            return 404;
        }

        location ~ /\.(?!well-known/) {
            deny all;
        }
    }
    ```

    Consult Nginx's [request routing](https://nginx.org/en/docs/http/ngx_http_core_module.html#try_files)
    and [FastCGI parameters](https://nginx.org/en/docs/http/ngx_http_fastcgi_module.html#fastcgi_param)
    when adapting it.

=== "Apache"

    Requires `mod_dir`, `mod_proxy` and `mod_proxy_fcgi`:

    ```apache
    <VirtualHost *:80>
        ServerName app.example.com
        DocumentRoot /var/www/my-app/public

        <Directory /var/www/my-app/public>
            AllowOverride None
            Require all granted
            DirectoryIndex index.php
            FallbackResource /index.php
        </Directory>

        # Only the front controller runs PHP; requests for other PHP files are refused.
        <FilesMatch "\.php$">
            Require all denied
        </FilesMatch>
        <Files "index.php">
            Require all granted
            SetHandler "proxy:unix:/run/php/php-fpm.sock|fcgi://localhost"
        </Files>

        # Hidden files stay private, except /.well-known/ for OAuth and OpenID metadata.
        <LocationMatch "/\.(?!well-known/)">
            Require all denied
        </LocationMatch>
    </VirtualHost>
    ```

    `FallbackResource` hands requests for nonexistent files to `index.php` while keeping the
    original URL, which NAF uses for routing. On shared hosting without access to the
    virtual host, point the domain at `public/` and put the `FallbackResource /index.php`
    line into `public/.htaccess`; the host must allow `Indexes` overrides. See Apache's
    [`FallbackResource`](https://httpd.apache.org/docs/2.4/mod/mod_dir.html#fallbackresource)
    and [PHP-FPM proxy](https://httpd.apache.org/docs/2.4/mod/mod_proxy_fcgi.html) documentation.

Static files are served directly; other paths reach the front controller. This includes
dynamic assets such as Flow's `/_flow/flow.js`. Validate and reload the configuration using
the server's normal administration procedure. [Flow](flow.md#development-server) has a router
for local PHP servers.

After reloading, check the four rules: the home page and an application route answer from
NAF, an unknown path returns NAF's 404 page, a CSS file is served directly, and requests for
`/.env` or `/composer.json` do not return those files.

## Persistent storage and permissions

Give PHP and worker users write access to the runtime directories they use. Keep source and
dependencies read-only to them where practical. Preserve runtime data between deployments.

| Feature | Storage |
|---|---|
| Logging | `logs/`, or the configured PSR-3 logger |
| Sessions | PHP `session.save_path`, or database session storage |
| SQLite | Database file and writable parent directory |
| File queues | Queue and deadletter directories in [Queues](queues.md) |
| Scheduler | Shared scheduler state when tickers coordinate |
| MCP | `storage/mcp/`, or the configured token store |
| File storage | Configured local disk roots or remote storage |

Local files are not shared automatically across hosts. Choose shared storage or database-backed
services for features used by multiple application servers.

## Database migrations

Review migrations, take an appropriate backup, and run against the intended database. Requires
Database and CLI:

```bash
vendor/bin/naf db:migrate up
```

Do not run `db:migrate down` without `--name` in production: it reverts every applied
migration. MySQL/MariaDB DDL can commit implicitly, leaving partial work after a failure. A code rollback
does not reverse schema changes. Plan compatibility with the previous application release and
recovery using [migration transaction behavior](database.md#migrations-and-transactions).

## Background processes

Supervise [workers](queues.md#running-the-worker), [tickers](scheduling.md#running-the-ticker)
and [WebSocket servers](websocket.md). Restart them after deployments to load new code and
configuration. Scheduling needs a ticker and worker. Jobs must tolerate repeated delivery
when using a driver with at-least-once delivery.

## Verify and recover

Check a public route and unknown route, then exercise a critical flow with test data. Confirm
assets load, errors are sanitized, persistence works and queued jobs execute. Review application
and server logs, worker status and any configured heartbeat files.

Keep the previous release until verification passes. Restore it through the same deployment
mechanism if necessary, accounting for schema and data changes already applied. See
[Troubleshooting](troubleshooting.md) when checks fail.
