# FAQ

Short answers to common questions. The longer-form material lives in
the linked reference pages.

## What's the difference between `Events` and `EventEmitter`?

`Events` is a **static facade** over a single shared `Event` instance;
`EventEmitter` is the **instantiable, dependency-injectable** sibling.

| | `Events` facade | `EventEmitter` |
| --- | --- | --- |
| Registry | one global, shared | one per instance |
| `on()` returns | `void` | `$this` (fluent) |
| `once()` available | — | ✅ |
| Stops chain on `false` return | ✅ | — |
| Arguments | varargs | array |
| Simulate / debug mode | ✅ | — |
| Removal API | — | ✅ |

See [`Events` facade](Events-Facade) vs [`EventEmitter`](EventEmitter)
for the full comparison.

## Which one should I use?

- Use **`Events`** when you want WordPress-style global hooks and
  ergonomic varargs at the call site.
- Use **`EventEmitter`** when you want testability, `once()` listeners,
  fine-grained removal, or a bus you can pass through your DI
  container.

You can use both side-by-side — they do not share state.

## Do priorities actually re-order listeners?

In the current implementation, **no** — listeners execute in
registration order, regardless of the `$priority` value passed. The
`Events::PRIORITY_HIGH` / `PRIORITY_NORMAL` / `PRIORITY_LOW` constants
exist as public, semantic shorthands and may be honoured in a future
release. For now, register listeners in the order you want them to
fire.

Background: [Listeners & Priorities](Listeners-and-Priorities#ordering-registration-order-is-the-only-guaranteed-order).

## Are event names case-sensitive?

No. Both APIs lowercase the event name before storing or looking it up,
so `'User.Registered'`, `'user.registered'`, and `'USER.REGISTERED'`
reference the same event. Choose one convention and stick with it.

## How do I pass multiple arguments?

```php
// Events facade — varargs
Events::trigger('order.placed', $order, 'web', 2);

// EventEmitter — array
$bus->emit('order.placed', [$order, 'web', 2]);
```

Listeners always receive the arguments unpacked positionally:

```php
function (array $order, string $source, int $version) { /* … */ }
```

## How do I stop the chain?

Return strict `false` from a listener attached via the
[`Events` facade](Events-Facade); `trigger()` will return `false` and
skip the remaining listeners. `EventEmitter::emit()` does **not**
short-circuit on `false` — see [Stopping Propagation](Stopping-Propagation)
for the patterns that work there.

## Can a listener mutate the event payload?

Yes — pass the payload by reference if it is an array or object, and
mutate it in place:

```php
Events::on('user.before_save', function (array &$user) {
    $user['email'] = strtolower($user['email']);
});

$user = ['email' => 'JANE@example.com'];
Events::trigger('user.before_save', $user);

echo $user['email']; // jane@example.com
```

Objects are passed by handle in PHP — mutations propagate without any
ampersand.

## Can the same callable be registered twice?

Yes. It will fire twice. Re-registering does not deduplicate.
`EventEmitter::removeListener()` removes **all** instances of that
callable in one call.

## Does this package implement a PSR?

No. The codebase predates and does not target
[PSR-14 (Event Dispatcher)](https://www.php-fig.org/psr/psr-14/). If you
need PSR-14 specifically, build a thin adapter over `EventEmitter` (a
listener provider + dispatcher pair is ~30 lines).

## Is it thread-safe?

PHP's standard model has no shared-memory threads in user code, so
"thread-safe" is not meaningful here. The library is not safe to use
from multiple parallel coroutines that share an `Event`/`EventEmitter`
instance unless your runtime serialises access.

## What PHP versions are supported?

The 2.x line targets **PHP 5.6+**, but everything works on modern
PHP (tested through 8.x in CI). The 1.x line was tied to PHP 7.x; the
README in the legacy `initphp/event-emitter` repo claimed 5.4+.

## Is this still maintained?

Yes — `initphp/events` is the active package. The split
[`initphp/event-emitter`](https://github.com/InitPHP/EventEmitter)
repository is **deprecated**; its contents now ship inside this
package. See [Migration Guide](Migration-Guide).

## Where do I report a bug?

[github.com/InitPHP/Events/issues](https://github.com/InitPHP/Events/issues).
Include a minimal reproduction, your PHP version, and the package
version (`composer show initphp/events`).

## Where do I ask a usage question?

Use [github.com/orgs/InitPHP/discussions](https://github.com/orgs/InitPHP/discussions).
Bug reports go in Issues; design questions, "how do I do X", and
broader conversation go in Discussions.

## Is there a way to list all registered events?

Yes, on `EventEmitter`:

```php
$bus->listeners();             // every listener across every event
$bus->listeners('user.login'); // just that event
```

The [`Events` facade](Events-Facade) does not expose this — but you can
reach into it during debugging via `Reflection`, or use `EventEmitter`
when introspection matters.

## See also

- [Home](Home)
- [`Events` facade](Events-Facade)
- [`EventEmitter`](EventEmitter)
- [Recipes](Recipes)
- [Troubleshooting](Troubleshooting)
