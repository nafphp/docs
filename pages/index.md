---
title: NAF overview
---

# NAF overview { #what-naf-is }

NAF is a small PHP framework for building websites and HTTP services. You decide which
function or class method handles a request and what it returns. NAF finds that code,
supplies its dependencies and sends the response.

If you're trying NAF for the first time, [install the starter](install.md) and
[build your first application](first-app.md). You'll have a working project to explore
and a place to try the examples in the guides. For a service that only returns JSON,
you can also [start with the core](install.md#core-only-project).

## A first route

Here's a preview of a complete `app/routes.php` for a project with a single endpoint.
The starter has its own routes. You can leave them in place until the first application
walks you through replacing them.

```php title="app/routes.php"
<?php

use function Naf\{json, route};

route()->add('GET', '/hello/{name}', function (string $name) {
    return json(['hello' => $name]);
}, 'hello');
```

With this route in place and the development server running, try a name in the URL.

```bash
curl http://127.0.0.1:8000/hello/Ada
```

```text
{
    "hello": "Ada"
}
```

NAF passes `Ada` to the closure as `$name` because the path contains `{name}`.
`json()` takes care of both encoding the array and setting the response's content type.
The route name at the end, `hello`, gives other parts of your application a way to
[link to this endpoint](deep-dive/named-routes.md) even if its path changes.

## Choose a starting point

You need PHP 8.3 or newer and Composer. The installation guide and package
chapters list any additional PHP extensions you'll need.

<div class="grid cards" markdown>

-   :material-download-outline:{ .lg .middle } **Install the starter**

    ---

    Create a project with a working welcome page, templates and forms.

    [:octicons-arrow-right-24: Installation](install.md)

-   :material-school-outline:{ .lg .middle } **Build your first application**

    ---

    An HTML page and a JSON endpoint, with every file and the expected results.

    [:octicons-arrow-right-24: Your first application](first-app.md)

-   :material-map-outline:{ .lg .middle } **Pick a scenario**

    ---

    Try a complete example for a website, JSON API, contact form or login.

    [:octicons-arrow-right-24: Application scenarios](recipes/index.md)

-   :material-package-variant:{ .lg .middle } **Choose packages**

    ---

    Find the optional package for templates, persistence, identity or jobs.

    [:octicons-arrow-right-24: Choosing packages](choosing-packages.md)

-   :material-console:{ .lg .middle } **HTTP service without templates**

    ---

    Start from the core alone for webhooks and JSON services.

    [:octicons-arrow-right-24: Core-only installation](install.md#core-only-project)

-   :material-book-open-variant:{ .lg .middle } **Look something up**

    ---

    Function signatures, published packages and their versions.

    [:octicons-arrow-right-24: Function index](function-index.md)

</div>

## Target audience

The guides assume familiarity with PHP classes, namespaces, Composer and basic HTTP.
The [tutorials](recipes/index.md) include complete files. When you're looking up one
operation, the [cheat sheet](cheat-sheet.md) and [function index](function-index.md)
give you shorter examples and signatures to use in an existing application.

For a closer look at how the pieces work together, the **Deep Dive** guides follow
[a link from template to controller](deep-dive/named-routes.md), explain
[when two objects share a service](deep-dive/service-lifetimes.md) and trace
[what survives a redirect](deep-dive/redirects.md).

## Core features

| Capability | Responsibility | Guide |
|---|---|---|
| Routing and controllers | Match method/path pairs and invoke handlers | [Routing](routing.md), [Controllers](controllers.md) |
| HTTP messages | Read requests and create responses | [Requests and responses](request-response.md) |
| Services | Construct dependencies and share registered instances | [Dependency injection](dependency-injection.md) |
| Configuration | Load environment values and merge arrays | [Configuration](configuration.md) |
| Events and errors | Observe execution and customize failure responses | [Events](events.md), [Errors](errors.md) |
| Plugins | Discover installed packages and load their resources | [Plugins](plugins.md) |

The core uses PSR-7 messages, a PSR-11 container and PSR-3 logging. The optional `naf/client`
implements PSR-18. [Application lifecycle](lifecycle.md) explains boot and request handling.

## Design principles

Start with an ordinary PHP class or a closure. A controller can receive the services it
needs through its constructor, and your application can keep its own model classes.
There's no required base controller or ORM.

Add packages as your application grows. For example, [View](views.md) gives you HTML
templates, [Form](forms.md) handles validation and [Mail](mail.md) delivers messages.
In the [contact form](recipes/contact-form.md) you'll see how to change where messages
go during development while keeping the same controller. For other ways to adapt NAF,
see [Dependency injection](dependency-injection.md), [Events](events.md) and
[Plugin development](plugins.md).
