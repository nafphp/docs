---
title: Sessions
requires:
  - naf/session
---

# Sessions

A language preference should still be there on the next page. A confirmation
after saving a profile should appear once. With `naf/session`, use a regular
session value for the preference and a [flash message](#messages-that-should-appear-once)
for the confirmation.

The starter already includes Session through Form. The plugin starts a session
during HTTP boot, even before the first write. CLI boot leaves session startup
to your code. PHP's session handler provides the default storage. If requests
can reach different servers, make sure they can access the same session data.

## Reading and writing

```php-inline
use function Naf\Session\session;

session()->set('user_id', 42);

$id       = session()->get('user_id');
$language = session()->get('language', 'en');   // default when the key is absent

session()->forget('user_id');
session()->clear();                              // end the session
```

`clear()` empties the session, destroys it in the session store and expires the session
cookie. Values set later in the same request are not saved. It does nothing when no session
is active. To sign a user out but keep carts or flash messages, use `auth()->logout()`
from [Authentication](auth.md#sessions) instead.

Keys are flat strings. `set()` writes into `$_SESSION`; values must be serializable by PHP.
Keep session data small and avoid retaining stale entities or permission snapshots.

## Flash messages { #messages-that-should-appear-once }

```php-inline
use function Naf\Session\session;

session()->flash('success', 'Your profile has been updated.');
```

```php-inline
$message = session()->getFlash('success', '');   // returns it and deletes it; '' if absent
```

`getFlash()` removes the value as it reads it, so a refresh does not show the message
again. Read it once and put it in a variable — asking twice gives you the default the
second time.

The [contact form](recipes/contact-form.md) saves a notice after a successful
POST and redirects to a GET. The destination reads the notice once and escapes
it with `s()`. Refreshing then repeats the GET, and the notice has already been
read. An unrelated request that leaves the key alone won't consume it. Unread
flash data stays available until the session ends.

For a comparison with Form's `memory()`, which reads input from the current
request, see [What survives a redirect](deep-dive/redirects.md).

## Regenerating the session id

```php-inline
session()->regenerate();
```

Requests a new session ID and deletes the old session when regeneration is permitted.
Regenerate when the trust level changes, such as login or privilege elevation. The Auth
session adapter performs and verifies its own rotation during login.

The helper normally permits regeneration at most once per 300 seconds. A call within the
interval can leave the ID unchanged; do not treat every call as proof that rotation occurred.
Pass another interval when the application needs different timing:

```php-inline
session()->regenerate(60);
```

## Storing sessions in the database

The default handler is PHP's own: files in whatever `session.save_path` points at. Configure shared storage when requests can reach
servers that do not share those files.

```php-inline
'session' => [
    'storage'        => 'database',
    'database_table' => 'sessions',
],
```

This needs `naf/database`, and the table needs creating — the plugin registers a migration
for it. Install `naf/cli` as well to run the migration with `vendor/bin/naf db:migrate up`;
see [Migrations](database.md#migrations).

If `naf/database` is absent, the plugin logs a warning and retains the default handler.
Verify the selected handler and application log after changing storage.

## Cookie scope and strict IDs

Session 0.2.4 uses host-only cookies by default: it omits the `Domain` attribute, so the
browser does not send the cookie to subdomains. `HttpOnly`, `SameSite=Lax`, path `/` and the
existing HTTPS/trusted-proxy rules for `Secure` remain in effect. Share a cookie with
subdomains only when they belong to the same trust boundary. Configure this in `app/config.php`:

```php-inline
return ['session' => ['cookie_domain' => 'example.com']];
```

| Key | Type | Default | Effect |
|---|---|---|---|
| `session:cookie_domain` | string or null | `null` | Omit Domain by default; an explicit domain shares the cookie with its subdomains |

For a directly instantiated `Session`, call `configureCookieDomain()` before `start()`.
`clear()` expires the cookie with the same scope and flags used to create it.

Session startup enables `use_strict_mode` and `use_only_cookies`, and disables `use_trans_sid`.
Unknown client-supplied IDs are replaced. The database handler implements
`SessionUpdateTimestampHandlerInterface`: `validateId()` rejects missing and expired records,
while `updateTimestamp()` refreshes unchanged sessions and request metadata. Custom save
handlers must provide strict-ID validation as well; PHP cannot enforce strict mode with a
handler that lacks it.

For an upgrade from domain cookies, expire the previous cookie once using its original
Domain and Path, or change the session name. A domain cookie and a host-only cookie with the
same name can coexist. Verify the transition in a real browser and expect a fresh login when
changing the session name. Do not automatically derive a deletion domain from an untrusted
Host header.

Auth 0.2.4 also clears configured authentication secrets such as CSRF tokens at login and logout; see [Authentication](auth.md#sessions).

## Behind a proxy

A load balancer terminating TLS speaks plain HTTP to your application, which then believes
the connection was insecure and sets a cookie without the `Secure` flag.

```php-inline
'session' => [
    'trust_proxy_headers' => true,
    'trusted_proxies'     => ['10.0.0.1'],
],
```

Enable header trust only with an explicit list of trusted proxy addresses. Clients can
supply `X-Forwarded-Proto`; accept it only from the configured proxies.

## Configuration

| Key | Type | Default | Effect |
|---|---|---|---|
| `session:storage` | string | `default` | `default` uses PHP's session handler; `database` stores sessions through `naf/database` |
| `session:database_table` | string | `sessions` | Table for database storage |
| `session:trust_proxy_headers` | bool | `false` | Accept `X-Forwarded-Proto` from trusted proxies when deciding on the `Secure` cookie flag |
| `session:trusted_proxies` | list of IP addresses | `[]` | Proxy addresses whose `X-Forwarded-Proto` is accepted |

The session cookie is always `HttpOnly`, `SameSite=Lax`, valid for the browser session and
host-only by default; `session:cookie_domain` can explicitly widen the scope.

## If the result is different

| What you see | What to check |
|---|---|
| Values are gone on the next request | The client keeps the session cookie; the host name stays the same; `clear()` was not called |
| The cookie lacks `Secure` behind a TLS proxy | Configure both `session:trust_proxy_headers` and `session:trusted_proxies` |
| `Proxy headers trusted but no trusted proxies configured` | `trust_proxy_headers` is `true` but `trusted_proxies` is empty; add the proxy addresses |
| Database storage still writes files | `naf/database` is installed and configured; the application log has a warning otherwise |
| A flash message appears twice or never | `getFlash()` removes the value; read it once, after the redirect |
