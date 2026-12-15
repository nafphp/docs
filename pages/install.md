---
title: Installation
---

# Installation

The starter gives you a working website with routes, templates and a form. It's a
useful starting point even if you plan to replace the welcome page right away. You can
check that PHP and Composer are set up correctly before adding your own code.

If you're building a webhook or a JSON service, the [core-only project](#core-only-project)
shows which files you need when you choose the packages yourself. Both approaches use
the same routing and response helpers.

## Requirements

- PHP 8.3 or newer and Composer.
- PHP's JSON extension and, for the starter's form package, `mbstring`.
- A writable project directory. Sessions and logs need writable storage at runtime.

Starter **0.2.5** and later run without PDO. Database-backed
features still need PDO and their database driver.

??? note "Older starter installations"

    Starter 0.2.4 locks Framework 0.2.9, which still requires PDO. Framework 0.2.12 removes
    that core requirement. See [starter versions and updates](#starter-versions-and-updates)
    for the dependency update; adding a database integration still requires its driver.

## Start with the application skeleton

Run these commands from the directory where you keep your projects. The Composer
vendor is `naf`. You'll also see `nafphp` as the organisation name on GitHub.

=== "macOS / Linux"

    ```bash
    composer create-project naf/app nafphp-demo
    cd nafphp-demo
    APP_ENV=dev php -S 127.0.0.1:8000 -t public
    ```

=== "Windows (PowerShell)"

    ```powershell
    composer create-project naf/app nafphp-demo
    cd nafphp-demo
    $env:APP_ENV = "dev"; php -S 127.0.0.1:8000 -t public
    ```

The `-t public` option keeps the rest of the project outside the web root.
`APP_ENV=dev` enables detailed errors for local development. You can also put that
setting in a project-level `.env` file, as in [Your first application](first-app.md).

Open **http://127.0.0.1:8000/**. You should see the NAF welcome page:

![The starter's welcome page with the headline "It works. Now make it yours.", buttons for the first application and a fresh start, and a quote panel](assets/screenshots/starter-welcome.webp){ .screenshot loading=lazy }

The starter includes `naf/framework`, `naf/view` and `naf/form`. Composer also installs
`naf/session` because Form uses it to keep a CSRF token across requests.

Try the form and the JSON request on the welcome page. Both use that token. The form
validates your input without sending or storing a message. The page uses `fetch()` to
show field errors and the JSON response alongside the HTTP status. You can also submit
the form without JavaScript.

If you'd like to see how a setting reaches the page, set `showQuote` to `false` in
`app/config.php` and refresh. The welcome template reads that setting when deciding
whether to include the quote panel. **Start fresh** shows cleanup instructions and
copyable commands. It leaves the files in place.

![The welcome page's two demonstrations: a contact form, and a JSON request for the name Ada that shows HTTP 200 and the response body](assets/screenshots/starter-demos.webp){ .screenshot loading=lazy }

When you're ready, stop the server with Ctrl+C and continue with
[Your first application](first-app.md). You'll keep the starter's setup and give the
home page a new purpose. If you're returning to an older project, check
[starter versions and updates](#starter-versions-and-updates) first.

### If the welcome page does not appear

| What you see | What to try |
|---|---|
| Composer reports a missing PHP extension | Enable the named extension for the PHP binary running Composer; `php --ini` shows its configuration files |
| The server cannot bind port 8000 | Stop the earlier server or use a free port, such as 8001, in both the command and browser URL |
| The browser cannot connect | Keep the terminal running the PHP server open and use the address printed there |
| A PHP error or unexpected page | Confirm this terminal is in `nafphp-demo/` and that the server uses `-t public`; inspect its terminal output |

For more detail, use [Troubleshooting](troubleshooting.md#routing-and-bootstrap). You can
return to installation after resolving the specific error; a new project is usually unnecessary.

## Core-only project

For a service without templates or browser forms, create an empty directory and these files.
This is a separate starting point; do not replace the starter's Composer file with this one.

```bash
mkdir naf-api
cd naf-api
mkdir -p app public
```

```json title="composer.json"
{
    "name": "example/naf-api",
    "require": { "php": ">=8.3", "naf/framework": "^0.2.12" },
    "autoload": { "psr-4": { "App\\": "app/" } }
}
```

```bash
composer install
```

```php title="bootstrap.php"
<?php

define('BASE_PATH', __DIR__);
require __DIR__ . '/vendor/autoload.php';

use function Naf\app;

app()->run();
```

```php title="public/index.php"
<?php

require dirname(__DIR__) . '/bootstrap.php';
```

```php title="app/routes.php"
<?php

use function Naf\{json, route};

route()->add('GET', '/', fn() => json(['ok' => true]), 'home');
```

```ini title=".env"
APP_ENV=dev
```

```bash
php -S 127.0.0.1:8000 -t public
```

In another terminal, `curl http://127.0.0.1:8000/` should return `{"ok": true}`
(with whitespace for readability). This path needs no view, form, session or database plugin.
For a complete application using this structure, continue with the
[JSON API without a database](recipes/simple-json-api.md). Follow that tutorial in its own
directory; it includes its own bootstrap, routes and Composer file.

## Starter versions and updates

These notes are for checking an existing project or choosing dependency updates. A fresh
starter installation can proceed directly to [Your first application](first-app.md).

Starter **0.2.7** requires Framework **0.2.17** or a compatible later release. Its lock includes Framework **0.2.18**,
Form **0.2.5**, Session **0.2.4**, View **0.2.5** and Nyholm PSR-7 **1.8.3**.
A fresh installation [prepares plugin declarations](plugins.md#prepare-declarations)
automatically. No follow-up dependency update is needed.

The starter no longer requires PDO. Framework supplies HEAD fallback, automatic OPTIONS,
405 responses with Allow and the optional `handle()` request API; `app()->run()` remains
unchanged. Form checks every unsafe method and provides `csrf()->token()`; framework guards
work under CLI and header listeners compose. The [package overview](packages.md) lists releases.

??? info "Versions included in starter 0.2.6"

    Starter **0.2.6** locks Framework 0.2.17, Form 0.2.5, Session 0.2.4 and View 0.2.5.
    It introduced automatic preparation of plugin declarations through Composer.

??? info "Versions included in starter 0.2.5"

    Starter **0.2.5** locks Framework 0.2.12, Form 0.2.4, Session 0.2.3 and View 0.2.3.
    It uses runtime plugin discovery.

??? info "Versions included in starter 0.2.4"

    Starter **0.2.4** locks Framework 0.2.9, Form 0.2.4, Session 0.2.3 and View 0.2.3.
    Its framework dependency requires PDO. Use the update command below to adopt the
    current framework; the normal bootstrap remains `app()->run()`.

??? info "Versions included in starters 0.2.2 and 0.2.3"

    Starters **0.2.2** and **0.2.3** ship the same working dependency lock: framework 0.2.3,
    form 0.2.2, session 0.2.1 and view 0.2.1. They exclude Nyholm PSR-7 below 1.8.2 to avoid
    PHP 8.4+ deprecation errors. The welcome page, `/contact` form and POST `/api`
    demonstration work directly after installation; no extra Composer update or response
    listener is needed. Starter 0.2.3 adds the interactive welcome page and **Start fresh**
    guidance; its dependencies are unchanged.

For an application created from an older starter, update the required minimum versions:

```bash
composer require 'naf/framework:^0.2.17' 'naf/form:^0.2.4' 'naf/view:^0.2.3' --with-all-dependencies
```

To enable the same preparation in an older project, add the [root Composer script](plugins.md#prepare-declarations)
and run `composer dump-autoload`. Updating libraries leaves your application scripts unchanged.

To move a new or existing project to the current compatible releases, run `composer update`
and test your application before deploying it. Commit `composer.lock`; deployments should use `composer install` to reproduce
that tested dependency set.
Review the [Framework 0.2.12 migration notes](compatibility.md#upgrading-to-framework-0212)
when updating an older framework.

## Environment and next steps

Use `APP_ENV=dev` locally, `APP_ENV=test` for tests and **`APP_ENV=prod`** in production.
Use these exact values: `production` is not the production constant. Keep `.env` and
`.env.local` out of version control. See [Configuration](configuration.md).

- [Your first application](first-app.md) — a website and a JSON endpoint.
- [Application scenarios](recipes/index.md) — complete small projects, from two HTML pages to a storage-free JSON API.
- [Choosing packages](choosing-packages.md) — add only what your application needs.
- [Requests and responses](request-response.md) — read incoming data and return a response.
