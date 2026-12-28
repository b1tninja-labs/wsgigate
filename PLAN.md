# wsgigate: a WSGI application behind the kit's gateway

Plan written 2026-12-25. The name `wsgigate` was chosen by the owner on 2026-12-26 (`ROADMAP.md`, P1); the plan was first written as `wsgikit`, which is taken on PyPI. No code exists and
nothing in this directory runs. Untiered and unsequenced in `PORTFOLIO.md`. **Blocked:** the gateway protocol it
speaks is a row of the web application kit (`../webappkit/PLAN.md`, `gw.frame`) that does not exist yet.

## The idea

The web application kit joins an application's processes with a gateway: a request and a trusted context in, a
response out, over a local socket. Its service end calls a Rust `Handler`. `wsgigate` is a second service end,
written in Python, that calls a WSGI application (PEP 3333) instead.

    browser ── reverse proxy ──> edge (Rust, the kit) ── gateway, local socket ──> wsgigate (Python) ──> application(environ, start_response)

The owner asked for it on 2026-12-25 as a project of its own (`mxweb/ROADMAP.md` W17), and asked that Python not be
presented as the best route. It is not:

- **It is optional.** Nothing in `mxweb` depends on it, and nothing in the kit does. `mxweb`'s own services are Rust
  handlers.
- **Rust handlers are first-class.** They are typed, in process or behind the same gateway, and share the kit's
  guards. A Python application is a process away, pays a copy per request, and gets the context as dictionary
  entries.
- **What it is for:** putting an existing or small Python application (a report page, an internal tool, something a
  framework already does well) behind the same edge, sign-in and confinement as everything else, without giving it
  the internet, a cookie or a secret.

`rustgi`, a third-party WSGI server written in Rust that runs inside the Python process, was considered for `mxweb`
on 2026-12-12 and not chosen (`mxweb/PLAN.md`, `mxweb/docs/server-stack.md`). It is the second option below.

## Three ways to connect Python

| | A. Embed the interpreter in the Rust process | B. A Python extension module that wraps the Rust code | C. A separate Python process that speaks the gateway |
|---|---|---|---|
| What runs where | the edge or a service links `libpython` and calls the application | the Rust HTTP server is loaded into the Python process (the `rustgi` shape) | Python has its own process and its own socket |
| Needs `unsafe` | yes: the CPython C API is a foreign interface | yes, for the same reason | no |
| Third-party code | bindings such as `PyO3`, or our own over the C API | `PyO3` and a wheel builder | none: the standard library |
| Process boundary | none: a fault in Python or in any C extension it imports is a fault in the Rust process | none, and the parser of internet input sits in the application's process | the gateway socket; each side has its own user, files and network |
| What a bug in the Python application reaches | everything the Rust process holds | everything, plus the listening socket | what its own process was given |
| Distribution | a binary tied to one Python build | a wheel per platform and Python version | one pure-Python wheel |
| Concurrency | the interpreter's lock inside our thread pool | the same | Python's own threads or processes, behind a bounded connection pool |
| Cost per request | a call | a call | a local socket round trip and a copy of the content |
| Second implementation of anything | no | no | yes: the gateway codec, in Python, held to the kit's vectors |
| Fits the portfolio's rules | no (`unsafe`, a third-party dependency) | no (the same) | yes |

**Settled by the owner on 2026-12-26 (`ROADMAP.md`, P2): C, with the gateway codec taken from the kit's Rust code
through a Python binding.** That is not B: in B the Rust HTTP server and the internet-facing parser move into the
Python process, while here Python keeps its own process and socket and imports only the codec and the service end
of the gateway. The table's rows for C change in three places: third-party code is PyO3 in the kit's binding crate,
distribution is an `abi3` wheel per platform beside this pure-Python package, and nothing is implemented a second
time. `unsafe` is confined to that binding crate, as `isotpkit` does it.

The recommendation as first written, on 2026-12-25, was C with a standard-library codec: the threat model that produced the gateway (`mxweb/docs/threat-model.md`, T6 and requirements 17
and 18) wants the process that parses the internet to hold nothing and every other process to hold only what it
needs. A and B put the interpreter, and every extension module a framework imports, inside a process that design
tried to keep small. C costs a socket hop and a codec written twice, and both costs are bounded and testable. A and B
were assessed from their shape; neither `PyO3` nor the CPython embedding documentation was read (`docs/sources.md`).

## Scope

- The gateway's **service end in Python**, using the kit's codec through its binding wheel (P2); everything
  WSGI is Python on the standard library. Since 2026-12-28 (`../webappkit/ROADMAP.md`, K11) the edge starts this process
  as a child and the frames travel over its standard input and output, on Windows and on Unix alike; it opens no
  socket. It keeps the real standard output for frames and points Python's `sys.stdout` at standard error, so
  nothing an application prints can reach the edge as a frame. It handles one request at a time; the edge runs as
  many children as it wants workers. It still must check the hello, read the context, head and content frames, write
  the response frames.
- A **conforming WSGI server side** over it (below).
- The **context in `environ`**, under this gateway's own keys.
- A **runner**: `python -m <package> module:callable --socket PATH`, with a bounded worker pool, limits and an
  orderly stop.
- A **test client** in Python that speaks the edge's side of the gateway through the same binding, so the adapter is
  tested with the wheel installed and without running the edge.

## What a conforming WSGI server must do

Read in PEP 3333 through `primarysource` on 2026-12-25 (sections 4.3 and 5 to 5.8; section 6 was not read). Each
line is a row below.

- Call the application with two positional arguments. `environ` is a built-in `dict`, never a subclass (section 5).
- Put in `environ`: `REQUEST_METHOD`; `SCRIPT_NAME` and `PATH_INFO`; `QUERY_STRING` always, empty when there is no query (RFC 3875 section 4.1.7); `CONTENT_TYPE` and
  `CONTENT_LENGTH` when the request has content, the length being the decoded one (section 4.1.2); `SERVER_NAME` and `SERVER_PORT`, never empty; `SERVER_PROTOCOL`; an `HTTP_`
  variable for each request field. Every CGI value is a `str`; a variable with no value is left out (5.1).
- Put in `environ`: `wsgi.version` as `(1, 0)`, `wsgi.url_scheme`, `wsgi.input`, `wsgi.errors`, `wsgi.multithread`,
  `wsgi.multiprocess`, `wsgi.run_once` (5.1). Its own variables are lower case with a prefix unique to the gateway.
- `wsgi.input` has `read(size)`, `readline()`, `readlines(hint)` and iteration, and should report end of file at the
  request's length; `wsgi.errors` has `write`, `writelines` and `flush` (5.1).
- `start_response(status, response_headers, exc_info=None)` returns a `write` callable. It must not send the head:
  the head goes out with the first non-empty block or when the iterable is exhausted. A second call without
  `exc_info` is an error; with `exc_info` after the head was sent it must raise (5.2).
- Status and field values hold no control characters. An application that sets a hop-by-hop field should be refused
  with an error (5.2, 5.7).
- A field HTTP requires that the application left out must be added by the server (5.2). Here the edge and `httpkit`
  add `Date`, the length or the chunked coding, and `Connection`.
- Each block the application yields is passed on before the next is asked for, and is never held back (5, 5.3).
  Through the gateway that is one content frame per block, written at once.
- If the iterable has `close()`, call it when the request ends, however it ends (5).
- With a `Content-Length` from the application, send no more than it says (5.2.1).
- Strings are ISO-8859-1 code points only, both ways; content is `bytes` (5.4).
- Catch and log an exception from the application or its iterable (5.5).
- `Expect: 100-continue` is handled without the application's help (5.6). The edge answers it when it asks
  `httpkit` for the content, before the request crosses the gateway.
- Inbound hop-by-hop handling, such as the chunked coding, is the server's (5.7). The edge has done it: the content
  frames carry decoded content.
- Offer a way to run the application in one thread (5.8).

`wsgiref.validate.validator` from the standard library wraps an application and checks both sides of this contract;
the suite runs every test application through it *(web: the `wsgiref` documentation)*.

## What the gateway adds, and what WSGI applications lose

- **The context.** `environ` gets the request id, the origin, the account and session kind when there is one, and the
  access the route declared, under keys with this gateway's prefix (P6). They are built from the context frame and
  from nothing else.
- **No `HTTP_` variable is trusted, and some are not made.** RFC 3875 section 4.1.18 turns `-` into `_`, so a field
  name that contains `_` could be mistaken for another; such fields are dropped. `Proxy` is dropped: as `HTTP_PROXY`
  it is read by HTTP client libraries as a proxy setting (httpoxy, *(web)*; the page says WSGI itself is not
  affected because it sets no real environment variable, and the field is dropped all the same).
- **No cookies.** The edge forwards neither `Cookie` nor `Authorization` (`../webappkit/ROADMAP.md`, K6), so a
  framework's own login and cookie session do not work as they stand: the application takes the account from the
  context. This is the main thing an existing application must change, and the reason this is not "run any WSGI
  application unmodified". P5 was whether to relax it; the owner kept it on 2026-12-27.
- **The kit's guards still apply.** The edge has already checked the session, the fetch metadata and the limits for
  the route before Python sees the request. `wsgigate` does not repeat them and cannot weaken them.
- **No listening at all.** It reads its standard input and writes its standard output, and opens no socket.

## ASGI

Out of scope for the first version (P3).

- It is not a PEP. The specification is kept in the `django/asgiref` repository *(web)*; core version 3.0, HTTP and
  WebSocket 2.5 *(web)*. No PEP for it was found in `primarysource`'s `pep` collection, which holds PEP 333, PEP 3333
  and the unadopted PEP 444.
- An ASGI application is a coroutine, `application(scope, receive, send)`, and needs an event loop *(web)*. The
  adapter would become an asyncio program, a different design from a thread calling a function.
- Half of what ASGI adds cannot cross this edge: `httpkit` ignores `Upgrade`, so there are no WebSockets, and
  `conn` does not read and write content at once.
- The standard library implements WSGI (`wsgiref`) and nothing for ASGI *(web, and unverified for the second half)*.
- The specification says a WSGI application can be run under ASGI in a thread pool *(web)*; the reverse, an ASGI
  application under WSGI, is not offered.

What is kept open: the gateway streams content both ways in frames and signals a closed connection, which is what an
ASGI `http` scope needs (`http.request`, `http.response.start`, `http.response.body`, `http.disconnect` *(web)*). A
later ASGI adapter would be a second module over the same codec. If it is ever built it is a sibling package with its own name; `wsgigate`
stays the WSGI one.

## Templates and the binding (2026-12-26)

The owner settled the kit's K9 on 2026-12-26: templates are Jinja2 templates, rendered by Jinja2 itself, and
reminded that the portfolio can make Python bindings. Two things follow here (`../webappkit/docs/templates.md`,
"What was decided"), and they change parts of this plan written the day before:

- **A render peer.** Besides the WSGI runner, this repository is the home (settled 2026-12-27) of a second entry point: a
  small process that holds a Jinja2 environment and answers the kit's `render(name, data)` over the gateway. A Rust
  application that renders pages depends on it. Hosting a WSGI application stays optional; the render peer is not
  optional for an application that uses templates.
- **The gateway codec comes from the kit's Rust code through a binding** (PyO3, maturin, an `abi3` wheel, built from
  the kit's `py/` crate), not from a second implementation in Python. The comparison below this plan's "Three ways
  to connect Python" argued against an extension module on the grounds of `unsafe` and third-party bindings; the
  portfolio already accepts both in a dedicated binding crate (`isotpkit`, `fakeprint-python`), and the process
  boundary, which was the point of that comparison, is kept. The owner settled P2 this way the same day, and rows
  `gw.codec` and `gw.hostile` were rewritten for it.

Jinja2 and MarkupSafe are third-party and become run-time dependencies of the render peer, pinned.

## Layering

| Layer | Owns |
|---|---|
| the kit's edge (Rust) | HTTP, the session, the guards, the limits, the gateway's client end, the choice of socket |
| the gateway protocol (the kit's `gw.*` rows) | the frames and the vectors; changed only in the kit |
| **wsgigate** (Python) | the gateway's service end, `environ`, `start_response`, the worker pool, the runner |
| the WSGI application | its routes and responses; it reads the account from the context |

## Security requirements

From `mxweb/docs/threat-model.md` and the kit's plan.

1. The context comes from the context frame only. No request field, query or content can set it.
2. The service end accepts only on a local socket whose permissions admit the edge, checks the hello, and closes on
   any frame it does not understand.
3. Limits: frame sizes from the hello; head and content size; workers; time per request; a queue that refuses when
   full instead of growing. A slow or stuck application costs one worker, not the service.
4. Nothing from the context or the content is logged; an exception's text goes to `wsgi.errors` and never into the
   response.
5. No real environment variable is set from a request, and `os.environ` is not copied into `environ`.
6. The process is confined by the service manager like any other behind the gateway: its own user, its own files, no
   network. `wsgigate` needs nothing that would stop that.
7. No third-party code at run time beyond the kit's binding wheel, and for the render peer Jinja2 and MarkupSafe,
   pinned. A hosted application's own dependencies are its own.

## Milestones

Each ends in something that can be run and shown. None can start before the kit's gateway (its M3) and its Python
binding (its row `py.binding`) exist.

| Milestone | What | Done when |
|---|---|---|
| M0 | Decisions and sources | P1 to P9 in `ROADMAP.md` are answered; PEP 3333 section 6 is read (it was, on 2026-12-27); the kit's `gw.frame` is `[ok]` |
| M1 | **Binding and test client** | the kit's wheel installs; a Python test client and a Python service end exchange a request through it; a mutated frame raises one Python exception and never hangs or aborts the interpreter |
| M2 | **Adapter** | a small test application and a streaming one, each wrapped in `wsgiref.validate.validator`, answer through the Python test client with no validator error |
| M3 | **Runner, behind the real edge** | `python -m <package> module:app --socket PATH` serves a request that came through the kit's edge binary; the application sees the edge's account; a request with a forged context in its fields does not change it |
| M4 | **Limits and stop** | a stuck application, a full queue and an oversized frame are each refused without affecting another request; a stop signal finishes requests in flight |
| M5 | **A framework** | one real framework's sample application runs behind the edge with the account taken from the context (P8) |

## Obligations

| Id | Spec | Status | Where | Evidence | Rung |
|---|---|---|---|---|---|
| `src.read` | docs/sources.md | [ ] | docs | to be written: PEP 3333 section 6 and the kit's wire format are read and recorded | 0 |
| `gw.codec` | `../webappkit` `py.binding`, `gw.frame` (neither written) | [ ] | binding use | to be written: the service end imports the kit's wheel and no frame is encoded or decoded by Python code in this repository | 1 |
| `gw.hello` | `../webappkit` `gw.hello` | [ ] | codec | to be written: a wrong version or secret closes before a request is read | 1 |
| `gw.hostile` | this document, requirement 2 | [ ] | binding use | to be written: truncated and mutated frames surface as one Python exception type derived from `Exception`; none panics across the binding (a panic would arrive as a `BaseException`) or ends the process | 1 |
| `wsgi.call` | PEP 3333 section 5 | [ ] | adapter | to be written: positional call; `environ` is exactly `dict` | 2 |
| `wsgi.callable` | PEP 3333 section 4 | [ ] | adapter | to be written: a function, a class and an instance with `__call__` are each called and none is inspected | 2 |
| `wsgi.environ` | PEP 3333 section 5.1; RFC 3875 sections 4.1.2, 4.1.7 | [ ] | adapter | to be written: each required variable is present with the stated type; `QUERY_STRING` is present when empty; `CONTENT_LENGTH` is absent without content; `validator` passes | 2 |
| `wsgi.input` | PEP 3333 section 5.1 | [ ] | adapter | to be written: `read`, `readline`, `readlines` and iteration over content frames; end of file at the request's end | 2 |
| `wsgi.start` | PEP 3333 section 5.2 | [ ] | adapter | to be written: no frame is written before the first non-empty block; the `exc_info` rules each behave as stated | 2 |
| `wsgi.fields` | PEP 3333 sections 5.2, 5.7 | [ ] | adapter | to be written: a control character or a hop-by-hop field from the application is an error, logged, and a 500 if the head is unsent | 2 |
| `wsgi.blocks` | PEP 3333 sections 5, 5.3 | [ ] | adapter | to be written: each yielded block is one frame, written before the next is requested | 2 |
| `wsgi.close` | PEP 3333 section 5 | [ ] | adapter | to be written: `close()` is called after a normal end, an exception and a client that went away | 2 |
| `wsgi.length` | PEP 3333 section 5.2.1 | [ ] | adapter | to be written: content past the application's `Content-Length` is not sent; too little ends in an abort frame | 2 |
| `wsgi.latin1` | PEP 3333 section 5.4 | [ ] | adapter | to be written: field octets map to and from ISO-8859-1; a code point above U+00FF from the application is an error | 2 |
| `wsgi.errors` | PEP 3333 section 5.5 | [ ] | adapter | to be written: an exception is logged to `wsgi.errors`; its text is not in the response | 2 |
| `wsgi.thread` | PEP 3333 section 5.8 | [ ] | runner | to be written: one request at a time per process; `wsgi.multithread` is false and `wsgi.multiprocess` is true, which is what is true under K11 | 3 |
| `ctx.environ` | requirement 1; P6 | [ ] | adapter | to be written: the context keys equal the context frame; a request with every field forged leaves them unchanged | 3 |
| `ctx.no-underscore` | RFC 3875 section 4.1.18 | [ ] | adapter | to be written: a field name with `_`, and `Proxy`, make no `HTTP_` variable | 2 |
| `ctx.no-env` | requirement 5 | [ ] | adapter | to be written: `environ` holds nothing of `os.environ`; no request changes `os.environ` | 2 |
| `run.socket` | requirement 2 | [ ] | runner | to be written: the process opens no listening socket; with standard input closed it exits; `print` in an application reaches standard error and never standard output | 3 |
| `run.limits` | requirement 3 | [ ] | runner | to be written: a stuck application, a full queue and an oversized frame are each refused while another request is served | 4 |
| `run.stop` | this document | [ ] | runner | to be written: a stop signal ends accepting and finishes requests in flight within a bound | 4 |
| `run.e2e` | `../webappkit` M3 | [ ] | runner | to be written: a request through the kit's edge binary reaches the application with the edge's account | 3 |
| `fw.sample` | P8 | [ ] | tests | to be written: one framework's sample application behind the edge | 5 |

Spec cells carry a section only where it was read and recorded in `docs/sources.md`. No test exists for any row:
this directory holds no code.

## Non-goals

- An HTTP server. It never parses HTTP and never listens on the network; `wsgiref.simple_server` and the many WSGI
  servers already do that.
- FastCGI, SCGI or the uwsgi protocol. The comparison is in `../webappkit/docs/gateway-protocols.md`.
- Embedding Python in Rust, or Rust in Python.
- ASGI, WebSockets, HTTP/2 (first version; P3).
- A web framework, middleware collection or session library.
- Running an unmodified application that expects its own cookies (P5, settled 2026-12-27).
- Anything `mxweb` needs.
