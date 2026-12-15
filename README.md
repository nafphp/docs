# NAF documentation

The documentation source is `pages/`; `mkdocs.yml` defines navigation. The generated website
in `site/` is ignored. Read [the installation guide](pages/install.md) to build an application.
The current recipes target the published NAF 0.2 releases, not unreleased sibling checkouts.

## Preview and check

From this repository, with Python 3.9+, PHP 8.3+ (including `mbstring` and `pdo_sqlite`) and Composer:

```sh
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
python tools/check_pages.py
mkdocs build --strict
mkdocs serve
```

Read [DOCUMENTATION_STYLE.md](DOCUMENTATION_STYLE.md) before changing prose or examples.
The website lists all chapters in one navigation, grouped by reader task: getting started,
fundamentals, web pages, tutorials, Deep Dive, data, background work, integrations, identity and security,
extending NAF and operating. Reference pages and applications built with NAF follow these
guides. Keep the complete chapter list available from every page when reorganizing the
navigation. Chapters declare package requirements in front matter. The hook renders
install commands and transitive dependencies after the introduction. When a tutorial includes its own installation steps or starts
with all dependencies installed, keep the requirements and set `install_instructions: inline`
so readers get one set of instructions for that starting point. To preserve page URLs
and useful heading anchors, reorganize content through `nav:` and keep files in place.

The Plugins section includes the [Flow chapter](pages/flow.md). Its complete PHP and
HTML-fragment example is copied into a fresh application and checked against the published
package by the example runner.

## Test what readers copy

```sh
python tools/test_examples.py
```

The test creates a fresh `composer create-project naf/app` installation and a separate core-only
project in temporary directories. The small website and storage-free JSON API each install
their own minimal dependency set in separate projects. It extracts the **actual file-titled Markdown blocks**,
lints their PHP and tests them through local HTTP servers. It checks HTML and JSON, validation,
escaping, CSRF, a local mail outbox, login persistence/logout/suspension, ORM save/find and
SQLite API persistence and errors, and database migrations (apply, repeat and roll back). It also exercises the documented
service tests, supplied-request tests, HTTP smoke tests, plugin discovery, application commands,
streamed downloads, queue failure/retry, scheduling, MCP scopes and a fake HTTP transport.
The request-handling example updates Framework to 0.2.12+ and checks sequential supplied
requests without emission; HTTP smoke tests still verify the actual server response.
The Deep Dive checks change a route path, follow an encoded name, replace a shared
service and follow a redirect through the contact form and its local outbox.
The small scenarios check shared layouts,
HTML escaping, bounded query input, response headers and sanitized JSON failures.
Separate controller and view fixtures check named route arguments, constructor injection,
response types, template variables, partials, layout blocks, asset tags and custom search
paths through real HTTP requests and CLI rendering. The ORM fixture also saves and reads a
many-to-many relation and verifies that repeating it does not duplicate the pivot row.
The chapter audit also exercises custom event listeners and their result order, bilingual
translation files, custom queue paths, scheduled payloads, RBAC scope sources and the
cheat-sheet layout fragment, plus the application Auth provider and WebSocket flags.
The Monitoring chapter's complete CLI example and standalone capture fragment run against
published packages, checking declared labels, the shared helper and a container exporter override.
The CMS chapter runs in a fresh starter with the published package: asset publication,
SQLite migrations, the first administrator, real login/logout and the documented protected
page/template, including preservation of the starter guide and immutable vendor files.
See [the content audit](CONTENT_AUDIT.md) for chapter coverage.
The Alexa example runs in its own minimal host and checks setup, doctor, OAuth discovery,
service tokens, JSON/SSE tool calls and revocation against the published packages.
It never sends mail externally. Temporary projects and servers are cleaned up, including on
test failure.
The OAuth request-lifetime example runs against published OAuth Server 0.2.6+ and MCP 0.2.7+.
It checks explicit PSR-7 requests and token A, missing/invalid tokens and token B through one application
and resource-server instance. It also checks the configured MCP authenticator with explicit
requests and sequential `POST /mcp` calls on that application.

To reuse a starter that already has `naf/auth`, `naf/orm` and `naf/mail` installed:

```sh
python tools/test_examples.py --starter /absolute/path/to/nafphp-demo
```

That source directory is only read; tests run on copies. File-titled blocks are complete files;
untitled reference fragments are not automatically executable applications. Keep prerequisites,
file locations and expected results explicit when adding examples.

Give every fenced block a language: `php` for PHP files beginning with `<?php`, `php-inline`
for PHP fragments without an opening tag, and `html+php` for templates mixing HTML and PHP.
The configured `php-inline` lexer enables highlighting without adding a tag to the copied code.
Use `bash` for shell commands, `ini` for environment files and `text` for directory trees or
command output. Reserve file titles for complete files so the example runner can test them.

## Refresh screenshots and console output

```sh
pip install -r requirements-screenshots.txt
python -m playwright install chromium
python tools/capture_screenshots.py
```

The script builds the same fixtures as the example runner from the published starter and
packages, drives them with Playwright and writes WebP images to `pages/assets/screenshots/`
and command output to `snippets/output/`, which pages include with `--8<--`. Refresh both after
releases that change a visible page or a command's output, then review the images before
committing them. Screenshots show browser UI only; terminal output stays copyable text.
Every image needs alt text describing what the reader should notice.

## Refresh generated references

```sh
python tools/gen_reference.py
python tools/check_pages.py
mkdocs build --strict
```

The generator installs published `naf/*` libraries and reflects function signatures and
summaries, namespaces, versions, command definitions and configuration defaults. It excludes
`@internal` helpers. It writes `pages/function-index.md`, `pages/cli-commands.md`,
`pages/configuration-reference.md`, `pages/packages.md` and `tools/packages.json`; review and
commit them together. `--project`
accepts an existing installation containing all documented packages and requires no download.

`check_pages.py` recursively checks all chapters, including `pages/recipes/`, against that
snapshot: package names, helper imports, NAF class imports and CLI commands. The strict MkDocs
build checks links, anchors and navigation. CI refreshes the release inventory and runs the
HTTP checks on pull requests; deployment only runs on `main` after checks pass.

For a machine with a broken optional PHP extension configuration, the scripts accept command
overrides without changing application files:

```sh
export PHP_COMMAND='php -n'
export COMPOSER_COMMAND='php -n /absolute/path/to/composer'
```

Use `-n` only if the required extensions are compiled into that PHP binary; otherwise supply a
working INI configuration. Starter 0.2.5 locks framework 0.2.12, form 0.2.4, session 0.2.3
and view 0.2.3. Its fresh installation no longer requires PDO. Redirects use the framework
directly, without the old protocol-normalization listener. The test runner exercises the
untouched published starter before adding recipe dependencies, so a broken starter lock
cannot be hidden by an update.

## Contributor and agent guidance

Read [the shared workflow](AGENT_WORKFLOW.md) for NAF conventions and contribution permissions,
and [the release procedure](RELEASING.md) when preparing or publishing a package. Each plugin
repository provides its own `AGENTS.md` with its API, extension points and verification commands.
These contributor documents are maintained here so standalone plugin clones can link to one source.

[Code style](CODE_STYLE.md) defines the shared PER Coding Style 3.0 rules, readability
guidance and a formatter template for plugin repositories.
