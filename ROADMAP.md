# wsgigate roadmap: owner decisions, as prose

The obligation matrix is the table in [PLAN.md](PLAN.md). This file adds no rows.

## State

Plan only, written 2026-12-25. Tier 4, Wave 5 since 2026-12-27, with a public GitHub repository,
`b1tninja-labs/wsgigate`, created that day (P9). No `pyproject.toml`, no `projecthub`
registry entry, no issue or board item: each needs the owner's word.

**Blocked.** The gateway's wire format is row `gw.frame` of the web application kit (`../webappkit/PLAN.md`), which
is itself a plan. Nothing here starts before that row is closed and the kit's Python binding exists (`py.binding`; P2 below). Nothing in `mxweb` waits for this project.

## Owner decisions

**Under review since 2026-12-28.** The owner did not like the child-process design and asked for more research. Until
the owner chooses among the designs in `../webappkit/docs/python-hosting.md`, treat P2 and P7 as unsettled, and
with them what this project is: an adapter behind the kit's edge, or a prefork WSGI server built on the kit's
Rust code through bindings. Nothing below was rewritten.

P1 and P2 were settled one at a time. On 2026-12-27 the owner said "go with your recommendations for the rest",
which settles P3 to P9 as each was recommended below. Three things inside them had no recommendation and stay open:
whether `REMOTE_USER` is set (P6), which framework the tests use (P8), and the `projecthub` registry entry (P9;
the tier, wave and GitHub repository were settled later that day).

- **P1, the name. Settled 2026-12-26: `wsgigate`**, as the distribution and import name. The owner chose it; the
  directory was renamed from `D:\code\wsgikit` the same day. What was checked, on 2026-12-25: `wsgikit` is free on
  crates.io and **taken on PyPI** (`wsgikit` 0.2.7, "Python tools for WSGI applications", last uploaded 2012-10-31).
  PEP 541 section 5.3 allows an abandoned name to be transferred only when, among other things, the candidate shows
  "why a fork under a different name is not an acceptable workaround", and never against a reachable owner, so a
  transfer was not to be expected. `wsgigate` was free on PyPI and crates.io that day, as were `wsgibridge`,
  `gatewsgi`, `wsgilink`, `wsgigatekit` and `wsgihostkit`. Free is not reserved: nothing is registered on PyPI, and
  registering it needs the owner's word. `mxweb`'s documents still say `wsgikit` (W17); that is for `mxweb`'s own
  session.

- **P2, how Python is connected. Settled 2026-12-26: a separate Python process, with the binding.** The owner's
  words: "go with the binding for P2". Python keeps its own process and socket behind the gateway, and its gateway
  end is the kit's Rust codec through a PyO3 binding (`../webappkit/PLAN.md`, row `py.binding`), not an adapter
  written again on the standard library. One codec, one set of vectors; the cost is a wheel per platform. Still
  excluded: embedding the interpreter in the edge, or running the Rust HTTP server inside the Python process, because
  either removes the process boundary. The first version of this plan recommended a standard-library codec and ruled
  the binding out; that was written without `isotpkit`'s and `fakeprint-python`'s precedent in view.

- **P3, ASGI. Settled 2026-12-27, as recommended:** not in the first version, with the gateway kept able to carry it (`PLAN.md`, "ASGI").
  Set aside: plan both from the start, which makes the adapter an asyncio program and the name wrong.

- **P4, Python version and dependencies. Settled 2026-12-27, as recommended:** Python 3.12 or newer, as the workspace requires. At run time:
  the kit's binding wheel, and for the render peer Jinja2 and MarkupSafe, pinned; nothing else. The WSGI runner
  itself needs only the binding and the standard library. `wsgiref.types` (3.11) gives the type names and `wsgiref.validate` the checks.

- **P5, cookies for the hosted application. Settled 2026-12-27, as recommended, together with K6.** The edge forwards no `Cookie` (`../webappkit/ROADMAP.md`, K6), so an
  application's own login and cookie session do not work. That is kept; the application reads the account
  from the context. Set aside: per mounted application, a list of cookie names the edge passes through and lets
  the application set, never one with the `__Host-` prefix and never on an origin that also has the edge's session.
  This is the same decision as K6 and was taken once.

- **P6, how the context appears in `environ`. Settled 2026-12-27, as recommended:** keys with the gateway's own prefix, as PEP 3333 section
  5.1 asks of server-defined variables (lower case, a prefix unique to the gateway), one key per context field, and
  no `HTTP_` variable. Still open within it: whether to also set CGI's `REMOTE_USER` to the account, which existing
  frameworks understand. RFC 3875 section 4.1.11 was read on 2026-12-27: the variable is the user identification the
  client supplied for HTTP authentication, which is not what the edge's session is. Recommended now: not set by
  default, and `AUTH_TYPE` left empty; a deployer who wants it for one mounted application can name it as a
  configuration pair (PEP 3333 section 6.2). It stays unset until the owner says otherwise.

- **P7, workers. Reopened 2026-12-28.** The kit's K11 was settled that day as a child process over its pipes, which
  carries one request at a time, so the workers are now the edge's children, each one process with one thread,
  and the pool belongs to the kit (`../webappkit/PLAN.md`, row `gw.child`). What is left of P7 for the owner:
  whether a threaded mode over a socket is still wanted for an application that is expensive to load in every
  child. Recommended: no, not in the first version. The text settled on 2026-12-27, kept for the record: a bounded pool of threads in one process, one gateway connection per worker, with a
  one-thread setting (PEP 3333 section 5.8 says a server should offer one). Several processes are the service
  manager's to start, each with its own socket; the kit's pool spreads requests across them.

- **P8, a third-party framework in the tests. Settled 2026-12-27, as recommended: yes.** M5 runs one real framework's sample application behind the edge.
  That is a development dependency from PyPI in a portfolio that prefers none. It is for the tests only,
  pinned, and never imported by the package. Set aside: stop at M4 and leave frameworks to users. Which framework is
  still the owner's choice; none was recommended.

- **P9, sequencing, and where it lives. Settled 2026-12-27, as recommended: after the kit's M3, as its own Python
  repository.** `mxweb/ROADMAP.md` W17 asks when this starts. The kit's own crate then contains no Python and has no
  Python step in its build; the binding crate (`py/`, P2) is built in the kit's repository and this one installs its
  wheel. Set aside: a directory in the kit's repository, which puts a second language and toolchain in a Rust
  workspace. Later that day the owner said "sequence both projects and create the github
  repos": `PORTFOLIO.md` places this at Tier 4, Wave 5, after `webappkit` (my pick, open to ratification), and the
  repository is `b1tninja-labs/wsgigate`, created private and made public the same day at the owner's word. Still open: a `projecthub` registry entry, which was
  not asked. Sequencing is not a start, and the name is not registered on PyPI.

## Follow-ups that are not decisions

- Asks of the kit, from the 2026-12-27 readings (`docs/sources.md`): the gateway's head frame carries the client
  address, the server port, the protocol version and the decoded length of the content, because RFC 3875 requires
  `REMOTE_ADDR`, `SERVER_PORT`, `SERVER_PROTOCOL` and `CONTENT_LENGTH` and this process sees none of them. Behind
  the reverse proxy the first three each have two candidate values; which one is the kit's to say.
- Windows is a target: the owner said "Windows too" on 2026-12-28, and settled the kit's K11 the same day: this
  process is the edge's child and speaks over its standard input and output on every platform, so it needs no
  socket and Python's missing `AF_UNIX` on Windows *(web)* no longer matters here. To read before `run.socket`: how
  Python treats standard input and output as binary on Windows, and whether the binding takes those handles or
  Python passes it octets. The render peer's confinement on Windows was not read.
- Still not looked up: the sections of RFC 9110 and RFC 9112 that replace the nine places PEP 3333 cites RFC 2616.

- Read on 2026-12-27 (`docs/sources.md`): PEP 3333 section 6, and RFC 3875 sections 4.1.1, 4.1.5, 4.1.11, 4.1.13 and
  4.1.14. Still to read before `wsgi.environ`: the other variables of RFC 3875 section 4.1 (`CONTENT_LENGTH`,
  `CONTENT_TYPE`, `QUERY_STRING`, `REQUEST_METHOD`, `SERVER_PORT`, `SERVER_PROTOCOL`).
- Whether `wsgi.file_wrapper` is offered is not planned. PEP 3333 section 6.5 makes it optional, and the gateway
  has no file-descriptor passing, so the plain form (an iterable over `read()`) is all it could be.
- Confirm from Python's own documentation, not from memory: `socket.AF_UNIX` on Windows, and whether any standard
  module implements ASGI.
