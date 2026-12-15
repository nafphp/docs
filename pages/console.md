---
title: Console commands
example_commands: true    # this chapter invents command names on purpose
requires:
  - naf/cli
---

# Console commands

A console command can use the same services, configuration and logger as your
web application. For an import, for example, the command can read the filename
and report progress while an existing service handles the records.

The example below adds a command called `hello:say` with `naf/cli`. Run the
commands from the project root unless a step specifies another directory.

## List and run commands { #running-one }

```bash
vendor/bin/naf command:list
```

The list depends on which plugins and commands you've registered. After you
[add the example command](#writing-one), you'll also see `hello:say` in the list.

```text
--8<-- "output/command-list.txt"
```

Running `vendor/bin/naf` without arguments prints the same list. The executable
locates the autoloader through Composer, so you can also invoke it from another
directory using the appropriate path.

With `naf/cli` 0.2.3+, an application can install a root-level shortcut. From the directory
containing its `composer.json`, run:

```bash
vendor/bin/naf-install
bin/naf command:list
```

The installer creates `bin/naf` and adds a `post-autoload-dump` hook to restore it after
later Composer installs. Commit the shortcut and manifest change with your application.
It leaves a conflicting existing file or symlink untouched. If the application provides
an executable `bin/naf-runtime`, the shortcut delegates runtime selection to that file;
otherwise it runs the Composer binary with local PHP. A missing or non-executable adapter
is an error. The usual `vendor/bin/naf` remains available.

To inspect plugin startup, run `vendor/bin/naf plugins:debug` (or `bin/naf plugins:debug`
when the shortcut is installed). It shows the order, declared prerequisites and optional
targets that are not installed. This command requires framework 0.2.7+.

## Define a command { #writing-one }

A command is a class extending `AbstractCommand`, with a name, a `configure()` that
declares its arguments, and a `run()` that does the work. In a starter application,
create this file:

```php title="app/Commands/HelloCommand.php"
<?php

declare(strict_types=1);

namespace App\Commands;

use Naf\CLI\Core\AbstractCommand;
use Naf\CLI\Core\Input;
use Naf\CLI\Core\Output;

final class HelloCommand extends AbstractCommand
{
    public const string NAME = 'hello:say';

    protected function configure(): void
    {
        $this->setTitle('Say hello')
            ->setDescription('Greets a person by name')
            ->addArgument('name')
            ->addOption('help', 'h');
    }

    public function run(Input $input, Output $output): int
    {
        if ($input->getOption('help') || $input->getOption('h')) {
            $this->showHelp($output);
            return static::SUCCESS;
        }

        $name = $input->getArgument('name');
        if (!is_string($name) || trim($name) === '') {
            $output->writeLine('A name is required.', 'error');
            return static::ERROR;
        }

        $output->writeLine('Hello, ' . trim($name) . '!', 'ok');

        return static::SUCCESS;
    }
}
```

## Register a command { #registering-it }

```php-inline
use App\Commands\HelloCommand;
use function Naf\app;
use function Naf\CLI\command;

app(); // Boots NAF and its plugins; naf/cli defines command() during this boot.
command()->add(HelloCommand::class);
```

Add this registration to root `bootstrap.php`, after requiring Composer's autoloader and
before `app()->run()`. The `app()` call matters: `naf/cli` loads its helper functions while
NAF boots its plugins, so calling `command()` before the first `app()` fails with
`Call to undefined function Naf\CLI\command()`. Commands are not discovered by scanning
`app/Commands/`; application and plugin bootstraps register them explicitly.

```bash
vendor/bin/naf hello:say World
```

Expected output, with exit status 0:

```text
--8<-- "output/hello-say.txt"
```

The command explicitly rejects a missing or empty name; validate inputs in `run()` rather
than relying on argument metadata alone.

`vendor/bin/naf hello:say --help` prints the title, description, arguments and options
declared in `configure()`, because the example calls `showHelp()` for `--help`. CLI 0.2.4+
prints plain text with a `vendor/bin/naf` usage line:

```text
--8<-- "output/hello-help.txt"
```

??? note "CLI 0.2.3 and older"
    Help prints literal `<info>` and `<comment>` markers and an outdated `php cli.php`
    hint. The argument and option definitions still apply; update CLI for corrected output.

## Arguments and options

```php-inline
protected function configure(): void
{
    $this->addArgument('name')                      // required
        ->addArgument('greeting', optional: true)   // optional
        ->addOption('shout', 's')                   // a flag
        ->addOption('repeat', 'r', expectsValue: true);
}
```

```php-inline
$input->getArgument('name');      // ?string
$input->getOption('shout');       // true when present, null when not
$input->getOption('repeat');      // the value, or an array when given more than once
```

Repeated options can return an array. Validate option types and reject repeats when a
command accepts only one value.

Since CLI 0.2.5, call `$this->strictOptions();` in `configure()` to reject undeclared
options before the command runs. Existing commands continue to ignore unknown options by
default. Check option values and repetitions in the command as before.

## Interactive input { #asking-a-question }

```php-inline
$name = $input->ask('What is your name? ');
```

This blocks for interactive input. Commands used by cron or CI should receive required
values as arguments or options and must not depend on an interactive terminal.

The original `ask()` can add answers to readline history. Use `secret()` for credentials.
CLI 0.2.5 adds the following methods, which leave answers out of history.

```php-inline
if ($input->isInteractive()) {
    $email = $input->prompt(
        'Email address',
        validate: static fn(string $s): bool => filter_var($s, FILTER_VALIDATE_EMAIL) !== false,
        hint: 'Enter a valid email address.',
    );
    $role = $input->choice('Role', ['member' => 'Member', 'admin' => 'Administrator'], 'member');
    if ($input->confirm('Create account?', false)) {
        $password = $input->secret('Password');
    }
}
```

Prompts go to standard error on a terminal. `prompt()` trims answers, uses the optional
default for a blank line and repeats on failed validation. `choice()` returns the selected
key as a string. `confirm()` accepts yes, y, no or n regardless of case. A blank answer
uses its boolean default (false unless specified).

`secret()` preserves surrounding spaces. Hidden terminal input needs `proc_open`, a POSIX
shell and `stty`. If hiding input fails the command gets an exception. With piped input,
each method reads a line without prompting. Invalid piped answers and end of input raise
`Naf\CLI\Exception\ConsoleException`. Decide explicitly whether an empty secret is valid.

## Writing output

```php-inline
$output->writeLine('Done.', 'ok');        // green
$output->writeLine('Careful.', 'warning'); // yellow
$output->writeLine('Failed.', 'error');    // red
$output->writeLine('Report', 'title');     // light green on a black background
$output->writeLine('Section', 'headline'); // light blue on a black background
$output->writeLine('Plain text');          // no colour
$output->writeEmptyLine();
$output->drawStroke(40);                   // a line of dashes
```

## Exit status { #the-exit-status }

`run()` returns an integer, and that integer becomes the process's exit status.
`static::SUCCESS` is 0, `static::ERROR` is 1.

Return a nonzero status on failure so cron, CI and shell conditionals can detect it.
Test commands through `vendor/bin/naf` as well as their underlying services.

## If the result is different

| What you see | What to check |
|---|---|
| `Command "name" not found` | The registration runs in `bootstrap.php` and the name matches `NAME`; `command:list` shows what is registered |
| `Call to undefined function Naf\CLI\command()` | Call `app()` before `command()` in `bootstrap.php`; see [Register a command](#registering-it) |
| The command is missing after adding a package | The package is installed with `composer require` and registers its commands in its bootstrap |
| A cron job reports success although the command failed | `run()` returns `static::ERROR` (or another nonzero value) on failure |
