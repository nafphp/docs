---
title: Authentication and permissions
install_instructions: inline
requires:
  - naf/auth
---

# Authentication and permissions

You may already have a users table or a service that holds your accounts.
`naf/auth` lets you keep that source and use the same permission checks in
your controllers. The connection between the two is a **provider**. It verifies
credentials when someone signs in and loads the account again on later requests.

If you already have an account source, add Auth with `composer require naf/auth`
and choose a provider below. For a new project, the [SQLite quickstart](#quickstart)
installs everything you'll need for the [login form](recipes/login-form.md).
It uses `naf/session` to keep people signed in.

If administrators need to edit roles and grants, [RBAC](rbac.md) adds that
capability. It is an optional Composer suggestion from Auth 0.2.3 onwards.
Your identity model continues to provide `getRoles()` and `getPermissions()`.

## Responsibilities { #what-this-plugin-is }

Auth separates authentication and authorization:

1. **Who is this?** — verify credentials, remember the person across requests.
2. **What may they do?** — permissions, roles, and rules that depend on the object at hand.

For example, signing in establishes which editor is working on a site.
Whether that editor can publish a particular article is a separate decision.
You can use the built-in ORM or PDO provider, or implement `ProviderInterface`
for another account source.

### Main services { #the-whole-picture }

```mermaid
sequenceDiagram
    participant F as Login handler
    participant A as auth()
    participant P as Your provider
    participant S as Session
    F->>A: authenticate(credentials)
    A->>P: verify credentials
    P-->>A: your user model
    A->>S: store provider + identifier
    Note over F,S: The next request
    A->>S: read provider + identifier
    A->>P: find('42')
    P-->>A: fresh user model, or null
```

With session persistence, Auth saves the provider name and account identifier,
for example `['provider' => 'database', 'identifier' => '42']`. The next request
uses those values to load a fresh copy of the account.

| Part | How it helps |
| --- | --- |
| Your user model | Implements `IdentityInterface`. Calling `auth()->user()` gives you that model with your own methods. |
| A provider | `OrmProvider`, `DatabaseProvider` or your custom provider verifies credentials and looks up the account by ID. |
| `auth()` | Gives you the manager for login, logout and permission checks. |
| The session store | Remembers the provider and ID between requests. |

This matters when an administrator changes someone's access. A missing or
inactive account loses its login. An active editor whose publishing permission
was removed stays signed in, and the next request sees the updated permissions.

---

## Quickstart

Start from [Your first application](first-app.md). SQLite keeps the accounts
in a local file, so you can try the example without setting up a database server.
The ORM maps rows to your user model and brings in `naf/database` 0.2.4+.
The starter already includes Session.

```bash
composer require naf/auth naf/orm
mkdir -p app/Models bin storage
```

PHP needs `pdo_sqlite`. Each titled block below is a complete file. If you already configured
other features, merge the `database` and `auth` keys into your config and retain other service
bindings before `app()->run()`.

### 1. Configure the connection and model

```php title="app/config.php"
<?php

use App\Models\User;

return [
    'database' => [
        'driver' => 'sqlite',
        'database' => BASE_PATH . '/storage/app.sqlite',
    ],
    'auth' => [
        'users' => ['model' => User::class],
    ],
];
```

```php title="bootstrap.php"
<?php

define('BASE_PATH', __DIR__);
require __DIR__ . '/vendor/autoload.php';

use function Naf\app;

app()->run();
```

`naf/database` 0.2.4+ registers the configured connection under `PDO::class`, which the
auth model factory uses. If an existing application locks an older version, update that
dependency before using this bootstrap file.

### 2. Define your user model

```php title="app/Models/User.php"
<?php

namespace App\Models;

use Naf\Auth\Identity\{UserInterface, UserProfile};
use Naf\ORM\Model\AbstractModel;

final class User extends AbstractModel implements UserInterface
{
    protected string $username = '';
    protected string $password = '';
    protected string $roles = '';
    protected int $suspended = 0;
    protected string $name = '';
    protected string $email = '';
    protected int $email_verified = 0;

    public function getIdentifier(): string { return (string) $this->id; }
    public function getRoles(): iterable
    {
        return $this->roles === '' ? [] : explode(',', $this->roles);
    }
    public function getPermissions(): iterable { return []; }
    public function isActive(): bool { return $this->suspended === 0; }
    public function getProfile(): UserProfile
    {
        return new UserProfile($this->name, $this->email, $this->email_verified === 1);
    }
    public function getUsername(): string { return $this->username; }
    public function getPassword(): string { return $this->password; }
    public function setPassword(string $password): void { $this->password = $password; }
}
```

`UserInterface` extends `IdentityInterface`. `isActive()` rejects suspended accounts both at
login and on restoration. `getProfile()` deliberately selects the fields an OAuth consent
screen or UserInfo response may expose.

### 3. Create a local test account

This CLI script creates the matching table and inserts a **local demo account** once. It
preserves an existing account on reruns. Do not seed these public credentials on a deployed
site; account creation there must hash the user's own password.

```php title="bin/seed-demo.php"
<?php

if (PHP_SAPI !== 'cli') {
    http_response_code(404);
    exit;
}

require dirname(__DIR__) . '/bootstrap.php';

use function Naf\Database\database;

$pdo = database();
$pdo->exec('CREATE TABLE IF NOT EXISTS users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    username TEXT NOT NULL UNIQUE,
    password TEXT NOT NULL,
    roles TEXT NOT NULL DEFAULT \'\',
    suspended INTEGER NOT NULL DEFAULT 0,
    name TEXT NOT NULL DEFAULT \'\',
    email TEXT NOT NULL DEFAULT \'\',
    email_verified INTEGER NOT NULL DEFAULT 0
)');
$stmt = $pdo->prepare('INSERT INTO users (username, password, roles, name, email)
    VALUES (:username, :password, :roles, :name, :email)
    ON CONFLICT(username) DO NOTHING');
$stmt->execute([
    'username' => 'demo',
    'password' => password_hash('local-demo-password', PASSWORD_DEFAULT),
    'roles' => 'member',
    'name' => 'Demo User',
    'email' => 'demo@example.com',
]);
echo "Demo account ready.\n";
```

```bash
composer dump-autoload
php bin/seed-demo.php
```

Once you see `Demo account ready.`, continue with [A login form](recipes/login-form.md) to sign in
as **demo** with **local-demo-password**, view a protected page and sign out.

The source name is **`users`** when only `auth:users:model` is set. If your columns differ,
set `username_field` and `password_field` under `auth:users` and update the model and schema
together. A matching password setter lets `OrmProvider` upgrade an outdated hash after login.
`auth:users:store` currently accepts only `'orm'`; other account stores use explicit providers.

### Explicit provider registration { #the-older-explicit-form }

Naming sources yourself still works and still takes precedence — it is the only way to have
several:

```php-inline
return ['auth' => [
    'providers' => ['database' => \Naf\Auth\Provider\OrmProvider::class],
    'orm' => ['repository' => \App\Repositories\UserRepository::class],
]];
```

This fragment assumes an application-defined `UserRepository` and the ORM/database setup above.
It retains the chosen source name in session records.

### Without an ORM: plain PDO

Register your existing PDO connection in your application's bootstrap. No `naf/database`
or `naf/orm` is needed:

```php-inline
// Application bootstrap: $pdo is your configured connection.
use function Naf\app;

app()->container()->set(PDO::class, $pdo);
```

Select the provider and, optionally, change its table and columns:

```php-inline
// app/config.php
use Naf\Auth\Provider\DatabaseProvider;

return ['auth' => [
    'providers' => ['database' => DatabaseProvider::class],
    'database' => [
        'table' => 'accounts',
        'username_field' => 'email',
        'password_field' => 'password_hash',
        'identifier_field' => 'account_id',
    ],
]];
```

The defaults are `users`, `id`, `username` and `password` (a password hash).
Identifiers and usernames should be unique.

Table/column names must be simple identifiers, not SQL expressions or schema-qualified paths.
Values use prepared statements; names are quoted for MySQL or ANSI-style SQL (SQLite/PostgreSQL).
The provider leaves your connection configuration and transaction management unchanged.

The default factory in the bootstrap returns an `Identity` with the row's identifier and empty grants. To use your own
model or exclude disabled accounts, supply a mapper used for authentication **and** restoration:

```php-inline
use Naf\Auth\Identity\IdentityInterface;

// Add this entry to auth.database in app/config.php.
'identity_factory' => static function (array $row): ?IdentityInterface {
    if (!$row['enabled']) {
        return null;
    }
    return new User($row); // Your class implementing IdentityInterface.
},
```

The mapper receives the row **without the password-hash column**. Its identity must retain the
row's identifier as a string; it can supply roles and permissions however your application stores
them. Returning `null` rejects an account. Ambiguous lookups raise an error instead of selecting
an arbitrary user.

The existing `PasswordProvider` handles verification and rehashing. The database provider writes
upgraded hashes back only if the stored hash has not changed since lookup, preserving concurrent
password resets. No schema or migration is installed. Integration tests use SQLite.

### 4. Log in

```php-inline
use Naf\Auth\Credentials\PasswordCredentials;
use function Naf\Auth\auth;

// Inside a handler, after validating the submitted strings:
$authenticated = auth()->authenticate(new PasswordCredentials($username, $password));
```

`authenticate()` returns `false` for invalid credentials without distinguishing unknown
accounts from wrong passwords. Password providers verify a decoy hash for unknown accounts
to reduce timing differences; this is not a guarantee of identical end-to-end response times.

### 5. Use it anywhere

```php-inline
auth()->check();                // bool
auth()->user();                 // your User, or null
auth()->user()?->getUsername(); // A method on your user model
auth()->id();                   // '42', or null
auth()->can('posts.edit');      // bool — false for guests, no null check
auth()->logout();
```

Use [the login recipe](recipes/login-form.md) for request validation, CSRF and redirects.

---

## Permissions and roles

Every check returns a plain `bool` and denies guests, so you never need a null check first.
Several names in one call mean **all of them**:

```php-inline
auth()->can('posts.edit');
auth()->can('posts.edit', 'posts.publish');      // both
auth()->canAny('posts.edit', 'posts.publish');   // at least one
auth()->can(Permission::PostsEdit);              // your own backed enum works too

auth()->hasRole('admin');
auth()->hasRole('admin', 'editor');              // both
auth()->hasAnyRole('admin', 'editor');           // at least one
```

Matching is exact and case-sensitive. There is no wildcard, no admin bypass and no automatic
role-to-permission expansion: `getPermissions()` returns what the person may actually do, however
you choose to derive it.

Your grants are read **once** per check, so a model that queries a database or a directory inside
`getPermissions()` pays for one lookup, not one per permission.

---

## Require authentication and grants { #requiring-things-401-and-403 }

At the start of an action, choose the check that matches the access you need.
If the check fails, the exception stops the action before it changes anything.

```php-inline
auth()->requireLogin();
auth()->requirePermission('posts.edit', 'posts.publish');   // all of them
auth()->requireRole('admin');
```

For a guest, the check raises `UnauthenticatedException` (401). For a signed-in
person without the required grant, it raises `ForbiddenException` (403). NAF
provides error pages for both. If guests should see a login form instead, you
can catch the exceptions in the controller.

```php-inline
use Naf\Auth\Exceptions\{ForbiddenException, UnauthenticatedException};

try {
    auth()->requirePermission('posts.edit');
} catch (UnauthenticatedException) {
    return redirect('/login');
} catch (ForbiddenException $e) {
    return json(['error' => $e->getMessage()], $e->getStatusCode());
}
```

Even if `$configured` is empty, `requirePermission(...$configured)` still requires
a login. When either of two permissions is enough, use `canAny()`.

```php-inline
if (!auth()->canAny('posts.edit', 'posts.publish')) {
    throw new ForbiddenException();
}
```

---

## Per-object rules

When "may edit" depends on *which* object, register a rule for that class:

```php-inline
// Add this to the auth configuration in app/config.php.
'policies' => [
    Post::class => static fn(IdentityInterface $user, string $action, Post $post): bool
        => $action === 'edit' && $post->authorId === $user->getIdentifier(),
],
```

The bootstrap registers these callbacks. Application logic only asks:

```php-inline
auth()->allows('edit', $post);
```

A resource check requires a matching policy. Global permissions do not override its denial.
The exact class wins, then its nearest registered parent.

---

## Sessions

With `naf/session` installed, a successful login is remembered and the session ID is rotated —
a login that cannot rotate its ID is aborted rather than published. Only two values are stored:

```php-inline
$_SESSION['auth'] = ['provider' => 'database', 'identifier' => '42'];
```

`auth()->logout()` clears the login and rotates the ID again, leaving the rest of the session
(carts, flashes, language) untouched except for the configured authentication secrets.

When using Form with Auth 0.2.3 or earlier, call `Naf\Form\csrf()->generate()` after a
successful login, adoption of a verified identity, and logout. This replaces the token issued
under the previous authentication state; session ID rotation alone does not replace it.
Reload forms opened before the change. The [login recipe](recipes/login-form.md) includes
this rotation.

Auth 0.2.4's session adapter removes secrets from the previous authentication state after
successful authentication or adoption of a verified identity, and on logout. The default
reset list contains `_csrf`. Form creates a fresh token the next time `csrf()->token()` is
called. Open forms from before the change must be reloaded. Other session data, such as
carts and language preferences, survives. Failed credential checks do not rotate the token.

Applications can extend the reset list in `app/config.php`; retain `_csrf` when using Form:

```php-inline
return ['auth' => ['session_reset_keys' => ['_csrf', 'step_up']]];
```

| Key | Type | Default | Effect |
|---|---|---|---|
| `auth:session_reset_keys` | list of strings | `['_csrf']` | Session values removed at login, identity adoption and logout |

Custom `StateStoreInterface` implementations remain responsible for their own trust-boundary
cleanup. The explicit `csrf()->generate()` calls in the login recipe remain valid on both
old and new Auth releases.

Turn persistence off for a stateless API:

```php-inline
// app/config.php
return ['auth' => ['session' => false]];
```

`auth:session` set to `true` requires Session. The default `null` enables persistence when
Session is installed; `false` disables it. A custom `StateStoreInterface` binding takes
precedence and can store the authentication record elsewhere.

---

## Remember a browser

To keep a device signed in after its session expires, follow the
[optional remembered login steps](recipes/login-form.md#keep-a-browser-signed-in).
Both remembered sign-ins and account previews require `naf/auth` 0.2.5 or later.

## Act as another account for a session

With `naf/auth` 0.2.6 and `naf/session`, an administrator can act as another
account across requests while keeping the original login. This is opt-in and
uses the default `SessionStateStore`. Configure the rule in your bootstrap,
before reading the login. Check the supplied accounts directly. For example,
if your identities return string role names:

```php
use Naf\Auth\Identity\IdentityInterface;

use function Naf\Auth\auth;

auth()->allowImpersonation(static function (IdentityInterface $owner, IdentityInterface $target): bool {
    foreach ($owner->getRoles() as $role) {
        if ($role === 'admin') {
            return true;
        }
    }

    return false;
});
```

Use separate CSRF-protected POST actions. In the start action, validate the
requested identifier and call `auth()->impersonate($identifier)` (integer or
string). In the return action, call `auth()->stopImpersonating()`. Redirect
after each action so forms receive fresh CSRF tokens. Make the return action
available to the target even if it has no administrative rights.

* `user()`, `id()`, grants and policies use the target immediately, including
  during error rendering. Ordinary writes are real. Keep password and other
  verification requirements in place. Never use the owner's privileges as a fallback.
* `authenticatedUser()` remains the original login. Use it for session validity
  and attribution. Record both IDs on writes and log the start and end. The
  plugin does not create an audit log. Show a persistent banner and a return
  action. All tabs in this session share the switch.
* Restoration reloads both accounts from the original provider and checks the
  rule again. When an account implements `RememberableIdentity`, its security
  version must still match. A revoked switch clears the switch and rejects the
  request. Let the exception interrupt dispatch. A still-valid owner can
  continue on the next request. In a worker that reuses Auth, call `reset()`
  between requests after binding the correct browser session.
* Switching clears the standard `_csrf` token. Login-bound session keys stay
  intact. Invalidate any custom per-user caches or tokens in the host when
  switching. Self-switches, nesting and issuing remembered credentials for
  the target are rejected. Logout clears both identities. Continue to call
  `RememberLogin::forget()` when signing out a remembered browser.

Existing applications can keep the callback APIs below. To migrate, remove the
dispatch wrapper when enabling the session rule. An open callback preview is
rejected on first access so it cannot silently gain write access.

## Preview another account

`auth()->runAs($identifier, $authorize, $work)` loads a target
through the signed-in provider. The authorization callback receives the original
identity and the target and must explicitly return true. Inside the work callback,
`user()`, roles, permissions and resource policies use the target. Use
`authenticatedUser()` for attribution. If the callback throws, Auth restores the original identity before propagating the exception.
Nested previews and remembered credentials for a preview are rejected.

For a preview across requests, install `naf/session` and supply an access policy.
This example allows anyone with the `admin` role to preview another account from
the same provider. Restrict the target in the callback if your application has
separate organizations or protected accounts.

```php-inline
use Naf\Auth\Session\SessionImpersonation;
use function Naf\Auth\auth;
use function Naf\Session\session;

$preview = new SessionImpersonation(
    auth(),
    session(),
    static fn ($owner, $target) => auth()->hasRole('admin'),
);
```

Wrap every request in
`$preview->run($dispatch)`, including authorization and rendering. Call
`$preview->start($identifier)` and `$preview->stop()` from CSRF-protected POST
handlers and redirect. A switch clears the NAF form token. Provider, identity,
authorization and available security versions are checked on each request.
Revocation rejects that request. The default session store clears previews on
login and logout. Custom stores must call `stop()` when the login changes.

Use `auth()->isImpersonating()` to detect the preview. The host controls what it may do. Show the effective identity and an exit
action, log the original actor and target, and block writes on the server for a
read-only preview. All tabs sharing the session share the preview.

## Multiple account sources { #several-sources }

Register as many as you like and name the one you mean. This fragment extends the quickstart
with the application-owned `ApiUserProvider` shown in [Writing your own provider](#writing-your-own-provider):

```php-inline
// auth.providers in app/config.php
// Import OrmProvider and your application's ApiUserProvider in that file.
'providers' => [
    'database' => OrmProvider::class,
    'api' => ApiUserProvider::class,
],
```

```php-inline
// Application logic

auth()->authenticate($credentials, 'api');   // only the API provider is asked
auth()->providerName();                     // 'api' after successful authentication
```

With one provider the name is optional. With several, `authenticate()` without one throws rather than
guessing. A failed attempt never falls through to the next source, and a restored login always
comes from the source it was created with — even when two sources use the same identifiers.

A configured class name must have a container binding. Custom provider factories belong in the
application bootstrap, alongside their dependencies. Import `Naf\app` with `use function`
and `Naf\Auth\Support\PasswordHasher` with `use`, plus your application's provider and client:

```php-inline
$container = app()->container();
$container->set(ApiUserProvider::class, static fn() => new ApiUserProvider(
    $container->get(UserApi::class),
    $container->get(PasswordHasher::class),
));
```

`ApiUserProvider`, `UserApi` and `ApiUser` are application types, not shipped NAF classes.
Import them from your application's namespace and bind `UserApi` to your backend client.
The factory matches the two constructor arguments in the provider example below. For a
directory login, use the actual four-argument provider setup in [LDAP authentication](auth-ldap.md#register-the-provider).

Provider resolution is lazy and uses `get()`; no implicit construction or autowiring fallback.
Finish booting the plugins and registering application dependencies before calling `auth()`.
Custom bindings made before the auth bootstrap take precedence; factories can also be replaced
before their first resolution. Additional imperative `addProvider()` and `policy()` calls belong
in the application bootstrap after the auth plugin has booted.

When constructing providers directly (for example in tests), pass their dependencies explicitly:
`DatabaseProvider($pdo, $hasher, $identityFactory)` and
`OrmProvider($repository, $hasher, $entityManager)`. `SessionStateStore` requires a `Session`.
The former `register()` and `resolveStore()` helpers have been removed; bootstrap owns this work.

`PasswordHasher` is a shared container service. To change the hashing algorithm or cost, bind
it in the application bootstrap before resolving providers:

```php-inline
$container->set(PasswordHasher::class, static fn() => new PasswordHasher(
    PASSWORD_BCRYPT, ['cost' => 12],
));
```

---

## Writing your own provider

A provider answers the same two questions for any backend. For usernames and hashes you store
yourself, extend `PasswordProvider` and the verification, the timing-safe rejection of unknown
accounts and the rehashing are already handled:

```php-inline
use Naf\Auth\Identity\IdentityInterface;
use Naf\Auth\Provider\PasswordProvider;
use Naf\Auth\Support\PasswordHasher;

final class ApiUserProvider extends PasswordProvider
{
    public function __construct(private readonly UserApi $api, PasswordHasher $hasher)
    {
        parent::__construct($hasher);
    }

    protected function findByUsername(string $username): ?IdentityInterface
    {
        return $this->api->byEmail($username);
    }

    protected function passwordHash(IdentityInterface $identity): ?string
    {
        return $identity instanceof ApiUser ? $identity->passwordHash : null;
    }

    public function find(string $identifier): ?IdentityInterface
    {
        return $this->api->byId($identifier);
    }

    /** Optional: keep hashes current as the cost grows. */
    protected function storePasswordHash(IdentityInterface $identity, string $hash): void
    {
        $this->api->updateHash($identity->getIdentifier(), $hash);
    }
}
```

When the credential check happens elsewhere, as with an LDAP bind, implement
`ProviderInterface` directly. Use `authenticate()` for the initial verification
and `find()` to reload an account later without asking for the password again.

After another mechanism has verified an identity, adopt it explicitly:

```php-inline
auth()->setIdentity($user, 'database');   // named: persisted like a normal login
auth()->setIdentity($user);               // unnamed: this request only
```

`setIdentity()` does not verify credentials. It throws `InvalidArgumentException` for an
inactive identity. With a provider name it also updates the state store when persistence is
enabled. Without a name it clears persisted authentication and sets the identity for this
request only.

`auth()->load('database', '42')` reloads an identity without signing in or changing session
state. It returns `null` for an unknown provider, empty identifier, missing or inactive account,
or a provider result whose identifier does not match. Session restoration uses the same checks.

---

## Reference

The following tables summarize the manager methods and public contracts.

**`auth()`** — the shared manager, registered by `bootstrap.php` and resolved on first use.

| Method | Answers |
| --- | --- |
| `addProvider(string $name, ProviderInterface\|string $provider)` | Register a source of accounts. |
| `hasProvider(string $name)` | Is that name taken? |
| `providers()` | The names of every registered source, in order. |
| `load(string $provider, string $identifier)` | Reload an account through a source, without signing anybody in. Touches no session. |
| `authenticate(CredentialsInterface $credentials, ?string $provider = null)` | Verify and sign in. `bool` |
| `setIdentity(IdentityInterface $identity, ?string $provider = null)` | Adopt an already verified identity; optionally persist it. No credential verification. |
| `logout()` / `reset()` | End the login / forget the loaded model without logging out. |
| `check()` / `user()` / `id()` / `providerName()` | Is anybody signed in, and who. |
| `authenticatedUser()` | Original signed-in identity, or null for a guest. |
| `allowImpersonation(callable $authorize)` | Enable session switching and check the owner and target on start and restoration. |
| `impersonate(string\|int $identifier)` | Start acting as another account from the same provider. |
| `stopImpersonating()` | End a session switch and return to the original login. |
| `isImpersonating()` | Whether a session switch or scoped callback is active. |
| `runAs(string $identifier, callable $authorize, callable $work)` | Run the callback with the authorized target and return its result. |
| `can(...$permissions)` / `canAny(...$permissions)` | All of them / at least one. `bool` |
| `hasRole(...$roles)` / `hasAnyRole(...$roles)` | All of them / at least one. `bool` |
| `policy(string $class, callable $rule)` / `allows($action, object $resource)` | Rules for one object. |
| `requireLogin()` / `requirePermission(...)` / `requireRole(...)` | The same checks, as 401/403. |

**Classes and contracts**

| Namespace | Name | Responsibility |
| --- | --- | --- |
| `Identity` | `UserInterface` | Your user model: identity, plus whether the account is open and what may be shown. |
| `Identity` | `UserProfile` | Display name, e-mail, and whether that address was actually confirmed. |
| `Identity` | `IdentityInterface` | Base identity contract: identifier, roles and permissions. |
| `Identity` | `Identity` | A ready-made identity for CLI tools and tests. |
| `Credentials` | `CredentialsInterface` | Marker for whatever a provider needs. |
| `Credentials` | `PasswordCredentials` | Username and password, redacted in debug output. |
| `Provider` | `ProviderInterface` | `authenticate()` and `find()`. |
| `Provider` | `PasswordProvider` | Base class for stored password hashes. |
| `Provider` | `DatabaseProvider` | Accounts accessed through an existing PDO connection. |
| `Provider` | `OrmProvider` | Accounts stored with `naf/orm`. |
| `Provider` | `ModelRepository` | A repository built from a model class, so you need not write an empty one. |
| `Session` | `StateStoreInterface` | Read, write and clear the two persisted values. |
| `Session` | `SessionStateStore` | The `naf/session` implementation, with ID rotation. |
| `Session` | `SessionImpersonation` | Recheck and apply an account preview across requests. |
| `Remember` | `RememberableIdentity` | Identity with a security version for revoking device credentials. |
| `Remember` | `RememberLogin` | Issue, resume and forget a device login. |
| `Remember` | `RememberStore` | Persist and revoke device credentials with PDO. |
| `Support` | `PasswordHasher` | Hashing, rehash detection, decoy verification. |
| `Exceptions` | `UnauthenticatedException` | 401. |
| `Exceptions` | `ForbiddenException` | 403. |

See [Authentication architecture](auth-architecture.md) for provider resolution, restoration
and session rotation.

---
