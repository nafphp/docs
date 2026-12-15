---
title: A contact form
install_instructions: inline
requires:
  - naf/form
  - naf/view
  - naf/session
  - naf/mail
---

# A contact form

A visitor who mistypes one field should be able to correct it without losing the
rest of the message. Once the message is accepted, refreshing the page should leave
the outbox unchanged. We'll use those two outcomes to decide when to render the
form and when to redirect.

| Result | Packages | Starting point |
|---|---|---|
| A validated message, local mail outbox and success redirect | Starter + `naf/mail` | [Your first application](../first-app.md) |

Keep the home page and greeting from the first application. If its development
server is still running, stop it with Ctrl+C. From the project root, add Mail.
The current starter already includes View, Form and Session.

```bash
composer require naf/mail
```

This recipe uses Framework 0.2.15+ for body-only input and Form 0.2.4+.
[Starter 0.2.6 and later](../install.md#starter-versions-and-updates) include both.

??? note "Continuing from an older starter"
    If your installed versions are older, update them before working through the example.

    ```bash
    composer require 'naf/framework:^0.2.15' 'naf/form:^0.2.4' --with-all-dependencies
    ```

Each titled block is a complete file. If you have other features in this project,
merge the new routes and settings into your existing files. This exercise stores
mail locally in `storage/mail/` so you can inspect it without sending anything.
For an in-memory alternative, see the [dummy transport](../mail.md#testing-without-a-mail-server).

## A local mail outbox

Start by choosing where messages go. This application-owned transport writes each message to
a local file instead of using PHP's default mail delivery.

```bash
mkdir -p app/Mail storage/mail
```

```php title="app/Mail/FileTransport.php"
<?php

namespace App\Mail;

use Naf\Mail\Core\TransportInterface;
use Naf\Mail\Models\Mail;

final class FileTransport implements TransportInterface
{
    public function sendMail(Mail $mail): bool
    {
        $data = json_encode([
            'from' => $mail->getFrom(), 'to' => $mail->getRecipients(),
            'replyTo' => $mail->getReplyTo(), 'subject' => $mail->getSubject(),
            'content' => $mail->getContent(), 'isHtml' => $mail->isHtml(),
        ], JSON_PRETTY_PRINT | JSON_THROW_ON_ERROR);
        $file = BASE_PATH . '/storage/mail/' . bin2hex(random_bytes(12)) . '.json';
        return file_put_contents($file, $data, LOCK_EX) !== false;
    }
}
```

Select it in the `mail:transport` setting. This is the complete configuration for the
exercise. If you still have the starter's quote setting, you can keep it alongside `mail`.

```php title="app/config.php"
<?php

declare(strict_types=1);

use App\Mail\FileTransport;

return [
    'mail' => ['transport' => FileTransport::class],
];
```

The shared `mailer()` now builds `FileTransport` through the container. Keep the
tutorial's `bootstrap.php` unchanged.

## The routes

The outbox is configured. Next, register a GET action to display the form and a POST action
to handle its submission. Keep the home and greeting routes from the first application;
the highlighted lines are new.

```php title="app/routes.php" hl_lines="3 8 9"
<?php
use App\Controllers\HomeController;
use App\Controllers\ContactController;
use function Naf\route;

route()->add('GET', '/', [HomeController::class, 'index'], 'home');
route()->add('GET', '/hello/{name}', [HomeController::class, 'hello'], 'hello');
route()->add('GET',  '/contact', [ContactController::class, 'show'],   'contact');
route()->add('POST', '/contact', [ContactController::class, 'submit'], 'contact.submit');
```

## The controller

Add the two actions referenced by the routes. Validation happens before a message is written;
on failure, the controller returns the same form with the submitted values and errors.

```php title="app/Controllers/ContactController.php"
<?php

namespace App\Controllers;

use Psr\Http\Message\ResponseInterface;
use function Naf\Form\validator;
use function Naf\Mail\mail;
use function Naf\Mail\mailer;
use function Naf\Session\session;
use function Naf\View\render;
use function Naf\{abort, param};
use function Naf\redirect;
use function Naf\route;

final class ContactController
{
    public function show(): ResponseInterface
    {
        return render('contact', ['check' => validator(), 'fields' => []]);
    }

    public function submit(): ResponseInterface
    {
        $input = param()->body();
        foreach (['name', 'email', 'message'] as $field) {
            if (array_key_exists($field, $input) && !is_string($input[$field])) {
                abort(400, 'Form fields must be strings.');
            }
        }

        $check = validator()->validate($input, [
            'name'    => 'required|max:80',
            'email'   => 'required|email',
            'message' => 'required|min:10|max:2000',
        ]);

        if (!$check->isValid()) {
            return render('contact', ['check' => $check, 'fields' => $input])->withStatus(422);
        }

        $mail = mail()
            ->setFrom('website@example.com')
            ->addTo('office@example.com')
            ->setReplyTo($input['email'])
            ->setSubject('New contact message')
            ->setContent('From: ' . $input['name'] . "\n\n" . $input['message'], false);

        if (!mailer()->send($mail)) {
            throw new \RuntimeException('Could not write the local mail preview.');
        }

        session()->flash('notice', 'Thank you — we will get back to you.');

        return redirect(route('contact'));
    }
}
```

The controller makes three choices that also matter when you configure real delivery.

**Use an address you control in `setFrom()`.** Configure it to match your delivery system's
sender requirements. Put the visitor's address in `setReplyTo()` so replies reach that visitor
without claiming that your application sends on their behalf.

**The body is plain text.** Passing `false` to `setContent()` avoids interpreting submitted
text as HTML. The subject is fixed; visitor text belongs in the body.

**The success path redirects.** The thank-you lives in a flash message, which is removed
when the destination reads it with `getFlash()`. Refreshing then repeats a GET without the
message, not the POST that sent the mail.

## The template

The controller passes a validator to the template on both GET and POST. Use it to display
field errors, and escape submitted values when placing them back into the form.

```html+php title="app/views/contact.phtml"
<?php
use function Naf\Form\csrf;
use function Naf\Form\error;
use function Naf\Form\error_class;
use function Naf\View\s;
use function Naf\Session\session;
use function Naf\route;
?>

<?php if ($notice = session()->getFlash('notice')): ?>
    <p class="notice"><?= s($notice) ?></p>
<?php endif; ?>

<form action="<?= route('contact') ?>" method="post">

    <label for="name">Your name</label>
    <input id="name" type="text" name="name"
           class="<?= error_class('name', $check) ?>"
           value="<?= s($fields['name'] ?? '') ?>">
    <?= error('name', $check) ?>

    <label for="email">Your email address</label>
    <input id="email" type="email" name="email"
           class="<?= error_class('email', $check) ?>"
           value="<?= s($fields['email'] ?? '') ?>">
    <?= error('email', $check) ?>

    <label for="message">Message</label>
    <textarea id="message" name="message" rows="8"
              class="<?= error_class('message', $check) ?>"><?= s($fields['message'] ?? '') ?></textarea>
    <?= error('message', $check) ?>

    <input type="hidden" name="_csrf" value="<?= s(csrf()->token()) ?>">

    <button type="submit">Send</button>
</form>
```

The controller passes the submitted fields back so the visitor can correct a field without retyping
the whole message. `error()` displays a field's validation message, and `error_class()` returns
a class name for styling. Both use the validator passed by the controller; on the initial
GET, that validator has no errors to display.

## Try it

```bash
composer dump-autoload
php -S 127.0.0.1:8000 -t public
```

Open **http://127.0.0.1:8000/contact**. Enter `Ada`, `ada@example.com` and the
message `Hello`. Send the form. You should see “At least 10 characters.” The
response has status 422, your values are still there and the outbox has no new file.
A valid email address lets the browser submit the form so you can see NAF's validation.

Change the message to `Hello from Berlin!` and send it again. The browser follows a
redirect back to the form. Look for the thank-you and one new JSON file in
`storage/mail/`. Refresh the page. The notice disappears and the file remains.

=== "Invalid input (422)"

    ![The form keeps the name, email and short message and shows “At least 10 characters.” beside the message](../assets/screenshots/contact-form-errors.webp){ .screenshot loading=lazy }

=== "After a valid message"

    ![The contact form after the redirect, with the notice "Thank you — we will get back to you." above empty fields](../assets/screenshots/contact-form-sent.webp){ .screenshot loading=lazy }

The form uses the browser's default styles. To follow the POST and the subsequent
GET through the controller, template and session, see
[What survives a redirect](../deep-dive/redirects.md). A POST without a valid
`_csrf` token returns 400 before the controller runs.

## If the result is different

| What you see | What to check |
|---|---|
| The form returns 422 | Correct the fields with errors; the submitted text stays available for that response |
| Submitting an old form returns 400 | Reload `/contact` for a fresh CSRF token, retain the session cookie and submit the form again |
| A valid submission returns 500 | Inspect the PHP terminal and `logs/app.log` if it exists; check that `storage/mail/` exists and is writable by PHP |
| A thank-you appears, but no email arrives | This exercise captures mail locally; inspect the JSON file in `storage/mail/` |

If you copied only part of the recipe, check that the routes, controller, template and the
`mail:transport` setting all come from this example. [Troubleshooting](../troubleshooting.md#forms-and-sessions)
has further checks for tokens, cookies and form values.

## Continue building

The local outbox is application code for development, not a built-in NAF transport. To deliver
real mail, select a configured transport in `mail:transport` as described in
[Sending mail](../mail.md#switching-to-real-delivery) and use sender/recipient addresses you control. Check the boolean result before reporting
success. Use a [queue](../queues.md) when delivery should happen outside the request.

See [Testing applications](../testing.md) to automate verification and [Deployment](../deployment.md) for production setup.
