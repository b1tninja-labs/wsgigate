# Sources

Read on 2026-12-25. PEP and RFC text through the `primarysource` tools; a section listed as read was read in whole.
*(web)* marks a page fetched by a research agent that day through a tool that summarises each page: nothing from
such a page was re-read by the author, and quotations from them are as relayed.

## Specifications, through `primarysource`

| Source | Used for | Read |
|---|---|---|
| PEP 3333, Python Web Server Gateway Interface v1.0.1 (Final; `pep` collection at commit 155e5bee7d98) | what a conforming server must do | sections 4.3, 5, 5.1, 5.2, 5.2.1, 5.3, 5.3.1, 5.3.2, 5.4, 5.5, 5.6, 5.7, 5.8; and on 2026-12-27 section 6 (6.1 to 6.5). **Not read:** sections 1 to 4.2, 4.4, 7, 8 |
| PEP 333 (Final, Informational), PEP 444 (Web3) | found by search while looking for ASGI | titles only |
| PEP 541, Package Index Name Retention | whether the PyPI name could be transferred | section 5.3 |
| RFC 3875, CGI 1.1 (INFORMATIONAL, independent stream, current) | the `HTTP_` mapping that `environ` inherits | section 4.1.18; status by `rfc_info`; and on 2026-12-27 sections 4.1.1, 4.1.5, 4.1.11, 4.1.13, 4.1.14. **Not read:** the rest of 4.1.2 to 4.1.17 |

A search of the `pep` collection for ASGI returned only the three PEPs above. That is evidence that no PEP defines
ASGI, not proof.

PEP 3333 cites RFC 2616 for the status line, field names, hop-by-hop fields and `Expect`. RFC 2616 is obsolete
(`httpkit/docs/rfc-map.md`); the current documents are RFC 9110 and RFC 9112, and the sections that replace the ones
PEP 3333 cites were **not** looked up.

## What the 2026-12-27 readings say

- **`REMOTE_USER` is defined by HTTP authentication.** RFC 3875 section 4.1.11: "a user identification string
  supplied by client as part of user authentication", and it "MUST be set to the user-ID supplied" when the
  request required HTTP Authentication. Section 4.1.1 ties `AUTH_TYPE` to the `auth-scheme` of the request's
  `Authorization` field. The edge authenticates with a session and forwards no `Authorization`, so neither
  definition is met by the account in the context.
- **`SCRIPT_NAME` and `PATH_INFO`.** Sections 4.1.13 and 4.1.5: both are not URL-encoded; `SCRIPT_NAME` "MUST
  still be set" when empty and contains no `PATH_INFO` segment; the server "MUST preserve the case" of
  `PATH_INFO` and "MAY reject the request" for values it finds objectionable, which "MAY include" an encoded "/"
  that decoding would turn into a path separator.
- **`SERVER_NAME`.** Section 4.1.14: the host the request is directed to, taken from `Host` where virtual hosts
  share an address.
- **Extension keys.** PEP 3333 section 6.1: an extension that replaces some WSGI functionality "must" be invoked
  through the part it replaces. The context keys replace nothing in WSGI, so plain `environ` keys are enough.
- **Configuration.** Section 6.2: a server "should" let the deployer put name-value pairs into `environ`.
- **URL reconstruction.** Section 6.3 uses `wsgi.url_scheme`, `HTTP_HOST` (else `SERVER_NAME` and
  `SERVER_PORT`), `SCRIPT_NAME`, `PATH_INFO` and `QUERY_STRING`, so each must agree with what the edge saw.
- **`wsgi.file_wrapper`.** Section 6.5: a server "may" offer it. If it does, it "must" return an iterable, must
  not transmit before that iterable is returned by the application, and must pass on `close()`.

## The 2026-12-27 fan-out

A research subagent read the rest of PEP 3333 and of RFC 3875 section 4.1 and left
[notes/wsgi.md](notes/wsgi.md). Read: PEP 3333 sections 1 to 4.2, 4.4, 7, 8 and 10; RFC 3875 sections 4.1.2 to
4.1.4, 4.1.6 to 4.1.10, 4.1.12, 4.1.15 to 4.1.17, and the three errata on file (none verified). Not read: PEP 3333
sections 9 and 11; RFC 3875 outside 4.1. This session checked three of its claims against the source (below, marked
checked). A second subagent read Python's documentation on the web; its notes are in
`../webappkit/docs/notes/python.md`.

- **`QUERY_STRING` is always set** (checked). RFC 3875 section 4.1.7: "The server MUST set this variable", as an
  empty string when there is no query. `PLAN.md` said "when not empty"; it is corrected.
- **`CONTENT_LENGTH` is the decoded length** (checked). Section 4.1.2: set "if and only if the request is
  accompanied by a message-body", and it "must reflect the length of the message-body after the server has removed
  any transfer-codings or content-codings". The edge decodes chunked requests, so the length must come over the
  gateway or the variable cannot be set for them.
- **A callable is only called** (checked). PEP 3333 section 4: a server "must not have any dependency on what kind
  of callable was provided to it". New row `wsgi.callable`.
- **Values only the edge knows.** `REMOTE_ADDR`, `SERVER_PORT` and `SERVER_PROTOCOL` are each required by RFC 3875
  and describe a connection this process never sees. Behind the reverse proxy each has two candidates (the proxy's
  and the browser's). They must arrive in the gateway's head frame; which candidate is an ask to the kit.
- **PEP 3333 cites an Internet-Draft of CGI**, `draft-coar-cgi-v11-03`, not RFC 3875, and cites RFC 2616 nine
  times, in sections 5.2, 5.2.1, 5.4, 5.6 and 5.7 only. The sections of RFC 9110 and RFC 9112 that replace them
  are still not looked up.
- **Python's library** *(web, Python 3.15.3 pages)*: `AF_UNIX` is not documented as available on Windows;
  `wsgiref.types` exists from 3.11; `wsgiref.validate` does not guarantee compliance; no module of the standard
  library was found to implement ASGI.
- **A Rust panic is not an `Exception`** *(web)*. PyO3 turns a panic into `PanicException`, a `BaseException`.
  Row `gw.hostile` is reworded so it does not rely on catching `Exception`.

## ASGI and the standard library *(web)*

| Source | Used for |
|---|---|
| <https://asgi.readthedocs.io/en/latest/specs/main.html> | core specification 3.0; the `application(scope, receive, send)` coroutine; asyncio-compatible |
| <https://asgi.readthedocs.io/en/latest/specs/www.html> | HTTP and WebSocket specification 2.5; the `http` scope and its four events; the WSGI compatibility section |
| <https://asgi.readthedocs.io/en/latest/specs/lifespan.html>, `extensions.html`, `introduction.html` | lifespan events; the extensions; "designed to be a superset of WSGI" |
| <https://github.com/django/asgiref> | where the specification is kept; `asgiref.wsgi.WsgiToAsgi` runs a WSGI application in a thread pool |
| <https://docs.python.org/3/library/wsgiref.html> | `wsgiref.validate.validator`, `wsgiref.handlers`, `wsgiref.simple_server`, `wsgiref.types` (added in 3.11) |

Not verified by any page: that ASGI is not a PEP (no page says so), and that the standard library has no ASGI
implementation (the `wsgiref` page simply does not mention ASGI).

## The gateway and its alternatives

`../webappkit/docs/gateway-protocols.md` and `../webappkit/docs/sources.md` hold the FastCGI, SCGI, uwsgi, AJP and
HTTP-over-a-socket reading, and <https://httpoxy.org/> *(web)* for the `Proxy` field.

## First-party, read in the tree

| Source | Used for |
|---|---|
| `mxweb/docs/architecture.md`, `mxweb/docs/threat-model.md` | the gateway; T6 and requirements 17 and 18 |
| `mxweb/PLAN.md`, `mxweb/docs/server-stack.md` | what was recorded about `rustgi` (the lines that name it) |
| `mxweb/ROADMAP.md` | W17 |

## Not read

| Source | Why it matters |
|---|---|
| `PyO3`, and CPython's "Embedding Python" and C API documentation | options A and B in `PLAN.md` were judged from their shape: a foreign interface and one process. No detail of either was checked |
| `rustgi`'s own repository | not re-read; `mxweb/docs/server-stack.md` says it was last checked on 2026-12-13 |
| Python's `socket` documentation | whether `AF_UNIX` exists on Windows |
| Any WSGI server's source (gunicorn, waitress, `wsgiref.handlers`) | how others order `start_response`, `write` and `close` |

## Names

`python -m projecthub shells names --index` (PyPI) and `--crates`, and <https://pypi.org/pypi/wsgikit/json>,
2026-12-25. Results are in `../ROADMAP.md`, P1. GitHub was not checked.
