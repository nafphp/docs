---
title: Requests and responses
---

# Requests and responses

In a controller, you usually need a few pieces of the request and a way to send a
result back. For example, an order screen might read a page number from the URL,
accept changes from a form and redirect after saving.

Use [`param()`](#combined-request-parameters) when you know which fields you need.
Reach for `request()` when the method, headers or raw body affect how you interpret
them. The request and the [response](#responses) you return are PSR-7 objects, so
you can pass them to other libraries that use the same interfaces. Import the
helpers in each file where you use them.

## Read the request

Here are the parts of a request you can inspect inside an action.

```php-inline
use function Naf\request;

$method = request()->getMethod();
$path = request()->getUri()->getPath();
$query = request()->getQueryParams();
$authorization = request()->getHeaderLine('Authorization');
$form = request()->getParsedBody() ?? [];
$rawBody = (string) request()->getBody();
```

`getParsedBody()` exposes parsed form data. It does **not** automatically decode JSON.
For a JSON-only endpoint, decode the body explicitly and reject invalid input:

```php-inline
use function Naf\{json, request};

try {
    $data = json_decode((string) request()->getBody(), true, 512, JSON_THROW_ON_ERROR);
} catch (\JsonException) {
    return json(['error' => 'Invalid JSON'], 400);
}
if (!is_array($data)) {
    return json(['error' => 'Expected an object or array'], 400);
}
```

## Request URI and Host

Framework **0.2.12+** uses the authority sent in `Host`, including an explicit port, when
creating the request URI. An internal `SERVER_PORT` does not add a port when the browser's
`Host` omits it. A request for `https://board.example.test/settings` therefore keeps that
origin when the container listens on port 8443. An explicit `Host: board.example.test:9443`
preserves port 9443.

`request()->getHeader('Host')` contains one value. The factory's synthesized Host is replaced
by the original header. The method, path, query, cookies and other headers remain intact.
This correction does not configure proxy trust or change scheme detection. Configure HTTPS
and trusted proxy headers at the host boundary as before.

## Request parameters { #combined-request-parameters }

Suppose a client posts to `/orders?id=42` and sends `id=7` in the body. Which ID
should the handler use? Framework **0.2.15+** lets you choose the source explicitly.

```php-inline
use function Naf\param;

$urlId = param()->query('id');     // '42'
$bodyId = param()->body('id');     // '7' for form data
$combined = param()->get('id');    // '7' because the body wins
$hasId = param()->has('id');       // true
```

| Read from | One value with a fallback | All values |
|---|---|---|
| URL query string | `param()->query('page', '1')` | `param()->query()` |
| Request body | `param()->body('address.city', 'unknown')` | `param()->body()` |
| Combined input | `param()->get('name', '')` | `param()->all()` |

`query()` and `body()` stay within their own source, regardless of the HTTP method.
For example, if only the URL contains `id`, `body('id')` returns null. Validate the type
before using a value. Even a field with a string fallback can contain an array.

All three lookups check the exact key first, then follow dots through nested arrays.
The fallback applies only to missing keys. For `{"profile":{"name":null}}`,
`has('profile.name')` returns true and `get('profile.name', 'Ada')` returns null.
`has()` checks the combined input. For a top-level key in one source, use
`array_key_exists('id', param()->body())` or the equivalent with `query()`.

The body uses the parsed array. If the parsed body is empty and `Content-Type` contains
`application/json`, NAF decodes the raw body. Invalid JSON and scalar JSON contribute
no fields. [Decode explicitly](#read-the-request) when malformed JSON needs its own error.
Check the media type if an endpoint accepts only HTML forms.

Existing `get()` and `all()` calls keep their merge rules. A body value replaces the
entire query value at the same string key, including nested arrays. The combined array
appends and renumbers numeric keys. The separate sources preserve their original keys.

See [Handling a POST request](recipes/post-requests.md) for validation and
[upgrading to Framework 0.2.15](compatibility.md#upgrading-to-framework-0215) for installation.

### Read a typed value from one source

Framework 0.2.16 adds six optional methods. They follow the same literal-key and dotted-path
rules as `query()` and `body()`. Raw and combined reads keep their previous behavior.

```php-inline
use function Naf\param;

$search = param()->queryString('q');
$page = param()->queryInt('page', 1);
$archived = param()->queryBool('archived');
$name = param()->bodyString('profile.name');
$id = param()->bodyInt('id');
$active = param()->bodyBool('active', true);
```

| Type | Accepted input | Default when omitted |
| --- | --- | --- |
| String | A string, including an empty string | `''` |
| Int | An integer or signed decimal digits in PHP's integer range, including leading zeros | `0` |
| Bool | A boolean, integer 1 or 0, or the strings `1/0`, `true/false`, `yes/no`, `on/off` (case insensitive) | `false` |

The second argument overrides the default for a missing key. An explicit null, an array
or a malformed value raises `Naf\Exceptions\InvalidParameterException` with HTTP status
400. The message omits submitted data. Validate required fields, ranges and permissions
in the application.

## Uploaded files

```php-inline
use function Naf\{json, request};

$file = request()->getUploadedFiles()['document'] ?? null;
if ($file === null || $file->getError() !== UPLOAD_ERR_OK) {
    return json(['error' => 'Upload failed'], 400);
}

// The application creates this private directory and decides which file types to accept.
$destination = BASE_PATH . '/storage/uploads/' . bin2hex(random_bytes(16));
$file->moveTo($destination);
```

Uploads are PSR-7 `UploadedFileInterface` objects. Do not use the client-supplied filename as
an unchecked filesystem path. Validate type and size according to your application's needs.

## Responses

```php-inline
use function Naf\{json, response};

return response('Hello', 200, ['Content-Type' => 'text/plain; charset=UTF-8']);
```

`response($content = '', $status = 200, $headers = [])` accepts a PSR-7-compatible body.
The helper sets no default content type; state it explicitly when it matters.

```php-inline
use function Naf\json;

return json(['message' => 'Created'], 201);
```

`json()` serializes the value and sets `Content-Type: application/json; charset=UTF-8`.
For a response with no body use `response('', 204)`, not `json(null, 204)`.

### Set a response cookie

Framework **0.2.15+** supplies defaults for `Naf\Support\Cookie`. This example sends a
host-only cookie for the browser session with path `/`, `HttpOnly` and `SameSite=Lax`.
Set `secure: true` on HTTPS. Use `withAddedHeader()` to preserve other cookies.

```php-inline
use Naf\Support\Cookie;
use function Naf\response;

$cookie = new Cookie('theme', 'dark', secure: true);
return response('Saved')->withAddedHeader('Set-Cookie', (string) $cookie);
```

## Responses without content

Framework **0.2.12+** suppresses content for HEAD, informational statuses, 204, 205 and 304
without reading the original stream. HEAD preserves an explicit Content-Length or uses
a known, nonzero body size when none was supplied. Otherwise the length remains unspecified,
including when the body has already been suppressed by an earlier normalization pass.

Informational statuses and 204 remove Content-Length; 205 uses zero; 304 retains supplied
representation metadata. Transfer-Encoding is removed for responses without content.
The emitter reapplies these rules after response-header listeners, which can change the
response status or body.

## HTML views

```php-inline
use function Naf\View\render;

return render('home', ['name' => 'World']);
```

This needs `naf/view`. `render()` returns a response; `view()` returns a string.
Templates must escape untrusted values explicitly with `Naf\View\s()`.
See [Views and templates](views.md).

## Redirect and refresh

After a successful form submission, a redirect gives the browser a new page to
reload. The destination gets a fresh request. Use a session flash message if
you want a confirmation to appear there once. [What survives a redirect](deep-dive/redirects.md)
follows both requests through the same contact form.

Choose one of these return statements for your action.

```php-inline
use function Naf\{redirect, refresh};

return redirect('/login');       // 302
return redirect('/new-url', 301);
return refresh();               // 302 to the current URL path, without its query string
```

## Custom responses

```php-inline
use Nyholm\Psr7\Response;

return new Response(202, ['Content-Type' => 'text/plain'], 'Accepted');
```

PSR-7 methods such as `withStatus()` and `withHeader()` return a new response.
If a header seems to disappear, check which response your method returns. The
original still has its original headers. See [Events](events.md#change-a-response) for response-header listeners.

## Logging

```php-inline
use function Naf\log;

log()->info('Imported {count} records', ['count' => 12]);
```

The default PSR-3 logger writes to `logs/app.log` under the application root. The directory
must be writable. The default logger inserts a context value where it sees a
matching placeholder such as `{count}`. See [Logging](troubleshooting.md#logging)
for more on what appears in the log.

## Redirects on the PHP development server

??? note "Framework 0.2.1 and older"

    Use `naf/framework` **0.2.2 or newer**. These releases create redirects with a valid
    HTTP/1.1 status line, including on PHP's development server. Framework 0.2.1 used HTTP/2
    here, which caused malformed responses with `php -S`. Update older installations using
    the [installation guide](install.md#starter-versions-and-updates), then remove the old
    protocol-normalization listener if you copied it from an earlier tutorial. No manual
    protocol override is needed with the supported versions.

See [Serving files](file-downloads.md) for stream responses and [Testing](testing.md) for emitted status and headers.
