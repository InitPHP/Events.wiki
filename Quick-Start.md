# Quick Start

This page takes you from a fresh `composer require` to firing your first
event in under five minutes. If you have not installed yet, start at
[Installation](Installation).

## Choose your API

The package ships two APIs that share the same underlying engine. Pick
whichever fits how you want to structure your code.

| You want… | Use… |
| --- | --- |
| One global registry, used statically from anywhere | [`Events` facade](Events-Facade) |
| A plain object you can construct, inject, and pass around | [`EventEmitter`](EventEmitter) |
| One-shot listeners (`once`) or fine-grained removal | [`EventEmitter`](EventEmitter) |
| Stop a chain mid-way by returning `false` | [`Events` facade](Events-Facade) |

You can use both side-by-side in the same project; they do **not** share a
listener registry, which is by design.

## Three-line example — `Events` facade

```php
<?php
require __DIR__ . '/vendor/autoload.php';

use InitPHP\Events\Events;

Events::on('app.boot', function () {
    echo "App is up\n";
});

Events::trigger('app.boot');
```

```text
$ php boot.php
App is up
```

That is the entire programming model: register listeners with
`Events::on($name, $callback)`, fire them with `Events::trigger($name, ...$args)`.

## Three-line example — `EventEmitter`

```php
<?php
require __DIR__ . '/vendor/autoload.php';

use InitPHP\Events\EventEmitter;

$emitter = new EventEmitter();

$emitter->on('hello', function ($name) {
    echo "Hello {$name}!\n";
});

$emitter->emit('hello', ['World']);
```

```text
$ php hello.php
Hello World!
```

Note the argument-passing convention:

- `Events::trigger($name, ...$args)` accepts **variadic** arguments.
- `EventEmitter::emit($name, array $args)` accepts arguments as an **array**.

This difference is intentional — see [Events Facade](Events-Facade) and
[EventEmitter](EventEmitter) for the rationale.

## Passing arguments

Any number of arguments can flow from the trigger site to every listener:

```php
use InitPHP\Events\Events;

Events::on('user.registered', function (array $user, string $source) {
    echo "User {$user['email']} signed up via {$source}\n";
});

Events::trigger('user.registered', ['email' => 'jane@example.com'], 'web');
```

```text
User jane@example.com signed up via web
```

The same flow via `EventEmitter`:

```php
$emitter->on('user.registered', function (array $user, string $source) { /* … */ });
$emitter->emit('user.registered', [['email' => 'jane@example.com'], 'web']);
```

## Multiple listeners on one event

You can attach as many listeners to a name as you like. They are invoked in
**registration order**:

```php
use InitPHP\Events\Events;

Events::on('order.placed', function ($order) { echo "log: {$order['id']}\n"; });
Events::on('order.placed', function ($order) { echo "mail: {$order['email']}\n"; });
Events::on('order.placed', function ($order) { echo "queue: {$order['id']}\n"; });

Events::trigger('order.placed', ['id' => 42, 'email' => 'jane@x']);
```

```text
log: 42
mail: jane@x
queue: 42
```

Want to influence ordering? See [Listeners & Priorities](Listeners-and-Priorities).

## Stopping the chain

Return `false` from any listener and the remaining listeners for that event
are skipped. `trigger()` returns `false` in that case, otherwise `true`.

```php
Events::on('save', function () { return false; }); // veto
Events::on('save', function () { echo "never runs\n"; });

if (Events::trigger('save') === false) {
    echo "A listener vetoed the operation.\n";
}
```

Details and patterns: [Stopping Propagation](Stopping-Propagation).

## One-shot listeners (`EventEmitter` only)

```php
use InitPHP\Events\EventEmitter;

$emitter = new EventEmitter();

$emitter->once('payment.captured', function ($amount) {
    echo "first capture: {$amount}\n";
});

$emitter->emit('payment.captured', [100]); // → "first capture: 100"
$emitter->emit('payment.captured', [200]); // → (nothing — once fires once)
```

## What's next?

- The full surface of the [`Events` facade](Events-Facade) — including
  simulate and debug modes.
- The full surface of the [`EventEmitter`](EventEmitter) — including
  `once`, `removeListener`, and `removeAllListeners`.
- A grab-bag of real-world patterns: [Recipes](Recipes).
- The complete [API Reference](API-Reference).
