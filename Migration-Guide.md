# Migration Guide

This guide covers two migrations:

1. **From `initphp/event-emitter` (any 1.x) → `initphp/events:^2.0`** —
   the standalone package has been merged into this one and is now
   deprecated.
2. **From `initphp/events:^1.0` → `initphp/events:^2.0`** — the same
   high-level `Events` facade, now bundling the low-level `EventEmitter`
   primitive.

In both cases the upgrade path is intentionally gentle: your existing
code keeps compiling.

## From `initphp/event-emitter`

### Step 1 — swap the dependency

```diff
  {
      "require": {
-         "initphp/event-emitter": "^1.0"
+         "initphp/events": "^2.0"
      }
  }
```

`initphp/events:^2.0` declares a Composer
[`replace`](https://getcomposer.org/doc/04-schema.md#replace) for
`initphp/event-emitter: *`, so Composer will refuse to install both
side-by-side. No need to manually remove the old package — `composer
update` will handle it.

```bash
composer update initphp/event-emitter initphp/events
```

### Step 2 — your code keeps working (alias shim)

`src/aliases.php` is autoloaded by Composer's `files` directive. It
creates two class aliases:

```php
// effectively:
class_alias(InitPHP\Events\EventEmitter::class, 'InitPHP\\EventEmitter\\EventEmitter');
class_alias(InitPHP\Events\EventEmitterInterface::class, 'InitPHP\\EventEmitter\\EventEmitterInterface');
```

That means existing code like this **does not need to change**:

```php
use InitPHP\EventEmitter\EventEmitter;          // old namespace
use InitPHP\EventEmitter\EventEmitterInterface; // old namespace

$bus = new EventEmitter();
$bus->on('e', $listener);
$bus->emit('e');
```

It resolves to the new classes via the alias. You can ship the upgrade
without touching application code.

### Step 3 — migrate the `use` statements at your leisure

When you next touch each file, switch to the canonical namespace:

```diff
- use InitPHP\EventEmitter\EventEmitter;
+ use InitPHP\Events\EventEmitter;

- use InitPHP\EventEmitter\EventEmitterInterface;
+ use InitPHP\Events\EventEmitterInterface;
```

The alias is intended as a transition aid; treat it as deprecated and
plan to clean up `use` statements before a future major release of this
package removes the shim.

### ⚠ Behaviour change to verify — `emit()` bug fix

The 1.x line of the standalone `initphp/event-emitter` package shipped
with a bug in `EventEmitter::emit()`: it passed the whole listeners
array (rather than each individual listener) to
`call_user_func_array`, so listeners never actually ran. **That bug is
fixed in `initphp/events:^2.0`.**

Practical consequences:

- If you had `emit()` calls that *looked* like they worked but never
  actually invoked your listeners, **they will start firing now**.
- Any code that silently relied on listeners not running is now broken.
- Audit every `EventEmitter::emit()` call site before deploying. If you
  see something like "no idea why this listener was registered — must
  have been dead code", run it — there's a chance it was never
  reachable under 1.x.

This is the one place where the migration is *not* purely additive.

### Step 4 — drop the shim eventually

Once your codebase imports only `InitPHP\Events\*`, the aliases in
`src/aliases.php` are unused — but harmless. They will be removed in a
future major release of this package; clean up your `use` statements
before then to avoid a hard break.

## From `initphp/events:^1.0` → `2.0`

The high-level [`Events`](Events-Facade) facade and the underlying
[`Event`](API-Reference#class-initphpeventsevent) class are
**unchanged** between 1.x and 2.x. Everything you wrote against the
1.x line continues to work.

What's new in 2.0:

- **Bundled low-level `EventEmitter`** — see [`EventEmitter`](EventEmitter).
  Previously only available as the standalone `initphp/event-emitter`
  package.
- **`EventEmitterInterface`** is now defined inside this package.
- **`composer replace`** of `initphp/event-emitter`, so Composer
  refuses to install both packages side-by-side.
- **Backwards-compatibility aliases** for the old
  `InitPHP\EventEmitter\*` namespace.

There are no breaking changes for callers of `Events::on()` /
`Events::trigger()`. Upgrade with:

```bash
composer require initphp/events:^2.0
```

## Compatibility matrix

| Source state | Target | Code changes required |
| --- | --- | --- |
| Only `initphp/events:^1.0` | `initphp/events:^2.0` | None. |
| Only `initphp/event-emitter:^1.0` | `initphp/events:^2.0` | None (alias). Verify the `emit()` fix. |
| Both packages installed | `initphp/events:^2.0` only | `composer remove initphp/event-emitter` (or rely on `replace` — Composer will reject the combo). |
| Mix of `InitPHP\EventEmitter\*` and `InitPHP\Events\*` `use` statements | Same | Swap `use` statements when you touch each file; both work today. |

## Why the consolidation

The standalone `initphp/event-emitter` was a single-class library that
solved a problem already addressed by `initphp/events`. Maintaining two
packages with nearly identical surface meant two release lines, two
issue trackers, and double the change-log overhead — for a feature set
that fits comfortably in one package. Merging both into
`initphp/events:^2.0` keeps a single canonical source of truth and lets
the two APIs (the [facade](Events-Facade) and the
[emitter](EventEmitter)) share infrastructure cleanly.

## See also

- [Home](Home) — overview of the consolidated package.
- [`EventEmitter`](EventEmitter) — the API formerly known as
  `initphp/event-emitter`.
- [Troubleshooting](Troubleshooting) — what to do if listeners that
  worked under 1.x stop firing (or start firing).
