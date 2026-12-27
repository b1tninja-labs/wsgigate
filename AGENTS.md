# Instructions for coding agents

**Plan only. No code, no `pyproject.toml`, no runnable command in this directory.** The name is `wsgigate`, chosen by
the owner on 2026-12-26 (`ROADMAP.md`, P1); the directory was `wsgikit` before that, a name taken on PyPI. The project is Tier 4, Wave 5 in
`D:\code\PORTFOLIO.md` (P9, 2026-12-27). Do not scaffold a package until the owner says to start it and the gateway's wire format is frozen (`../webappkit/ROADMAP.md`, K7). That format does not
exist yet, so this project is blocked.

`PLAN.md` holds the design and the obligations table, `docs/sources.md` what was read, `ROADMAP.md` the owner
decisions as prose (P1 to P9 settled; three points inside them are still open and listed there). Do not add an `Id`/`Status` table to `ROADMAP.md`: the planning tools would read it as the
matrix.

- Hosting a WSGI application is **optional**: nothing in `mxweb` or in the web application kit depends on it. The
  render peer (Jinja2, the kit's K9) is different: an application that renders templates depends on it. Either way,
  handlers are written in Rust first: no document here presents Python as the recommended way to write an
  application, and Python is always a process away.
- Never state a PEP or RFC section or normative wording from memory: read it through `primarysource` (the `pep`
  collection has PEP 3333) and record it in `docs/sources.md`.
- At run time: the standard library, the kit's binding wheel (the gateway codec, built in the kit's `py/` crate), and
  for the render peer Jinja2 and MarkupSafe, pinned. No embedded interpreter and no Rust in this repository.
- The trusted context reaches the application under this gateway's own `environ` keys, never as an `HTTP_` variable,
  and no `HTTP_` variable is ever read to build it.
- The gateway protocol is defined by the kit. Do not extend or reinterpret it here; a need is an ask for the kit's
  own session.
- Python 3.12 or newer, `from __future__ import annotations`, and the other rules of `D:\code\AGENTS.md`. Never run a
  formatter or linter from `D:\code`. Stage named paths. Commit with the git-config identity and no AI trailer.
