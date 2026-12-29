# Instructions for coding agents

**Plan only. No code, no `pyproject.toml`, no runnable command in this directory.** The name is `wsgigate`, chosen by
the owner on 2026-12-26 (`ROADMAP.md`, P1); the directory was `wsgikit` before that, a name taken on PyPI. The project is Tier 4, Wave 5 in
`D:\code\PORTFOLIO.md` (P9, 2026-12-27). Do not scaffold a package until the owner says to start it and the kit's Python binding exists (`../webappkit/PLAN.md`, `py.binding`). It does not
exist yet, so this project is blocked.

`PLAN.md` holds the design and the obligations table, `docs/sources.md` what was read, `ROADMAP.md` the owner
decisions as prose (P10 changed the design on 2026-12-28; P11 and P12 are open). Do not add an `Id`/`Status` table to `ROADMAP.md`: the planning tools would read it as the
matrix.

- This is a prefork WSGI server: a master, worker processes, and the kit's Rust code imported through its binding
  (`ROADMAP.md`, P10). It is not an adapter behind a Rust edge, and there is no render peer: the design of
  2026-12-25 to 2026-12-28 was withdrawn by the owner. Do not bring frames, pipes or a Rust front back.
- A project's application is Rust and its presentation is Python. The presentation reaches the application through
  that project's own binding and through nothing else.
- Failures are contained by processes. Do not propose threads, several interpreters or free-threaded Python as
  containment (`../webappkit/docs/python-hosting.md`).
- Never state a PEP or RFC section or normative wording from memory: read it through `primarysource` (the `pep`
  collection has PEP 3333) and record it in `docs/sources.md`.
- At run time: the standard library, the kit's binding wheel, and for pages Jinja2 and MarkupSafe, pinned. No HTTP
  is parsed in Python, and no Rust lives in this repository.
- The account reaches the application under this server's own `environ` keys, never as an `HTTP_` variable, and no
  `HTTP_` variable is ever read to build it. `Cookie` and `Authorization` never reach `environ`.
- What the binding exposes is decided in the kit. A need is an ask for the kit's own session.
- Python 3.12 or newer, `from __future__ import annotations`, and the other rules of `D:\code\AGENTS.md`. Never run a
  formatter or linter from `D:\code`. Stage named paths. Commit with the git-config identity and no AI trailer.
