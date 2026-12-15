---
title: How named routes work
---

# How named routes work

Suppose you want to move a greeting from `/hello/Ada` to `/hi/Ada`. There's a link on
the home page, a controller method called `hello()` and a JSON field called `hello`.
Which of those needs to change?

You can try this in [Your first application](../first-app.md). Keep its server running.
The encoding examples use Framework 0.2.14 or newer, included in the current
[starter](../install.md#starter-versions-and-updates).

## One route, two lookups

Here's the registration from `app/routes.php`.

```php-inline
route()->add('GET', '/hello/{name}', [HomeController::class, 'hello'], 'hello');
```

When you open the home page, the template in `app/views/home.phtml` needs an address
for its link. When you follow that link, NAF needs a method to call. The same registration
answers both questions, but each lookup starts with different information.

| Where you are | What NAF knows | What it looks up |
|---|---|---|
| Rendering the home page | Route name `hello` and parameter `name = Ada` | The path `/hello/Ada` |
| Following the link | Method `GET` and path `/hello/Ada` | The action `HomeController::hello` and argument `$name = 'Ada'` |

In the template, `route('hello', ['name' => 'Ada'])` looks up the **last** argument of
`add()`. It fills in the path without calling the controller. You can generate links
to many different greetings while handling a single request to `/`.

The browser receives an ordinary link. When you follow it, the browser sends the path.
The route name stays in the application. NAF matches the path and method, then uses
the placeholder name to pass the captured value to the action as a PHP named argument.

## Move the endpoint

In `app/routes.php`, replace **only the greeting registration** with this line.
Keep the home route and the imports.

```php-inline
route()->add('GET', '/hi/{name}', [HomeController::class, 'hello'], 'hello');
```

Before refreshing the home page, try its existing link. The browser still has the
HTML it received earlier, so the link points to `/hello/Ada` and returns 404.
Go back, reload `/` and follow the newly rendered link. It points to `/hi/Ada`
and the response still contains `{"hello": "Ada"}`.

Each part has a separate job.

- The **path** determines the address a client can request.
- The **action** identifies the PHP method that builds the response.
- The **route name** lets your application refer to this registration.
- The **JSON key** belongs to the data returned by the method. Changing it would
  affect clients reading that data, even if the URL stayed the same.

This distinction matters when you publish a link. A saved bookmark or an external
client still uses the old address. If you need both addresses during a migration,
keep a separate route for the old path under its own name. You can point both routes
to the same action or [redirect](../request-response.md#redirect-and-refresh) old links.

## Where a rename can break

Suppose the path becomes `/hi/{person}`. Now two pieces of code depend on the new
placeholder. The template must supply a `person` key to generate the URL, and the
action must accept a `$person` argument to handle a request.

| Symptom | Where to look |
|---|---|
| The home page fails with a missing parameter | The call to `route()` needs a value for every placeholder in the registered path |
| The link renders but the request fails with `Unknown named parameter $person` | Check the argument name on the controller method |
| An unexpected action handles the request | Check the registration order and look for a reused route name |

The last case is worth distinguishing. Two routes with different names can both
match `GET /users/new` if one path is `/users/{id}`. Register the literal path first
so `new` reaches the intended action. Reusing the **same name** replaces the earlier
registration in place. [Inspect the route list](../routing.md#see-what-is-registered)
to see which definitions are active.

## What happens to spaces and slashes?

Restore the original `/hello/{name}` registration before continuing. In the template,
try replacing the link's `Ada` value with `Ada Lovelace`. The generated address is
`/hello/Ada%20Lovelace`. Following it gives the controller the string `Ada Lovelace`.

NAF encodes each value as one path segment, then decodes it once after matching
the segment boundaries. Passing the pre-encoded text `Ada%20Lovelace` would encode
the percent sign again. The controller would receive the literal text `Ada%20Lovelace`.

A slash inside a value follows the same rule, provided the web server and proxy
preserve encoded slashes. If `/` is part of an identifier, test that path through
the deployed server too. Your action still needs to check whether the identifier
is valid for the resource it is about to load.

Restore `Ada` in the template to return to the original example. For the full set of
method and encoding rules, see [Routing](../routing.md). For more on the distinction
between a route argument and a constructor dependency, see
[Controllers](../controllers.md#dependencies).
