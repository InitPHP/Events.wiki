# Listeners & Priorities

This page covers the mechanics shared by both APIs: what counts as a
listener, how event names are normalised, and how the `$priority`
parameter actually behaves.

## What counts as a listener

Any value PHP recognises as a `callable` is a valid listener. Both
`Events::on()` and `EventEmitter::on()`/`once()` validate this with
`is_callable()` and throw `\InvalidArgumentException` otherwise.

```php
use InitPHP\Events\Events;

// 1. Closure (most common)
Events::on('e', function ($x) { /* … */ });

// 2. Arrow function (PHP 7.4+)
Events::on('e', fn ($x) => doSomething($x));

// 3. Named function as a string
function my_listener($x) { /* … */ }
Events::on('e', 'my_listener');

// 4. Instance method
class Mailer {
    public function send($user) { /* … */ }
}
$mailer = new Mailer();
Events::on('user.registered', [$mailer, 'send']);

// 5. Static method
class Audit {
    public static function record($x) { /* … */ }
}
Events::on('e', [Audit::class, 'record']);
// or: Events::on('e', 'Audit::record');

// 6. Invokable object
class Webhook {
    public function __invoke($event) { /* … */ }
}
Events::on('order.placed', new Webhook());
```

Listeners can accept **any number of parameters**. The arguments passed
to `trigger()` / `emit()` are forwarded positionally via
`call_user_func_array`, so the listener simply lists them:

```php
Events::on('order.placed', function (array $order, string $source, int $version) {
    /* … */
});

Events::trigger('order.placed', $order, 'web', 2);
```

If your listener declares fewer parameters than were supplied, PHP
silently ignores the extras. If it declares **more**, you will get a
`TypeError` (PHP 8+) or a warning + `null` for missing scalars.

## Return values

| Return from listener | `Events::trigger()` reaction | `EventEmitter::emit()` reaction |
| --- | --- | --- |
| `false` (strict) | **Stops** the chain; `trigger()` returns `false` | Ignored — the next listener still runs |
| Anything else (`null`, `true`, string, object, …) | Continue to the next listener | Continue to the next listener |

`EventEmitter::emit()` does not look at return values; it returns
`void`. If you need veto semantics, use the [`Events` facade](Events-Facade)
or read [Stopping Propagation](Stopping-Propagation).

## Event names are case-insensitive

Both APIs **lowercase** event names before they touch the internal
registry. These all reference the same event:

```php
Events::on('User.Registered', $a);
Events::on('user.registered', $b);
Events::on('USER.REGISTERED', $c);

Events::trigger('user.registered'); // fires $a, $b, $c
```

Choose one convention and stick with it for readability. Dot-separated
lowercase (`namespace.action`) is common; underscored (`user_registered`)
or kebab (`user-registered`) work just as well — pick whatever your
codebase already does.

Empty string `''` is technically a valid name (though not recommended).
`null`, integers, or other non-strings throw `\InvalidArgumentException`.

## Ordering: registration order is the only guaranteed order

Listeners are invoked in the **order they were registered**. This is the
guarantee you can rely on:

```php
use InitPHP\Events\Events;

Events::on('boot', function () { echo "1\n"; });
Events::on('boot', function () { echo "2\n"; });
Events::on('boot', function () { echo "3\n"; });

Events::trigger('boot');
```

```text
1
2
3
```

The `$priority` parameter and the `Events::PRIORITY_HIGH` / `PRIORITY_NORMAL`
/ `PRIORITY_LOW` constants exist on the public API — but in the current
implementation they do **not** re-order listeners. Both of these execute
in the same insertion order:

```php
Events::on('boot', fn() => print("first registered\n"),  Events::PRIORITY_LOW);
Events::on('boot', fn() => print("second registered\n"), Events::PRIORITY_HIGH);
```

```text
first registered
second registered
```

### Practical guidance

- **Treat registration order as authoritative.** If a particular
  listener must run before others, register it first.
- **Pass the priority anyway when it expresses intent.** Future versions
  may honour it; for now the constants serve as readable documentation
  of *intent*:

  ```php
  Events::on('cache.invalidate', $busterFn,  Events::PRIORITY_HIGH);   // 10
  Events::on('cache.invalidate', $logger,    Events::PRIORITY_NORMAL); // 100
  Events::on('cache.invalidate', $metricsFn, Events::PRIORITY_LOW);    // 200
  ```

- **Use a single registration site.** A bootstrap module that wires every
  listener in one place gives you a clear, top-to-bottom view of the
  execution order. Avoid scattering `Events::on()` calls across the
  codebase if order matters.

## Duplicate listeners

The same callable can be registered multiple times — it will fire as
many times as it was attached. Re-registering does not de-duplicate:

```php
$cb = function () { echo "tick\n"; };

Events::on('clock', $cb);
Events::on('clock', $cb);
Events::trigger('clock');
// → tick
//   tick
```

`EventEmitter::removeListener($event, $cb)` removes **all** instances of
that callable in one call.

## See also

- [Stopping Propagation](Stopping-Propagation) — the `return false`
  contract on `Events::trigger()`.
- [`Events` facade](Events-Facade) and [`EventEmitter`](EventEmitter) —
  the two APIs that expose this behaviour.
- [API Reference](API-Reference) — exact method signatures and
  exceptions.
