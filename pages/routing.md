---
title: Routing
---

# Routing

Routes in `app/routes.php` connect incoming requests to your PHP code. Giving a
route a name also lets you build links to it from templates and controllers. If
you change its path later, those links follow the new path automatically.

## Defining routes

Here are two registrations for an application with the
[home controller](first-app.md#write-the-controller). The home page has its own
controller method. The response to `/ping` fits in a closure. Both return PSR-7
responses, so you can move a closure into a class later without changing its URL.

If you're trying this in the first application, keep both existing routes.
Add `response` to the function imports and copy just the `/ping` registration.
The home page still uses the `hello` route to generate its link.

```php-inline
use App\Controllers\HomeController;
use function Naf\{response, route};

route()->add('GET', '/', [HomeController::class, 'index'], 'home');
route()->add('GET', '/ping', fn() => response('Pong!'), 'ping');
```

The fourth argument is the route name. Give each route a distinct name so you can
refer to it unambiguously. Once a route is registered, adding another without a
name raises `LogicException`.

`route()->remove('name')` removes a registration and returns whether one existed. Registering
a route under an existing name replaces it in its original position.
Framework 0.2.12+ also preserves numeric string names, including `'0'`, during matching,
URL generation and removal.

## Route parameters

```php-inline
use function Naf\{json, route};

route()->add('GET', '/users/{id}', function (string $id) {
    return json(['id' => $id]);
}, 'users.show');
```

For `GET /users/42`, NAF passes `'42'` as a named argument called `id`. That's why
`{id}` and `$id` need to agree. If you prefer `$userId`, use `{userId}` in the
path as well. This works the same way for [controller methods](controllers.md#route-parameters).
The value is a string, so check the format your application expects before using it.

Registration order matters. If `/users/new` opens a form, put it before `/users/{id}`.
Otherwise the first matching route will treat `new` as an ID. Characters outside
placeholders match literally.

## Generate a URL

```php-inline
use function Naf\route;

$url = route('users.show', ['id' => 42]); // /users/42
```

Here `users.show` connects a link to the registration above. For an example that
traces both directions and the effects of renaming a path, see
[How named routes work](deep-dive/named-routes.md).

Pass every placeholder as a string or integer. Framework 0.2.12+ throws
`InvalidArgumentException` for a missing or invalid value, identifying the route and parameter.
With Framework **0.2.14+**, pass **raw values**. Each value is encoded with `rawurlencode()`
as one path segment, so `/`, `?`, `#`, `%` and spaces cannot introduce path separators,
queries or fragments. Extra keys are ignored; they do not become a query string.

```php-inline
$url = \Naf\route('files.show', ['name' => 'annual report.pdf']);
// /files/annual%20report.pdf
```

For `/files/{name}`, matching resolves segment boundaries on the encoded path, then decodes
each captured value exactly once with `rawurldecode()`. The handler receives
`annual report.pdf`; a value containing `/` remains one route argument. A literal `+`
remains `+`. Your web server or proxy must preserve encoded slashes for these URLs to reach
PHP unchanged. Route arguments remain untrusted input: validate identifiers and never use
them directly as file paths or redirect destinations.

??? note "Upgrading URL generation to Framework 0.2.14"

    Remove `rawurlencode()` around values passed to `route()`. Already encoded input is
    treated as literal text: passing `a%2Fb` produces `a%252Fb`, and the handler receives
    `a%2Fb`. Passing raw `a/b` produces `a%2Fb`, and the handler receives `a/b`.
    Remove manual decoding of route arguments too. Framework 0.2.13 and earlier substitute
    values unchanged and return encoded captures; callers on those versions must encode
    dynamic segments themselves.

Route names also identify CSRF exemptions and active navigation:

```php-inline
route()->current();                                  // current route name, or null
route()->active('users.show');                       // 'active' when it matches, otherwise ''
route()->active(['users.index', 'users.show']);      // any of several names
route()->active('users.show', 'is-current');         // a custom class name
```

## HTTP methods and status codes

Examples use uppercase methods. Framework **0.2.15+** normalizes methods on
registration, so `get` also matches GET requests. A literal route such as `/ping`
requires an exact ending. Even a trailing newline prevents a match.

With Framework **0.2.12+**, you can register HEAD and OPTIONS explicitly when
you need custom behavior. Otherwise NAF uses these defaults.

- **HEAD** runs the first matching GET handler and sends the response headers
  without the body. Keep GET handlers free of writes, since a client checking
  metadata can trigger the same code.
- **OPTIONS** for a known path returns 204 with an `Allow` header without invoking
  a controller. If another origin needs access, configure your CORS policy separately.

A 404 means the path is unknown. A 405 means the path exists and the method
is unsupported. Check the `Allow` header to see which methods the path accepts,
including the implicit HEAD for GET and automatic OPTIONS.

??? note "Framework 0.2.10 and older"

    Each method needs its own matching registration. GET does not automatically provide
    HEAD or OPTIONS, and an unsupported method returns 404. For older starter projects,
    see [updating the framework](compatibility.md#upgrading-to-framework-0212).

## See what is registered

```bash
composer require naf/cli
vendor/bin/naf route:debug
```

This prints each route's name, method, path and handler. For the routes of
[Your first application](first-app.md):

```text
--8<-- "output/route-debug.txt"
```

A 404 means no path matched; a 405 means the path exists but does not accept the requested
method (Framework 0.2.12+). An entirely empty application's GET or HEAD `/` has a built-in
welcome response. Register your own home route for application behaviour.

See [HTTP tests](testing.md#test-http-behavior) to verify status and content through the running application.
