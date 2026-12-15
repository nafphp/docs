---
title: Best practices
---

# Best practices

When a route grows, it helps to ask which parts of it you'd still need if the
same task ran from a console command. A product lookup or a pricing rule would
still apply. Reading a query parameter and choosing an HTTP status belong to
the web request. That distinction gives you a practical place to split the code.

The examples here build on [Your first application](first-app.md). The linked
tutorials include complete files if you'd like to see the pieces together.

## Keep HTTP handling in controllers

Read and validate the request, call an application service, then return a response. A service
can own business rules and database operations without knowing about HTTP. Inject it through
the controller constructor; [the container](dependency-injection.md) can build concrete
classes with `make()` and resolve registered interfaces.

Prefer class or interface names as container keys when you want typed injection. String keys
are also supported, but you must retrieve them explicitly, for example inside a factory.
The [controller service example](controllers.md#dependencies) defines both classes and
shows successful lookups, invalid input and a missing resource.

## Use existing extension points

Use the container to select an implementation or configure a service. Use an
[event](events.md) when independent listeners should react to a completed application
operation, such as recording an audit entry after an import. Register the listeners
during bootstrap and dispatch the event where the operation succeeds. Keep required
business rules in the service that performs the operation so they still run if a
listener is missing.

Check the [existing packages](choosing-packages.md) and their configuration before adding
another renderer, mailer or dispatcher. If an application helper is useful, import it from
its own namespace and load its file explicitly or through Composer's `autoload.files`.
Putting a file at `app/functions.php` alone does not load it. Reuse `response()`,
`Naf\View\s()` and other existing helpers for the behavior they already provide.

## Read data deliberately

With Framework 0.2.15+, read URL filters with `param()->query()` and submitted values
with `param()->body()`. This keeps a query parameter from filling a missing form field.
Use `get()` or `all()` when both sources are acceptable. Decode raw JSON explicitly when
malformed input needs a distinct 400 response. Validate types and values before writing
to storage. See [Handling a POST request](recipes/post-requests.md).

For SQL, [Database](database.md) gives you a configured PDO connection for
prepared statements. Bind user input as values to keep it separate from the SQL.
To work with model objects, use an [ORM repository](orm.md). Keep credentials
in the environment and connection settings in `app/config.php`.

For [downloads](file-downloads.md), use a validated identifier to look up a
file the visitor may access. Building a filename directly from user input could
let the visitor choose a different file.

## Return the right response

Use `abort(404)` for a missing HTML resource, or return `json(['error' => 'Not found'], 404)`
for an expected API failure. `abort()` throws; a custom JSON exception listener covers
unexpected API failures. See [Errors and aborting](errors.md).

After a successful browser form submission, redirect to a GET route. On validation failure,
render the submitted values and errors in the current request. `memory()` does not persist
values across a redirect. [What survives a redirect](deep-dive/redirects.md)
follows both outcomes through the contact form.

## Escape at the output boundary

With `naf/view`, a template imports and calls `s()` explicitly:

```html+php
<?php use function Naf\View\s; ?>
<h1>Hello, <?= s($name) ?>!</h1>
```

Form values need escaping too. Print the CSRF token with `csrf()->token()` (Form 0.2.3+),
which reuses the session's token for every form and tab; `csrf()->generate()` replaces it.
See [Forms](forms.md).

## Keep deployment and local development distinct

Use `APP_ENV=dev` locally and `APP_ENV=prod` in production. The web root is `public/`.
Keep application files, environment files and storage outside that public directory. Add only
the packages needed for your feature and keep the Composer lock file for reproducible installs.

Run the example's verification steps after copying it. They check observable HTTP behavior,
including failure responses, rather than only whether PHP can parse a file.

Continue with [Application lifecycle](lifecycle.md), [Testing](testing.md) and [Deployment](deployment.md) for setup and operational procedures.
