---
title: What survives a redirect
---

# What survives a redirect

The [contact form](../recipes/contact-form.md) keeps your text when validation
fails. After a successful submission, it clears the fields and displays a thank-you
message once. Both outcomes show the same template at `/contact`. The difference
is which request renders it.

You can follow along in a local copy of that recipe with the file outbox configured.
Open `/contact` and the **Network** panel in your browser. Enable **Preserve log**
if the panel clears on navigation. The form submits through a regular page load.

## Follow an invalid submission

Enter `Ada`, `ada@example.com` and the message `Hello`. Send the form.
The email address passes the browser's own check, so the request reaches the
controller. The message falls short of the ten characters required by the recipe.

| Request | Response | What to look for |
|---|---|---|
| `GET /contact` | 200 | The empty form, including its hidden CSRF field |
| `POST /contact` | 422 | The same fields, your text and the validation message |

The POST action in `app/Controllers/ContactController.php` returns the form directly.

```php-inline
return render('contact', ['check' => $check, 'fields' => $input])->withStatus(422);
```

The controller has already checked the field types. It passes the submitted body
and the validator to the template, where `s()` escapes the field values for HTML.
The status tells an HTTP client why the submission failed. The values stay visible
because the controller supplied them to the template.

This is also why a redirect here would require additional work. The next GET has
its own input. The [`memory()` helper](../forms.md#putting-back-what-was-typed)
reads the current request, so it cannot retrieve fields from an earlier POST.
Returning the form now lets the visitor correct one field without retyping the rest.

## Follow a successful submission

Change the message to `Hello from Berlin!`. Send it, then refresh once after the
thank-you appears. Look at the requests in order.

| Request | Response | What changed |
|---|---|---|
| `POST /contact` | 302 with `Location: /contact` | The transport wrote one file and the controller stored a notice |
| `GET /contact` | 200 | The template read the notice and displayed an empty form |
| `GET /contact` on refresh | 200 | The form is still empty and the notice has gone |

After the local transport succeeds, the action ends with these lines.

```php-inline
session()->flash('notice', 'Thank you — we will get back to you.');

return redirect(route('contact'));
```

The route name generates the destination path. The browser follows the redirect
with a GET, so refreshing the result repeats that GET. The session cookie lets
the new request find the notice saved during the POST.

The template calls `session()->getFlash('notice')`. Reading the notice also removes
it. If an earlier part of the application reads the same key, the template will
find it empty. Conversely, an intervening request that never reads the key leaves
the notice available. This is why the point where you **read** a flash message
matters as much as the point where you set it.

## Pick the right place for each value

| Value | How long you need it | Where it lives in the recipe |
|---|---|---|
| Submitted text and field errors | Until the current response is rendered | Controller variables passed to the template |
| A confirmation after navigation | Until the destination reads it | A session flash message |
| The captured message | After the visitor leaves | A JSON file in `storage/mail/` |

You can verify the distinction by counting the new files in `storage/mail/`.
The failed submission adds none. The valid submission adds one. Refreshing the
result leaves the count unchanged. A second POST is still a separate submission.
If the operation must happen only once, the application needs a way to recognise
a repeated submission even when two requests arrive before either has finished.

## If the sequence looks different

- **No POST appears.** Check the browser's validation message. An incomplete
  email address can stop submission before the PHP code runs.
- **The POST returns 400.** The form plugin checks the token before the action.
  Reload the form with cookies enabled and submit from the same host. The example
  also rejects unexpected field types with 400.
- **The notice disappears too early.** Look for another call to `getFlash('notice')`.
  Read it once and pass the result to any other part of the page that needs it.

For the complete files, return to [A contact form](../recipes/contact-form.md).
For the underlying APIs, see [Forms and validation](../forms.md#csrf-protection),
[Sessions](../sessions.md#messages-that-should-appear-once) and
[Redirect and refresh](../request-response.md#redirect-and-refresh).
