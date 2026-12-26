# wsgikit roadmap: owner decisions, as prose

The obligation matrix is the table in [PLAN.md](PLAN.md). This file adds no rows.

## State

Plan only, written 2026-12-25. Untiered and unsequenced. No `pyproject.toml`, no GitHub repository, no `projecthub`
registry entry, no issue or board item: each needs the owner's word.

**Blocked.** The gateway's wire format is row `gw.frame` of the web application kit (`../webappkit/PLAN.md`), which
is itself a plan. Nothing here starts before that row is closed and the format is frozen (`../webappkit/ROADMAP.md`,
K7). Nothing in `mxweb` waits for this project.

## Owner decisions

Each has a recommendation; none is taken.

- **P1, the name.** `wsgikit` is free on crates.io and **taken on PyPI**: `wsgikit` 0.2.7, "Python tools for WSGI
  applications", last uploaded 2012-10-31 (checked 2026-12-25). PEP 541 section 5.3 allows an abandoned name to be
  transferred only when, among other things, the candidate shows "why a fork under a different name is not an
  acceptable workaround", and never against a reachable owner; a new project under another name is the plain
  workaround, so a transfer is not to be expected. Free on PyPI and crates.io that day: `wsgigate`, `wsgibridge`,
  `gatewsgi`, `wsgilink`, `wsgigatekit`, `wsgihostkit`, and `webappkit-wsgi` (PyPI) if the kit keeps that name.

  Recommended: `wsgigate` as the distribution and import name. It says what the thing is, and it does not promise a
  kit of WSGI tools, which this is not. Second: `<kit>-wsgi`, which ties it visibly to the kit and survives the kit
  gaining an ASGI sibling. Keeping `wsgikit` as the import name under another distribution name would collide with
  the 2012 package in any environment that has both. The directory stays `D:\code\wsgikit` until the owner chooses.

- **P2, how Python is connected.** Recommended: a separate Python process that speaks the gateway, with an adapter
  on the standard library (`PLAN.md`, "Three ways to connect Python"). Alternatives: embedding the interpreter in a
  Rust process, or a Python extension module around the Rust server; both need `unsafe` and third-party bindings and
  remove the process boundary the gateway exists to provide.

- **P3, ASGI.** Recommended: not in the first version, with the gateway kept able to carry it (`PLAN.md`, "ASGI").
  Alternative: plan both from the start, which makes the adapter an asyncio program and the name wrong.

- **P4, Python version and dependencies.** Recommended: Python 3.12 or newer, as the workspace requires, and the
  standard library only at run time. `wsgiref.types` (3.11) gives the type names and `wsgiref.validate` the checks.

- **P5, cookies for the hosted application.** The edge forwards no `Cookie` (`../webappkit/ROADMAP.md`, K6), so an
  application's own login and cookie session do not work. Recommended: keep that; the application reads the account
  from the context. Alternative: per mounted application, a list of cookie names the edge passes through and lets
  the application set, never one with the `__Host-` prefix and never on an origin that also has the edge's session.
  This is the same decision as K6 and should be taken once.

- **P6, how the context appears in `environ`.** Recommended: keys with the gateway's own prefix, as PEP 3333 section
  5.1 asks of server-defined variables (lower case, a prefix unique to the gateway), one key per context field, and
  no `HTTP_` variable. Open within it: whether to also set CGI's `REMOTE_USER` to the account, which existing
  frameworks understand; RFC 3875's definition of it was not read, so it is not recommended yet.

- **P7, workers.** Recommended: a bounded pool of threads in one process, one gateway connection per worker, with a
  one-thread setting (PEP 3333 section 5.8 says a server should offer one). Several processes are the service
  manager's to start, each with its own socket; the kit's pool spreads requests across them.

- **P8, a third-party framework in the tests.** M5 runs one real framework's sample application behind the edge.
  That is a development dependency from PyPI in a portfolio that prefers none. Recommended: yes, for the tests only,
  pinned, and never imported by the package; or stop at M4 and leave frameworks to users. Which framework is the
  owner's choice.

- **P9, sequencing, and where it lives.** `mxweb/ROADMAP.md` W17 asks when this starts. Recommended: after the kit's
  M3, as its own Python repository, so that the kit contains no Python and has no Python step in its build.
  Alternative: a directory in the kit's repository, which keeps the two codecs and the vectors in one commit but
  puts a second language and toolchain in a Rust workspace. Tier, wave, a `projecthub` registry entry and a GitHub
  repository are all unassigned.

## Follow-ups that are not decisions

- Read PEP 3333 section 6 (server extension APIs, `wsgi.file_wrapper`, URL reconstruction) before `wsgi.environ`.
- Read RFC 3875 sections 4.1.5 to 4.1.17 for the CGI variables' exact definitions (`SCRIPT_NAME`, `PATH_INFO`,
  `REMOTE_USER`, `SERVER_NAME`).
- Confirm from Python's own documentation, not from memory: `socket.AF_UNIX` on Windows, and whether any standard
  module implements ASGI.
