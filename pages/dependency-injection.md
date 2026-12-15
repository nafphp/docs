---
title: Dependency injection
---

# Dependency injection

In the [product controller](controllers.md#dependencies), the constructor asks for a
`ProductService`. There's no call to `new ProductService()` in the controller. NAF
creates the service and passes it in when it builds the controller. In a test you
can supply the dependency yourself. That's constructor injection.

The default container can work out how to build many concrete classes from their
constructor types. This is called **autowiring**. You still get to decide which
implementation to use for an interface, how to supply settings and which objects to
share. The examples below use the default `AutoResolvingContainer`, which wraps
the PSR-11 `Container`.

## Autowiring without registration

```php-inline
use function Naf\app;

final class Clock
{
    public function now(): \DateTimeImmutable { return new \DateTimeImmutable(); }
}

final class ReportService
{
    public function __construct(public readonly Clock $clock) {}
}

$reports = app()->container()->make(ReportService::class);
// Both ReportService and its Clock dependency are constructed without set().
```

NAF calls `make()` automatically for [controller classes](controllers.md) and
[class-based event listeners](events.md). With `naf/cli`, application
[commands](console.md) are also built this way. Declare required services in their
constructors; concrete dependencies whose own constructors can be resolved need no
registration.

Autowiring applies to constructors. Controller action arguments and route closure arguments
come from route parameters; event handler arguments come from the event payload.

## Register and retrieve services

```php-inline
use function Naf\app;

$container = app()->container();
$container->set('clock', fn() => new \DateTimeImmutable());
$clock = $container->get('clock');
```

A closure runs lazily on the first `get()`. Its result is cached; later calls return the same
instance. You can also register an already constructed object. Register services when you
need an interface binding, custom construction or a shared instance.

Use class or interface names as keys for constructor injection:

```php-inline
use App\Mail\SmtpMailer;
use App\Mail\MailerInterface;
use function Naf\app;

// These are application-owned example classes.
$container = app()->container();
$container->set(MailerInterface::class, fn() => $container->make(SmtpMailer::class));
```

A constructor parameter typed as `MailerInterface` now receives the registered `SmtpMailer`.
Its own constructor dependencies are autowired by `make()`.

A factory closure may accept the wrapped base container as its first argument. That is
`Naf\Core\Container` in the default setup, which has no `make()` method. Capture the outer
container as above when a factory needs autowiring.

## get() versus make()

| Call | Behaviour |
|---|---|
| `get($id)` | Retrieve a registered or singleton-cached service. No autowiring fallback; missing services throw `ServiceNotFoundException`. |
| `make($class, $parameters = [], $singleton = false)` | Construct a concrete class and resolve constructor dependencies. |
| `has($id)` | Check registrations and cached instances. It does not mean any constructible class is registered. |
| `set($id, $factoryOrObject)` | Register or replace a service, clearing its old cached instance. |
| `reset($id)` | Remove a registration and its cached instance. |

Calling `make(ReportService::class)` does not register the resulting object. A subsequent
`get(ReportService::class)` still throws unless the service was registered or built with
`singleton: true`.

## Constructor parameters

```php-inline
use function Naf\app;

final class GreetingService
{
    public function __construct(private string $prefix = 'Hello') {}
    public function greet(string $name): string { return $this->prefix . ', ' . $name; }
}

$service = app()->container()->make(GreetingService::class, ['prefix' => 'Welcome']);
echo $service->greet('Ada');
```

Explicit values can be passed by parameter name, as above, or by zero-based position.
Named values take precedence over positional values. They apply to the class being built,
not recursively to its dependencies.

For each remaining parameter with a single class or interface type, the container:

1. Retrieves a registered or cached service under that exact type name.
2. Uses `null` if no service exists and the type is nullable, even for a concrete class.
3. Otherwise recursively builds an instantiable concrete class.
4. Throws `ServiceNotFoundException` if the required type cannot be resolved. Required
   interfaces and abstract classes need a binding or an explicitly supplied object.

Scalar and other built-in types use an explicit value, their default or `null` when allowed.
Registering a key such as `'prefix'` does not inject a `$prefix` constructor parameter.

!!! note "Unmatched explicit values fill required scalar parameters"
    When you pass explicit values but none matches a required scalar parameter by name or
    position, the container does not fail. A parameter typed `array` receives the whole array
    you passed, and any other scalar parameter receives the value when you passed exactly one.
    Queue and Schedule rely on this: a job's `array $payload` constructor parameter receives
    the queued payload, whatever its keys are.

    The same rule also accepts mistakes. For a class with a required `int $timeout`, the
    misspelled `make(ApiClient::class, ['tiemout' => 5])` still sets `$timeout` to 5. Check
    parameter names when you pass values by name.

Configure such values through `make()` parameters or a factory. Union and intersection
types are not autowired; supply an explicit value when no default or nullable fallback exists.
Circular constructor dependencies throw `ContainerException`.

## Instance lifetime

If you've ever replaced a service and wondered why an existing object still uses
the original, [When services are shared](deep-dive/service-lifetimes.md) walks
through that situation with a short script you can run in your application.

By default each `make()` creates a new object, including unregistered concrete dependencies.
Registered dependencies are shared through `get()`.

`make(ReportService::class, singleton: true)` caches and registers the result, making it
available to `get()` and future constructor injection. Later calls with `singleton: true`
reuse the cached instance; dependencies built along the way are not separately registered.
`make()` without that flag still constructs a new object, even if that class is registered.

To share a concrete dependency only when a consumer needs it, register a factory
in the application bootstrap. For example, two reports can use the same clock.

```php-inline
use function Naf\app;

final class ReportClock {}

final class Report
{
    public function __construct(public readonly ReportClock $clock) {}
}

$container = app()->container();
$container->set(ReportClock::class, static fn() => $container->make(ReportClock::class));

$first = $container->make(Report::class);
$second = $container->make(Report::class);
// The reports are separate objects. Both receive the same ReportClock.
```

A shared service lives in its container. PHP-FPM normally creates a new application for
each request. A queue worker or a host that calls `handle()` repeatedly can keep the same
container across jobs or requests. Check the dependencies of a shared service too.
For example, an object that holds the current account could expose it to the next user.
Replacing or resetting a binding affects future lookups. Existing consumers retain
their references.

`make()`, `set()` and `reset()` extend PSR-11. With a container that is not an
`AutoResolvingContainer`, the dispatcher first uses a bound controller; otherwise it
constructs the controller without arguments. The event manager also constructs class
listeners without arguments in that setup.

## Custom writable containers

Framework **0.2.12+** provides `Naf\Contracts\MutableContainerInterface`, extending PSR-11 with:

- `set(string $id, callable|object $factory): void`
- `reset(string $id): void`

Both built-in containers implement it. `App::__construct(MutableContainerInterface $container)`
and `AutoResolvingContainer::__construct(MutableContainerInterface $container)` require the
contract directly in their native parameter types. Custom writable containers must implement
this interface; PHP rejects a read-only PSR-11 container with `TypeError` before either
constructor body or application boot runs.

Ordinary applications using the built-in containers and `app()->run()` need no bootstrap
changes. `App::container()` retains its PSR-11 return type; its PHPDoc exposes the writable
contract. Factories still receive the wrapped base container, while autowiring belongs to
`make()` on the decorator.

## Where registration belongs

Put any application service registrations in `bootstrap.php`, after requiring Composer's
autoloader and before `app()->run()`. The first `app()` call boots the framework and plugins.
Do not resolve an application service from a route file before its bootstrap registration exists.

Use constructor injection for required dependencies. String keys remain useful for explicitly
looked-up services, but do not automatically bind an interface or class of another name.

See [Application lifecycle](lifecycle.md) for boot order and [Testing](testing.md) for replacing dependencies in tests.
