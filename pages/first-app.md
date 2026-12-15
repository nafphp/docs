---
title: Your first application
install_instructions: inline
requires:
  - naf/view
---

# Your first application

Give the starter a home page with a link to a JSON greeting. Both responses come
from one controller, but each gets its name from a different place. The home page
greets **World** using data you supply to a template. The JSON endpoint takes
the name from the URL, so `/hello/Ada` greets **Ada**.

## Before you begin

Start with a [fresh starter](install.md#start-with-the-application-skeleton).
Stop the development server with Ctrl+C and work from `nafphp-demo/`. Everything
you need, including `naf/view`, is already installed.

You'll replace `app/routes.php`, then add a controller and a template. Each titled
block shows a complete file. Keep the starter's bootstrap and configuration for now.
If you'd like to see how they fit together, there's a [walkthrough](#files-and-bootstrap)
after the example.

??? info "Continuing with an older starter"

    The tutorial requires `naf/framework` **0.2.2 or newer** and `naf/form` **0.2.1 or newer**.
    Starters 0.2.2 and 0.2.3 already include compatible dependencies. For an older
    application, follow the [dependency update](install.md#starter-versions-and-updates)
    before continuing. The form recipes include their own upgrade instructions.

## Register two named routes

Replace the demo routes in `app/routes.php`. We're keeping both actions in the same
class because they belong to the same feature. The route file can refer to that class
before you've created it. NAF only needs to build the controller when a request matches.

```php title="app/routes.php"
<?php

declare(strict_types=1);

use App\Controllers\HomeController;

use function Naf\route;

route()->add('GET', '/', [HomeController::class, 'index'], 'home');
route()->add('GET', '/hello/{name}', [HomeController::class, 'hello'], 'hello');
```

The greeting route uses `hello` in three places. The path is the address visitors
see, the method is the PHP code NAF calls, and the final argument names the route
so the template can link to it. Those names can vary independently.

## Write the controller

Create `app/Controllers/HomeController.php`. Composer maps `App\` to `app/` in
the starter, so the capital **C** in `Controllers` matters on case-sensitive systems.

```php title="app/Controllers/HomeController.php"
<?php

declare(strict_types=1);

namespace App\Controllers;

use Psr\Http\Message\ResponseInterface;

use function Naf\json;
use function Naf\View\render;

final class HomeController
{
    public function index(): ResponseInterface
    {
        return render('home', ['name' => 'World']);
    }

    public function hello(string $name): ResponseInterface
    {
        return json(['hello' => $name]);
    }
}
```

Both methods return a response. `json()` encodes the array and sets the content type.
`render()` fills a template with the values you pass in. Returning a response gives
NAF the status, headers and body together, so it can apply any final header changes
before sending the result.

## Render the page

Create `app/views/home.phtml`. The first argument to `render('home', …)` selects this
file. The key `name` in the second argument becomes `$name` inside the template.

```html+php title="app/views/home.phtml"
<?php

declare(strict_types=1);

use function Naf\route;
use function Naf\View\s;

?>
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <title>My first NAF application</title>
</head>
<body>
    <h1>Hello, <?= s($name) ?>!</h1>
    <a href="<?= s(route('hello', ['name' => 'Ada'])) ?>">Try the JSON endpoint</a>
</body>
</html>
```

Notice where `Ada` comes from. The template supplies it when it builds the link,
independently of the `World` passed to the heading. PHP templates use their own
imports and leave escaping to you. Here `s()` escapes the dynamic text and the
generated path for their places in HTML.

## Run and verify

For detailed local errors, create a `.env` file in the project root with
`APP_ENV=dev`. If a `.env.local` exists, put the setting there instead. From
`nafphp-demo/`, refresh Composer's autoload files and start the server.

```bash
composer dump-autoload
php -S 127.0.0.1:8000 -t public
```

Open **http://127.0.0.1:8000/**. You should see **Hello, World!** and a link
to the JSON endpoint. The template contains just the heading and the link, so
the page uses your browser's default styles.

![An unstyled page with the heading "Hello, World!" and the link "Try the JSON endpoint"](assets/screenshots/first-app-home.webp){ .screenshot loading=lazy }

In another terminal:

```bash
curl -i http://127.0.0.1:8000/hello/Ada
```

Expect HTTP **200**, `Content-Type: application/json; charset=UTF-8` and a body containing
`"hello": "Ada"`. An unknown path, such as `/does-not-exist`, should return **404**.

Try changing `Ada` to `Lin` in the browser's address bar. The JSON changes while
the heading on `/` stays the same. To change the heading, edit the value passed to
`render()` in `index()`. To move the endpoint while keeping the link working,
follow [How named routes work](deep-dive/named-routes.md).

## If the result is different

| What you see | What to check |
|---|---|
| The original welcome page | Check that you replaced `app/routes.php` in the project served by this terminal |
| A class-not-found error | Check `App\Controllers`, the capital `C` in `app/Controllers`, and run `composer dump-autoload` from the project root |
| `Unknown named parameter $name` | NAF passes route values by name. Check that `{name}` in the path matches `$name` in `hello()`. |
| A missing `home` view | Check that `app/views/home.phtml` exists and that its filename matches `render('home', ...)` |
| `/hello/Ada` returns 404 | Confirm the route uses `GET` and `/hello/{name}`, then restart the server from this project's root with `-t public` |
| The server reports that port 8000 is in use | Stop the earlier development server, or choose a free port and use it in the browser and curl commands |

For another failure, check the terminal running PHP and `logs/app.log` if it exists.
[Troubleshooting](troubleshooting.md#routing-and-bootstrap) explains how to narrow down
routing, autoload and bootstrap problems.

## Files and bootstrap

Your own code lives in `app/`. How does a request find its way there when the
server only exposes `public/`? Here's the project with the relevant files in place.

```text
nafphp-demo/
├── app/
│   ├── Controllers/HomeController.php
│   ├── views/home.phtml
│   ├── config.php
│   └── routes.php
├── public/index.php
├── vendor/
├── .env
├── bootstrap.php
└── composer.json
```

For an application request, `public/index.php` loads `bootstrap.php`. The bootstrap
sets the project root and loads Composer's autoloader so PHP can find the controller.
The first call to `app()` loads the routes. Then `run()` handles the HTTP request.
Running `php bootstrap.php` from the terminal boots the application but skips HTTP
handling, which also makes the bootstrap useful in [commands](console.md).

The following files show a minimal setup for comparison or for removing the demo.
You can keep the starter's existing entry point and bootstrap if they already do this.

```php title="bootstrap.php"
<?php

declare(strict_types=1);

use function Naf\app;

define('BASE_PATH', __DIR__);

require __DIR__ . '/vendor/autoload.php';

// Register application services here, before run() handles the request.
app()->run();
```

```php title="public/index.php"
<?php

declare(strict_types=1);

require dirname(__DIR__) . '/bootstrap.php';
```

```ini title=".env"
APP_ENV=dev
```

```php title="app/config.php"
<?php

declare(strict_types=1);

return [];
```

The empty configuration drops the demo's quote setting. Keep any application
settings you've added. [Application lifecycle](lifecycle.md) explains when to
register services and how NAF loads plugin and application routes.

## Continue building

Choose the next feature you need; you can return to the reference chapters as questions arise.

- [A contact form](recipes/contact-form.md) adds validation, CSRF protection and a local mail outbox.
- [A login form](recipes/login-form.md) adds a protected account page and a browser session.
- [A JSON API with a database](recipes/json-api.md) adds persistent data and migrations.
- [Choose a scenario](recipes/index.md) compares these paths with the independent small website and storage-free API tutorials.

Use [Testing applications](testing.md) to automate verification and [Deployment](deployment.md)
when preparing the application for production. The optional cleanup below can wait until
you start adapting the project for your own application.

## Remove the starter demo

The tutorial works with the unused demo files still present. When you are ready to remove
them, use these steps after checking that your own pages no longer depend on them.

??? note "Optional cleanup steps"

    Check that the demo's routes have been replaced and remove any remaining
    `QuoteService` binding in the bootstrap. Save any changes you want to
    keep, then run this from your project root:

    === "macOS / Linux"

        ```bash
        rm app/Controllers/WebsiteController.php app/Service/QuoteService.php \
          app/views/welcome.phtml app/views/contact.phtml app/Jobs/SendMailJob.php
        composer dump-autoload
        ```

    === "Windows (PowerShell)"

        ```powershell
        Remove-Item app/Controllers/WebsiteController.php, app/Service/QuoteService.php,
          app/views/welcome.phtml, app/views/contact.phtml, app/Jobs/SendMailJob.php
        composer dump-autoload
        ```

    The quotes belong to `QuoteService`; remove that file only when your own pages no longer
    use it. `SendMailJob` is an unused example. The empty `app/config.php` above removes the
    demo's quote configuration.

    If your starter includes a shared contact-form template or interactive demo script,
    remove those unused files too:

    === "macOS / Linux"

        ```bash
        rm -f app/views/partials/contact-form.phtml public/js/demo.js
        ```

    === "Windows (PowerShell)"

        ```powershell
        Remove-Item app/views/partials/contact-form.phtml, public/js/demo.js -ErrorAction SilentlyContinue
        ```

    Remove the script's `asset()->add()` registration from the shared layout if you keep that
    layout for your own pages. The `-f` (or `-ErrorAction SilentlyContinue`) allows this step
    to work with older starters that do not include these files.

    This tutorial's `home.phtml` is a complete HTML document. If your application also no
    longer uses the shared demo layout, you can remove `app/views/layout.phtml` and
    `public/css/naf.css`, then delete the unused starter artwork from `public/images/`.
    Keep any layouts, styles or images that your own views still reference.

    The starter's `tests/smoke.py` checks its demo routes. Replace it with tests for your own
    application, or remove it and the `test` entry in Composer's `scripts` object. Keep
    `composer.json`, `composer.lock`, `vendor/`, `bootstrap.php`, `public/index.php` and the
    `App\` autoload mapping. The framework and its installed plugins continue to work after
    the demonstration is gone.

### Start with a fresh directory

??? note "Create another starter project"

    To get a new copy of the starter, stop the development server with Ctrl+C and run this
    from the parent directory, choosing a name that does not already exist:

    ```bash
    composer create-project naf/app my-next-app
    cd my-next-app
    APP_ENV=dev php -S 127.0.0.1:8000 -t public
    ```

    In PowerShell, set the variable with `$env:APP_ENV = "dev"` before starting the server.

    Your old project stays available while you copy over anything you need. A fresh starter
    includes its demo again; use the steps above to replace it with your own pages. For an
    HTTP service that needs no templates or forms, start with the
    [core-only project](install.md#core-only-project).
