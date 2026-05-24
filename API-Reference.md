# API Reference

Complete reference for every public class, interface, method, and
constant exported by `initphp/events`. Companion narrative pages are
linked where useful.

- Namespace: `InitPHP\Events\*`
- Composer package: [`initphp/events`](https://packagist.org/packages/initphp/events)
- Source tree: [`src/`](https://github.com/InitPHP/Events/tree/main/src)

## Class: `InitPHP\Events\Events`

The static facade. Defined in [`src/Events.php`](https://github.com/InitPHP/Events/blob/main/src/Events.php).
Detailed narrative: [`Events` facade](Events-Facade).

```php
final class Events
{
    const PRIORITY_HIGH   = Event::PRIORITY_HIGH;   // 10
    const PRIORITY_NORMAL = Event::PRIORITY_NORMAL; // 100
    const PRIORITY_LOW    = Event::PRIORITY_LOW;    // 200
}
```

The class declares no public methods of its own; every call is
forwarded via `__callStatic` / `__call` to a lazily-constructed
singleton [`Event`](#class-initphpeventsevent) instance.

### Constants

| Name | Value | Purpose |
| --- | --- | --- |
| `PRIORITY_HIGH` | `10` | Semantic shorthand for "run early". |
| `PRIORITY_NORMAL` | `100` | Default for `EventEmitter::on()`. |
| `PRIORITY_LOW` | `200` | Default for `Events::on()`. |

> **Ordering.** See [Listeners & Priorities](Listeners-and-Priorities) —
> in the current implementation, listeners run in registration order
> regardless of these values.

### Static methods (forwarded to `Event`)

```php
public static function on(string $name, callable $callback, int $priority = Event::PRIORITY_LOW): void
public static function trigger(string $name, ...$arguments): bool

public static function setSimulate(bool $simulate = false): Event
public static function getSimulate(): bool

public static function setDebugMode(bool $debugMode = false): Event
public static function getDebugMode(): bool
public static function getDebug(): array
```

Each method is documented under [`Class: Event`](#class-initphpeventsevent)
below — `Events` simply exposes them statically.

## Class: `InitPHP\Events\Event`

The implementation behind the [`Events`](#class-initphpeventsevents) facade.
You can instantiate it directly if you want an "isolated" facade-style
object (e.g. in tests). Defined in [`src/Event.php`](https://github.com/InitPHP/Events/blob/main/src/Event.php).

```php
final class Event
{
    const PRIORITY_HIGH   = 10;
    const PRIORITY_NORMAL = 100;
    const PRIORITY_LOW    = 200;
}
```

Internally, an `Event` owns a private `EventEmitter` instance and
delegates listener storage to it. The simulate/debug flags live on
`Event` itself.

### Constructor

```php
public function __construct()
```

Instantiates a fresh internal `EventEmitter`. Takes no arguments.

### `on(string $name, callable $callback, int $priority = self::PRIORITY_LOW): void`

Registers a listener. Forwards to `EventEmitter::on()`. Throws
`\InvalidArgumentException` via the underlying emitter if `$name` is
not a string, `$callback` is not callable, or `$priority` is not an
integer.

Returns `void` (unlike `EventEmitter::on()`, which is chainable).

### `trigger(string $name, ...$arguments): bool`

Walks the listener list for `$name` and invokes each one with the
variadic `$arguments` unpacked positionally.

- Returns `true` if all listeners ran (or none were registered).
- Returns `false` as soon as any listener returns strict `false`; the
  remaining listeners are skipped.
- Records one row to the debug log per listener invocation when
  [debug mode](Simulate-and-Debug#debug-mode) is on.
- Does not invoke listeners when [simulate mode](Simulate-and-Debug#simulate-mode)
  is on, but still records debug rows.
- Throws `\InvalidArgumentException` if `$name` is not a string.

### `setSimulate(bool $simulate = false): self` / `getSimulate(): bool`

Toggle and read the simulate flag. Throws `\InvalidArgumentException`
if a non-boolean is passed. See
[Simulate & Debug Mode](Simulate-and-Debug#simulate-mode).

### `setDebugMode(bool $debugMode = false): self` / `getDebugMode(): bool`

Toggle and read the debug flag. Throws `\InvalidArgumentException` if
a non-boolean is passed. See
[Simulate & Debug Mode](Simulate-and-Debug#debug-mode).

### `getDebug(): array`

Returns the in-memory debug log — a flat array of rows of the form
`['start' => float, 'end' => float, 'event' => string]`. The array
accumulates across the lifetime of the object; there is no public
clear method.

### `__debugInfo(): array`

Hook for `var_dump()`. Returns:

```php
[
    'simulate'  => bool,
    'debugMode' => bool,
    'debugData' => array,
]
```

The internal `EventEmitter` and its listener registry are deliberately
not exposed in the debug payload.

## Class: `InitPHP\Events\EventEmitter`

The low-level emitter. Defined in
[`src/EventEmitter.php`](https://github.com/InitPHP/Events/blob/main/src/EventEmitter.php).
Implements [`EventEmitterInterface`](#interface-initphpeventseventemitterinterface).
Detailed narrative: [`EventEmitter`](EventEmitter).

```php
class EventEmitter implements EventEmitterInterface
{
    // see methods below
}
```

### `on(string $event, callable $listener, int $priority = 100): self`

Registers a normal listener. Returns `$this` (chainable). Throws
`\InvalidArgumentException` on type mismatch.

### `once(string $event, callable $listener, int $priority = 100): self`

Registers a one-shot listener. After the first `emit($event)`, all
`once` listeners for that event are removed as a group. Returns
`$this`. Same validation as `on()`.

### `emit(string $event, array $arguments = []): void`

Invokes every listener (both `on` and `once`) registered for
`$event`, in registration order. Arguments are unpacked positionally
by `call_user_func_array`. Throws `\InvalidArgumentException` if
`$event` is not a string or `$arguments` is not an array.

Returns `void`. Does **not** short-circuit on listeners returning
`false` — use the [`Events` facade](Events-Facade) if you need that
contract.

### `removeListener(string $event, callable $listener): void`

Removes a specific listener from both the `on` and `once` queues for
`$event`. Matching uses strict equality (`===`); two distinct closure
objects with identical bodies are not equal. Throws on type mismatch.
No-op if the listener is not found.

### `removeAllListeners(?string $event = null): void`

With an event name, clears every listener (both queues) for that
event. With `null`, clears the entire registry — every event, every
listener. Throws `\InvalidArgumentException` if `$event` is provided
but is not a string.

### `listeners(?string $event = null): array`

Returns the current listener snapshot.

- `listeners('user.login')` — flat list of listeners for that event.
- `listeners()` — flat list of every listener across every event.

The returned array is a copy; mutating it does not affect the
registry.

## Interface: `InitPHP\Events\EventEmitterInterface`

Defined in [`src/EventEmitterInterface.php`](https://github.com/InitPHP/Events/blob/main/src/EventEmitterInterface.php).
Implemented by [`EventEmitter`](#class-initphpeventseventemitter).

```php
interface EventEmitterInterface
{
    public function on(string $event, callable $listener, int $priority = 100);
    public function once(string $event, callable $listener, int $priority = 100);

    public function emit(string $event, array $arguments = []): void;

    public function removeListener(string $event, callable $listener): void;
    public function removeAllListeners(?string $event = null): void;

    public function listeners(?string $event = null): array;
}
```

Use this type-hint in code that should accept either the bundled
`EventEmitter` or your own implementation:

```php
final class OrderService
{
    public function __construct(private EventEmitterInterface $bus) {}
}
```

## Backwards-compatibility aliases

Defined in [`src/aliases.php`](https://github.com/InitPHP/Events/blob/main/src/aliases.php),
autoloaded via Composer's `files` directive. They map the legacy
`InitPHP\EventEmitter\*` namespace onto the new canonical classes:

```php
class_alias(
    \InitPHP\Events\EventEmitter::class,
    'InitPHP\\EventEmitter\\EventEmitter'
);
class_alias(
    \InitPHP\Events\EventEmitterInterface::class,
    'InitPHP\\EventEmitter\\EventEmitterInterface'
);
```

Both aliases are guarded by `class_exists($name, false)` /
`interface_exists($name, false)` to avoid duplicate-declaration fatals
if a stale copy of the deprecated `initphp/event-emitter` package
somehow still ships alongside.

Treat the aliases as a transition aid; see [Migration Guide](Migration-Guide).

## Exceptions

The library throws **only** built-in PHP exception types — there are
no package-specific exception classes.

| Thrown by | Type | When |
| --- | --- | --- |
| `Events::on()`, `Events::trigger()` (via `Event`) | `\InvalidArgumentException` | `$name` not a string, simulate/debug flags not boolean. |
| `EventEmitter::on()` / `once()` / `removeListener()` | `\InvalidArgumentException` | `$event` not a string, `$listener` not callable, `$priority` not an integer. |
| `EventEmitter::emit()` | `\InvalidArgumentException` | `$event` not a string, `$arguments` not an array. |
| `EventEmitter::removeAllListeners()` / `listeners()` | `\InvalidArgumentException` | `$event` is provided but is not a string. |

Listeners themselves can throw anything; the package does not catch
listener exceptions — they propagate out of `trigger()` / `emit()` to
the caller.

## See also

- [Home](Home) — wiki entry point.
- [`Events` facade](Events-Facade) — narrative reference for the
  static API.
- [`EventEmitter`](EventEmitter) — narrative reference for the
  object-oriented API.
- [Listeners & Priorities](Listeners-and-Priorities) — what a listener
  can be and how ordering works.
- [Stopping Propagation](Stopping-Propagation) — the `return false`
  contract on `Events::trigger()`.
- [Simulate & Debug Mode](Simulate-and-Debug) — testing and timing.
- [Migration Guide](Migration-Guide) — coming from
  `initphp/event-emitter`.
