# Troubleshooting

Most issues reduce to one of a few recurring shapes. Match your symptom
to the section below.

## "My listener never fires"

### 1. Are you registering on the same registry?

The [`Events` facade](Events-Facade) and `new EventEmitter()` are
**separate** registries. A listener added with `Events::on()` will not
fire when you call `(new EventEmitter())->emit()`, and vice versa.

```php
// ❌ different registries
Events::on('e', $listener);
(new EventEmitter())->emit('e'); // listener does not run

// ✅ same registry
$bus = new EventEmitter();
$bus->on('e', $listener);
$bus->emit('e');
```

### 2. Are the event names matched?

Names are **case-insensitive** but **whitespace-sensitive**. The
following pairs all match:

```php
Events::on('User.Registered', …);
Events::trigger('user.registered');     // ✅ matches
Events::trigger('USER.REGISTERED');     // ✅ matches
```

But these do not:

```php
Events::on('user.registered', …);
Events::trigger('user.registered ');    // ❌ trailing space
Events::trigger('user_registered');     // ❌ different separator
```

### 3. Are you registering *after* you trigger?

```php
Events::trigger('boot');                // fires zero listeners
Events::on('boot', $bootHandler);       // too late
```

In long-lived processes (workers, daemons) this is obvious, but it
trips up scripts that build the listener list lazily. Register first,
trigger second.

### 4. Is simulate mode on?

`Events::setSimulate(true)` makes `trigger()` walk the list **without**
calling any listener. If a previous test or CLI flag left it on,
nothing visible happens.

```php
var_dump(Events::getSimulate()); // expect false
```

See [Simulate & Debug Mode](Simulate-and-Debug).

### 5. Did an earlier listener veto the chain?

`Events::trigger()` stops the moment any listener returns strict
`false`. Check the return value:

```php
$ok = Events::trigger('save');
if ($ok === false) {
    echo "A listener vetoed the chain.\n";
}
```

Toggle debug mode briefly to inspect which listeners actually executed:

```php
Events::setDebugMode(true);
Events::trigger('save');
print_r(Events::getDebug());
```

See [Stopping Propagation](Stopping-Propagation).

## "I get `\InvalidArgumentException`"

The package throws this whenever an argument fails a basic type or
shape check:

| Message contains | Cause |
| --- | --- |
| `$event must be a string` | You passed `null`, an int, or an object to `on()`/`once()`/`emit()`/`trigger()`. |
| `$listener must be a callable` | The second argument to `on()`/`once()`/`removeListener()` was not a callable. Most often a typo in a function name or an `[$obj, 'method']` pair where the method does not exist. |
| `$priority must be an integer` | The third argument was a string like `'100'` or a float. |
| `$arguments must be an array` | The second argument to `EventEmitter::emit()` was not an array. (`Events::trigger` uses varargs, so this only affects the low-level API.) |
| `$simulate must be a boolean` | Passed a non-bool to `Events::setSimulate()`. |
| `$debugMode must be a boolean` | Passed a non-bool to `Events::setDebugMode()`. |

Fix the call site; there is no global toggle to weaken these checks.

## "`emit()` runs nothing on a freshly-installed 2.0"

If you upgraded from `initphp/event-emitter:^1.0` and now your
`emit()` calls fire listeners that previously seemed silent, that is
**expected**: the 1.x line of the standalone package shipped with a bug
where the entire listeners array (rather than each listener) was passed
to `call_user_func_array`, so listeners never ran. The bug is fixed in
`initphp/events:^2.0`.

If your old code relied on listeners *not* firing, audit those code
paths before deploying. See [Migration Guide](Migration-Guide).

## "Listeners run in the wrong order despite my `$priority`"

That is the current implementation behaviour: priorities are accepted
but listeners fire in **registration order**. The detailed discussion
is in [Listeners & Priorities](Listeners-and-Priorities#ordering-registration-order-is-the-only-guaranteed-order).

The pragmatic fix is to **register listeners in the order you want them
to run**. The `Events::PRIORITY_*` constants still document intent, and
keeping their semantics correct in your code costs nothing if a future
release starts honouring them.

## "I can't remove an anonymous listener"

`EventEmitter::removeListener()` uses `===` to identify the listener
you registered. Two separate closures, even with identical bodies, are
not equal:

```php
$bus->on('e', function () { /* … */ });
// later
$bus->removeListener('e', function () { /* … */ }); // ❌ no-op
```

Keep a reference:

```php
$listener = function () { /* … */ };
$bus->on('e', $listener);
// later
$bus->removeListener('e', $listener); // ✅ works
```

Or use a named callable form (string function name, `[$obj, 'method']`,
or an invokable object) — those are easier to pass back later.

## "`Events::getDebug()` returns a huge array in a long-running worker"

Debug mode accumulates one row per listener invocation, forever. There
is no public clear method. Either:

1. Disable debug mode (`Events::setDebugMode(false)`) when you no
   longer need it. Subsequent triggers stop adding rows; existing rows
   stay until the process exits.
2. Use the [`EventEmitter`](EventEmitter) and roll a tiny profiler of
   your own — `microtime(true)` plus an array — with whatever
   retention policy you need.

See [Simulate & Debug Mode › Debug mode](Simulate-and-Debug#debug-mode).

## "PSR-4 / `class not found` errors"

Make sure you ran `composer dump-autoload` after installing, and that
your script is loading `vendor/autoload.php`. The package exports two
roots:

- `InitPHP\Events\*` (canonical PSR-4 → `src/`)
- `InitPHP\EventEmitter\*` (alias, loaded via `src/aliases.php`)

The alias is wired up by Composer's `files` autoload, so it is
available the instant `vendor/autoload.php` is included. If you are
seeing `InitPHP\EventEmitter\EventEmitter not found`, your autoloader is
probably not loading `aliases.php` — re-run `composer dump-autoload`.

## "I want to reset everything between tests"

There is no `Events::reset()`. Options:

1. Instantiate a fresh `EventEmitter` per test instead of using the
   facade.
2. Reset the global modes you toggle in `tearDown`:

   ```php
   protected function tearDown(): void
   {
       Events::setSimulate(false);
       Events::setDebugMode(false);
       // Listeners cannot be cleared from the facade.
   }
   ```

3. If you must clear facade listeners in a single process, the simplest
   workaround is to *avoid registering them* during tests — guard your
   registration site with an environment check.

## Still stuck?

Open an issue with a minimal reproduction:

- [github.com/InitPHP/Events/issues](https://github.com/InitPHP/Events/issues)
- Include PHP version, `initphp/events` version, and a short snippet
  that demonstrates the unexpected behaviour.
