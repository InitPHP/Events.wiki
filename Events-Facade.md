# `Events` Facade

`InitPHP\Events\Events` is the high-level, static entry point. It is a thin
forwarder over a single shared [`Event`](API-Reference#class-initphpeventsevent)
instance held in a private static property, so calls from anywhere in your
codebase land in the same listener registry.

```php
use InitPHP\Events\Events;

Events::on('app.boot', function () { /* … */ });
Events::trigger('app.boot');
```

## When to use this API

Reach for the `Events` facade when:

- You want a **global, app-wide** hook registry, in the spirit of
  WordPress `do_action` / `add_action`.
- You need to **stop a chain** by returning `false` from a listener.
- You want **variadic arguments** at the call site (`Events::trigger($n, $a, $b, $c)`)
  rather than passing them as an array.
- You want the optional **simulate** and **debug** modes — see
  [Simulate & Debug Mode](Simulate-and-Debug).

If you prefer dependency-injecting an event bus, or you need
`once()` semantics or fine-grained `removeListener()` calls, use the
[low-level `EventEmitter`](EventEmitter) instead.

## The full surface

```php
namespace InitPHP\Events;

class Events
{
    const PRIORITY_HIGH   = 10;
    const PRIORITY_NORMAL = 100;
    const PRIORITY_LOW    = 200;

    public static function on(string $name, callable $callback, int $priority = self::PRIORITY_LOW): void;
    public static function trigger(string $name, ...$arguments): bool;

    public static function setSimulate(bool $simulate = false): Event;
    public static function getSimulate(): bool;

    public static function setDebugMode(bool $debugMode = false): Event;
    public static function getDebugMode(): bool;
    public static function getDebug(): array;
}
```

Every static method forwards to the same singleton `Event` object via
`__callStatic`, so configuration is process-global. The facade also defines
an instance `__call`, so `(new Events)->on(...)` works identically — but in
practice everyone uses the static form.

## `Events::on(string $name, callable $callback, int $priority = PRIORITY_LOW)`

Registers a listener for the given event name.

```php
Events::on('user.registered', function (array $user) {
    error_log('new user: ' . $user['email']);
});
```

- `$name` is **case-insensitive** — it is lowercased internally, so
  `'user.registered'` and `'User.Registered'` reference the same event.
- `$callback` can be **any PHP callable**: a closure, a `'function_name'`
  string, a `[$object, 'method']` pair, an `[ClassName::class, 'method']`
  static pair, or an invokable object. See
  [Listeners & Priorities](Listeners-and-Priorities#what-counts-as-a-listener).
- `$priority` is accepted as an integer hint. The constants
  `PRIORITY_HIGH` (10), `PRIORITY_NORMAL` (100), and `PRIORITY_LOW` (200)
  are exposed as semantic shorthands.
- **Returns `void`.** This makes it different from `EventEmitter::on()`,
  which is chainable.

> **Ordering note.** In the current implementation, listeners fire in
> **registration order**. If exact ordering matters, register listeners in
> the order you want them to run, or use the [`EventEmitter`](EventEmitter)
> if you need per-listener removal so you can re-attach in a specific
> sequence. See [Listeners & Priorities](Listeners-and-Priorities) for the
> full discussion.

## `Events::trigger(string $name, ...$arguments): bool`

Invokes every registered listener for `$name`, in order, passing the
variadic `$arguments` straight through to each callable.

```php
Events::trigger('user.registered', $user, 'web');
// is equivalent to, for each listener $L:
//   $L($user, 'web');
```

The return value is:

- `true` if all listeners ran (or there were none registered).
- `false` as soon as **any** listener returns `false` — remaining listeners
  are then skipped.

```php
Events::on('save', function () { return false; });          // veto
Events::on('save', function () { echo "never runs\n"; });

$ok = Events::trigger('save');
var_dump($ok); // bool(false)
```

Any other return value (`null`, `true`, strings, objects, …) is treated as
"continue". See [Stopping Propagation](Stopping-Propagation) for patterns
that build on this contract.

If `$name` is not a string, `Events::trigger` throws
`\InvalidArgumentException`.

## `Events::setSimulate(bool $simulate)` / `getSimulate()`

Toggle **simulate mode**. When `true`, `trigger()` still iterates the
listener list (so you still get accurate debug records), but it does
**not** invoke any callback — every listener is treated as if it returned
`true`. Use this in tests, dry-runs, or "what would happen" debug pages.

```php
Events::setSimulate(true);
Events::on('mailout', function () { /* sends real email */ });
Events::trigger('mailout'); // returns true; no email sent
Events::setSimulate(false);
```

Full discussion: [Simulate & Debug Mode](Simulate-and-Debug).

## `Events::setDebugMode(bool $debugMode)` / `getDebugMode()` / `getDebug()`

Toggle **debug mode**. When `true`, every `trigger()` call appends one
record per invoked listener to an internal log, which you can retrieve via
`Events::getDebug()`:

```php
Events::setDebugMode(true);

Events::on('boot', function () { usleep(1500); });
Events::trigger('boot');

print_r(Events::getDebug());
/*
Array
(
    [0] => Array
        (
            [start] => 1716567121.4521
            [end]   => 1716567121.4538
            [event] => boot
        )
)
*/
```

Full discussion: [Simulate & Debug Mode](Simulate-and-Debug).

## How the singleton is constructed

The static facade lazily creates a single `Event` instance on first use:

```php
// src/Events.php (paraphrased)
protected static $Instance;

protected static function getInstance(): Event
{
    if (!isset(self::$Instance)) {
        self::$Instance = new Event();
    }
    return self::$Instance;
}
```

Practical consequences:

- **Process-global state.** All listeners and the simulate/debug flags
  live in that one instance.
- **Per-request lifecycle.** In PHP-FPM / CLI, the singleton is rebuilt on
  every request. There is no cross-request persistence — register your
  listeners on every boot.
- **No reset.** There is no public `reset()` method. If you need a clean
  slate inside a single process (e.g. between test cases), instantiate a
  fresh [`EventEmitter`](EventEmitter) instead.

## A complete example

```php
<?php
require __DIR__ . '/vendor/autoload.php';

use InitPHP\Events\Events;

Events::setDebugMode(true);

// audit log
Events::on('order.placed', function (array $order) {
    error_log("order placed: {$order['id']}");
});

// loyalty points
Events::on('order.placed', function (array $order) {
    if ($order['total'] >= 100) {
        echo "Awarded loyalty points to {$order['user']}\n";
    }
});

// fraud check — can veto downstream listeners
Events::on('order.placed', function (array $order) {
    return $order['total'] < 10_000; // returning false stops the chain
});

// shipping (skipped if fraud check vetoed above)
Events::on('order.placed', function (array $order) {
    echo "ship to {$order['address']}\n";
});

$ok = Events::trigger('order.placed', [
    'id'      => 42,
    'user'    => 'jane',
    'email'   => 'jane@x.test',
    'total'   => 250,
    'address' => 'Somewhere 1',
]);

echo $ok ? "✔ completed\n" : "✘ vetoed\n";
print_r(Events::getDebug());
```

## See also

- [`EventEmitter`](EventEmitter) — the same engine, exposed as an
  instantiable object.
- [Listeners & Priorities](Listeners-and-Priorities) — how callables are
  resolved and how ordering actually behaves.
- [Stopping Propagation](Stopping-Propagation) — the full `return false`
  contract.
- [Simulate & Debug Mode](Simulate-and-Debug) — testing and observability.
- [API Reference](API-Reference) — every method, constant, and exception.
