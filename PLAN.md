# wsgigate: a prefork WSGI server over the kit's Rust code

Plan written 2026-12-25 and rewritten 2026-12-28, when the owner chose a different design (`ROADMAP.md`, P10). The
name `wsgigate` was chosen by the owner on 2026-12-26 (P1). No code exists and nothing in this directory runs.
Tier 4, Wave 5 in `PORTFOLIO.md`. **Blocked:** it imports the web application kit's Python binding
(`../webappkit/PLAN.md`, row `py.binding`), which does not exist yet.

## The idea

A project's web part is a Python program, and its substance is Rust. The owner's words, 2026-12-28: this "provides
good separation of 'application' and 'presentation' like a private / public interface".

- **Application**: the project's Rust core, reached from Python through that project's own binding. That binding is
  the private interface.
- **Presentation**: a WSGI application (PEP 3333) in Python that renders pages with Jinja2 and answers HTTP. HTTP is
  the public interface.
- **wsgigate**: the server that runs the presentation. It is Python, and the parts of it that read what the
  internet sends are the kit's Rust code, imported as a library.

    browser ── reverse proxy ──> wsgigate worker (Python) ──> application(environ, start_response) ──> the project's Rust core, by its binding
                                      │
                                      └─ the kit's binding: HTTP parsing and writing, cookies, guards, static files

A master process opens the listening socket and runs several worker processes. Each worker accepts connections,
hands the octets to the kit's HTTP engine through the binding, and calls the application. A failure in Python
costs the requests in one worker, which is one request when a worker takes one at a time.

This replaces the plan of 2026-12-25 to 2026-12-28, in which a Rust edge owned every connection and Python sat
behind it as a separate process speaking the kit's gateway frames. The comparison that led here is
`../webappkit/docs/python-hosting.md`. On 2026-12-25 the owner had asked that Python not be presented as the best
route for an application; that still holds for the application, which is Rust, and no longer for the presentation.

## Three ways to connect Python

The table of 2026-12-25, kept because the choice moved across it twice.

| | A. Embed the interpreter in the Rust process | B. A Python extension module that wraps the Rust code | C. A separate Python process that speaks the gateway |
|---|---|---|---|
| What runs where | a Rust server links `libpython` and calls the application | the Rust code is loaded into the Python process | Python has its own process behind a Rust edge |
| Process boundary between Rust and Python | none | none | the gateway |
| What contains a Python failure | nothing | the worker process it happened in, if there are several | the worker process, and the edge answers the client |
| Third-party code | PyO3 | PyO3 and maturin | PyO3 and maturin, for the codec |
| Frames between Rust and Python | none | none | yes |

- 2026-12-25: C was recommended, with a codec written again in Python.
- 2026-12-26: the owner settled C with the codec taken from the kit through a binding (P2).
- 2026-12-28: the owner chose **B, run as several worker processes** (P10). What changed the assessment: the
  research found that the servers which contain Python failures all do it with worker processes, that this needs no
  Rust process in front, and that the frames, the pool of children and the render peer existed only to serve C.
  The original objection to B was that the parser of internet input sits in the application's process. That is
  accepted: the parser is still the kit's Rust code, the reverse proxy is still in front, and what B gives up is
  stated under "Security requirements".

## Scope

- A **master**: opens the listening socket, starts a fixed number of workers, restarts one that exits, kills one
  that stops reporting, retires one after a set number of requests, and stops in order.
- A **worker**: accepts connections on the shared socket and drives the kit's HTTP engine through the binding. The
  engine is sans-I/O (`httpkit::conn`), so Python owns the socket and the clock and Rust owns the parsing, the
  limits and the response octets.
- A **conforming WSGI server side** (below), built on what the engine yields.
- **Request rules from the kit**, applied before the application is called: the cross-site guard, the session
  cookie read and consumed, the limits.
- **Static files** from the kit's bundle manifest, served without calling the application.
- A **page helper** for Jinja2: one function that makes an environment with the settings the kit's research
  requires, and a script nonce for each response.
- A **runner**: `python -m <package> module:callable`, with the address, the number of workers and the limits as
  options.

## What a conforming WSGI server must do

Read in PEP 3333 through `primarysource` on 2026-12-25, 2026-12-27 and by a subagent that day (`docs/sources.md`).
Each line is a row below.

- Call the application with two positional arguments. `environ` is a built-in `dict`, never a subclass (section 5).
  The server must not depend on what kind of callable it was given (section 4).
- Put in `environ`: `REQUEST_METHOD`; `SCRIPT_NAME` and `PATH_INFO`; `QUERY_STRING` always, empty when there is no
  query (RFC 3875 section 4.1.7); `CONTENT_TYPE` and `CONTENT_LENGTH` when the request has content, the length
  being the decoded one (section 4.1.2); `SERVER_NAME` and `SERVER_PORT`, never empty; `SERVER_PROTOCOL`; an
  `HTTP_` variable for each request field. Every CGI value is a `str`; a variable with no value is left out (5.1).
- Put in `environ`: `wsgi.version` as `(1, 0)`, `wsgi.url_scheme`, `wsgi.input`, `wsgi.errors`, `wsgi.multithread`,
  `wsgi.multiprocess`, `wsgi.run_once` (5.1). Its own variables are lower case with a prefix unique to this server.
- `wsgi.input` has `read(size)`, `readline()`, `readlines(hint)` and iteration, and should report end of file at the
  request's length; `wsgi.errors` has `write`, `writelines` and `flush` (5.1).
- `start_response(status, response_headers, exc_info=None)` returns a `write` callable. It must not send the head:
  the head goes out with the first non-empty block or when the iterable is exhausted. A second call without
  `exc_info` is an error; with `exc_info` after the head was sent it must raise (5.2).
- Status and field values hold no control characters. An application that sets a hop-by-hop field should be refused
  with an error (5.2, 5.7).
- A field HTTP requires that the application left out must be added by the server (5.2). The kit's engine adds
  `Date`, the length or the chunked coding, and `Connection`.
- Each block the application yields is passed on before the next is asked for, and is never held back (5, 5.3).
- If the iterable has `close()`, call it when the request ends, however it ends (5).
- With a `Content-Length` from the application, send no more than it says (5.2.1).
- Strings are ISO-8859-1 code points only, both ways; content is `bytes` (5.4).
- Catch and log an exception from the application or its iterable (5.5).
- `Expect: 100-continue` is handled without the application's help (5.6). The engine answers it when the
  application first reads the content.
- Inbound hop-by-hop handling, such as the chunked coding, is the server's (5.7). The engine does it: the
  application reads decoded content.
- Offer a way to run the application in one thread (5.8). One request at a time per worker is the default here.

`wsgiref.validate.validator` from the standard library wraps an application and checks both sides of this contract;
the suite runs every test application through it. Its documentation says it does not guarantee compliance *(web)*.

## What the server adds, and what WSGI applications lose

This section was "What the gateway adds" until 2026-12-28. The rules are the same; what enforces them changed from
a process boundary to the code of the worker.

- **The account.** `environ` gets the request id, the origin, and the account and session kind when there is one,
  under keys with this server's prefix (P6). They are produced by the kit's code from the session cookie and from
  nothing else.
- **No `HTTP_` variable is trusted, and some are not made.** RFC 3875 section 4.1.18 turns `-` into `_`, so a field
  name that contains `_` could be mistaken for another; such fields are dropped. `Proxy` is dropped: as `HTTP_PROXY`
  it is read by HTTP client libraries as a proxy setting (httpoxy, *(web)*).
- **No cookies.** The worker consumes `Cookie` and `Authorization` before `environ` is built (P5, with the kit's
  K6). The application takes the account from the keys above and cannot set a cookie of its own. This is the main
  thing an existing application must change.
- **The kit's guards apply first.** The cross-site check and the limits run before the application is called, and
  the application cannot turn them off.
- **What is no longer true.** The application and the code that reads the cookie share a process. Nothing outside
  that process keeps one from the other; the rules above hold because the worker's code follows them.

## ASGI

Out of scope for the first version (P3).

- It is not a PEP. The specification is kept in the `django/asgiref` repository *(web)*; core version 3.0, HTTP and
  WebSocket 2.5 *(web)*. No PEP for it was found in `primarysource`'s `pep` collection, which holds PEP 333, PEP 3333
  and the unadopted PEP 444.
- An ASGI application is a coroutine, `application(scope, receive, send)`, and needs an event loop *(web)*. The
  worker would become an asyncio program, a different design from a thread calling a function.
- Half of what ASGI adds is not available: `httpkit` ignores `Upgrade`, so there are no WebSockets, and `conn` does
  not read and write content at once.
- The standard library implements WSGI (`wsgiref`) and nothing for ASGI *(web)*.

If an ASGI server is ever built it is a sibling package with its own name; `wsgigate` stays the WSGI one.

## Templates and the binding (2026-12-26)

Rewritten 2026-12-28. The owner settled on 2026-12-26 that templates are Jinja2 templates rendered by Jinja2 itself
(the kit's K9), and reminded that the portfolio can make Python bindings. Under the design of 2026-12-28 that needs
no machinery: the presentation is a Python program, so it imports Jinja2 and calls it. The render peer planned here
between those dates, a separate process answering a Rust program's `render` call, is withdrawn.

What this project still owes templates is a helper that makes the environment correctly, because the defaults are
not safe *(web, `../webappkit/docs/notes/python.md`)*:

- Autoescaping is off by default, and `select_autoescape()` leaves names without an html, htm or xml ending
  unescaped. The helper sets `autoescape=True`.
- An undefined name renders as nothing by default. The helper sets `StrictUndefined`.
- Templates load from the program's own directory and from nowhere else; the helper checks names itself, since the
  loader's refusal of `..` is in Jinja2's source and not in its documentation.
- No option stops a template from containing `{% autoescape false %}` or `|safe`. Whether the helper refuses
  templates that contain them is P11.
- A script nonce comes from the kit for each response, at least 128 bits from a secure generator (CSP Level 3
  section 7.1). A nonce does not cover an inline event handler or a `javascript:` URL, so templates contain neither.

Jinja2 and MarkupSafe are third-party and are dependencies of the presentation, pinned. MarkupSafe is published
only as compiled wheels *(web)*; whether that is acceptable is P11.

## Layering

| Layer | Owns |
|---|---|
| the reverse proxy | TLS, the public address, and the answer a client gets when a worker is killed |
| **wsgigate** master (Python) | the listening socket, the workers and their lifetime |
| **wsgigate** worker (Python) | accepting, the socket and the clock, `environ`, `start_response`, calling the application |
| the kit's binding (Rust) | parsing and writing HTTP, limits, cookies and the session lookup, guards, static files, escaping |
| the presentation (a WSGI application) | routes, pages, Jinja2 |
| the project's own binding (Rust) | the application: everything the presentation is allowed to ask for |

## Security requirements

From `mxweb/docs/threat-model.md` and the kit's plan, restated for this design.

1. The account in `environ` comes from the session cookie through the kit's code. No request field, query or
   content can set it.
2. Only the reverse proxy can reach a worker: the listening socket is a local address, never a routable one, and
   the server refuses to start otherwise.
3. Limits: head and content size; time per request; connections per worker; a backlog that refuses when full
   instead of growing. A slow or stuck application costs one worker, not the service.
4. Nothing from the cookie, the account or the content is logged; an exception's text goes to `wsgi.errors` and
   never into the response.
5. No real environment variable is set from a request, and `os.environ` is not copied into `environ`.
6. A worker holds no long-lived secret that the presentation does not need. What the project's Rust core may do is
   decided by its binding, which exposes operations and not storage.
7. A failure in Python is contained to a worker: a crash, a hang past the timeout, and memory past a limit each
   end one worker, the master replaces it, and no other request is lost.
8. Third-party code at run time: the kit's binding wheel, Jinja2 and MarkupSafe, pinned. A presentation's other
   dependencies are its own.

What this design does not give, and the earlier one did: a boundary enforced by the operating system between the
code that parses the internet and the code that renders pages. Where a project needs that, its Rust core runs as a
separate process under another user and the presentation reaches it through the kit's gateway, which remains for
that purpose.

## Milestones

Each ends in something that can be run and shown. None can start before the kit's binding (its row `py.binding`)
exposes the HTTP engine.

| Milestone | What | Done when |
|---|---|---|
| M0 | Decisions and sources | P10 to P12 in `ROADMAP.md` are answered; the kit's binding surface is fixed |
| M1 | **One worker** | a single process serves a test application on loopback through the kit's engine; a slow client and an oversized head are each cut off by the engine's limits |
| M2 | **WSGI** | a small test application and a streaming one, each wrapped in `wsgiref.validate.validator`, answer real HTTP requests with no validator error |
| M3 | **Master and workers, Linux** | several workers share one listening socket; a worker that is killed, one that hangs and one that exits are each replaced while another request is served |
| M4 | **The kit's rules** | a cross-site POST is refused before the application runs; the application sees the account and never the cookie; a request with a forged account in every field it can set does not change it; a bundle's files are served without calling the application |
| M5 | **Windows** | the same suite passes on Windows with the number of workers P12 settles |
| M6 | **A presentation** | a sample application renders a Jinja2 page through the page helper and calls a small Rust core through a binding of its own; one real framework's sample application runs too (P8) |

## Obligations

| Id | Spec | Status | Where | Evidence | Rung |
|---|---|---|---|---|---|
| `src.read` | docs/sources.md | [ ] | docs | to be written: the kit's binding surface, and Python's documentation of `multiprocessing` start methods and of sharing a socket between processes, are read and recorded | 0 |
| `bind.use` | `../webappkit` `py.binding` (not written) | [ ] | worker | to be written: the worker imports the kit's wheel; no HTTP is parsed or written by Python code in this repository | 1 |
| `bind.hostile` | requirement 3 | [ ] | worker | to be written: malformed, truncated and oversized requests each end in the engine's refusal as one Python exception type derived from `Exception`; none panics across the binding (a panic would arrive as a `BaseException`) or ends the worker | 1 |
| `wsgi.call` | PEP 3333 section 5 | [ ] | worker | to be written: positional call; `environ` is exactly `dict` | 2 |
| `wsgi.callable` | PEP 3333 section 4 | [ ] | worker | to be written: a function, a class and an instance with `__call__` are each called and none is inspected | 2 |
| `wsgi.environ` | PEP 3333 section 5.1; RFC 3875 sections 4.1.2, 4.1.7 | [ ] | worker | to be written: each required variable is present with the stated type; `QUERY_STRING` is present when empty; `CONTENT_LENGTH` is absent without content; `validator` passes | 2 |
| `wsgi.input` | PEP 3333 section 5.1 | [ ] | worker | to be written: `read`, `readline`, `readlines` and iteration over the engine's content events; end of file at the request's end | 2 |
| `wsgi.start` | PEP 3333 section 5.2 | [ ] | worker | to be written: nothing is sent before the first non-empty block; the `exc_info` rules each behave as stated | 2 |
| `wsgi.fields` | PEP 3333 sections 5.2, 5.7 | [ ] | worker | to be written: a control character or a hop-by-hop field from the application is an error, logged, and a 500 if the head is unsent | 2 |
| `wsgi.blocks` | PEP 3333 sections 5, 5.3 | [ ] | worker | to be written: each yielded block is sent before the next is requested | 2 |
| `wsgi.close` | PEP 3333 section 5 | [ ] | worker | to be written: `close()` is called after a normal end, an exception and a client that went away | 2 |
| `wsgi.length` | PEP 3333 section 5.2.1 | [ ] | worker | to be written: content past the application's `Content-Length` is not sent; too little closes the connection | 2 |
| `wsgi.latin1` | PEP 3333 section 5.4 | [ ] | worker | to be written: field octets map to and from ISO-8859-1; a code point above U+00FF from the application is an error | 2 |
| `wsgi.errors` | PEP 3333 section 5.5 | [ ] | worker | to be written: an exception is logged to `wsgi.errors`; its text is not in the response | 2 |
| `wsgi.thread` | PEP 3333 section 5.8 | [ ] | worker | to be written: one request at a time per worker; `wsgi.multithread` is false and `wsgi.multiprocess` is true | 3 |
| `ctx.environ` | requirement 1; P6 | [ ] | worker | to be written: the account keys equal what the kit's session lookup returned; a request with every field forged leaves them unchanged | 4 |
| `ctx.no-cookie` | P5; the kit's K6 | [ ] | worker | to be written: `environ` has no `HTTP_COOKIE` and no `HTTP_AUTHORIZATION`; a `Set-Cookie` from the application is refused | 4 |
| `ctx.no-underscore` | RFC 3875 section 4.1.18 | [ ] | worker | to be written: a field name with `_`, and `Proxy`, make no `HTTP_` variable | 2 |
| `ctx.no-env` | requirement 5 | [ ] | worker | to be written: `environ` holds nothing of `os.environ`; no request changes `os.environ` | 2 |
| `guard.first` | the kit's `guard.fetch-site` | [ ] | worker | to be written: a cross-site POST is refused and the application is not called | 4 |
| `static.serve` | the kit's `static.*` rows | [ ] | worker | to be written: a file of the bundle is served with its integrity, caching and variant by the kit's code and the application is not called; a path outside the manifest is 404 | 4 |
| `page.env` | Jinja2 API page *(web)* | [ ] | page helper | to be written: the helper's environment escapes a hostile value in text and in a quoted attribute, fails on an undefined name, and refuses a template name outside its directory | 6 |
| `page.nonce` | CSP Level 3 sections 6.1.10, 7.1 | [ ] | page helper | to be written: each response carries a policy with a nonce of at least 128 bits that no other response has, and the page's scripts carry it | 6 |
| `run.listen` | requirement 2 | [ ] | master | to be written: a routable address is refused; on Unix a socket path's mode admits only the reverse proxy's user | 3 |
| `run.workers` | requirement 7; Gunicorn's design *(web)* | [ ] | master | to be written: a worker that is killed, one that exits and one that stops reporting past the timeout are each replaced while a request in another worker completes | 3 |
| `run.recycle` | requirement 7 | [ ] | master | to be written: a worker is retired after the set number of requests, between requests | 3 |
| `run.limits` | requirement 3 | [ ] | worker | to be written: a stuck application, a full backlog and an oversized request are each refused while another request is served | 3 |
| `run.stop` | this document | [ ] | master | to be written: a stop signal ends accepting and finishes requests in flight within a bound | 3 |
| `run.windows` | P12 | [ ] | master | to be written: the suite of `run.workers` passes on Windows with the number of workers P12 settles | 5 |
| `fw.sample` | P8 | [ ] | tests | to be written: one framework's sample application runs under the server | 6 |
| `app.sample` | P10 | [ ] | tests | to be written: a sample presentation renders a page with data it got from a Rust core through that core's own binding | 6 |

Spec cells carry a section only where it was read and recorded in `docs/sources.md`. No test exists for any row:
this directory holds no code.

## Non-goals

- TLS, HTTP/2, WebSockets. The reverse proxy has TLS; the kit's engine is HTTP/1.1.
- FastCGI, SCGI or the uwsgi protocol. The comparison is in `../webappkit/docs/gateway-protocols.md`.
- Embedding Python in a Rust process. Python is the host; Rust is what it imports.
- An HTTP parser in Python. Parsing is the kit's.
- ASGI (first version; P3).
- A web framework, middleware collection or session library.
- Running an unmodified application that expects its own cookies (P5, settled 2026-12-27).
- Threads or several interpreters as the way to contain failures. Neither does
  (`../webappkit/docs/python-hosting.md`).
