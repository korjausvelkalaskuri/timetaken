# CLAUDE.md

Dormant repo, untouched since 2022: standalone C command-line timing utility. Sibling repos live in the same parent folder.

- Ad generation now runs inside the `.app` cluster (`../reportgen/main.py ad`, currently broken on purpose), so this repo is probably the superseded original. No handoff doc covers it.
- Org-level context: `../kvl-handoff/README.md` (read its "When to read what" table on demand) and `../CLAUDE.md`.
- If code and a handoff document disagree, the code is right; fix the document.
- Never copy secret values into this repo; the handoff docs hold only placeholders.

## Where documentation goes

New prose documentation and agent notes go in `../kvl-handoff/`, **not in this repo** (a hook, `../kvl-handoff/workspace/hooks/`, blocks Claude from creating new `.md`/`.rst` files here). Allowed here: `README.md`, `CLAUDE.md`, `AGENTS.md`, `docs/math/*`, tests, and edits to docs that already exist. Leave at most a one-line pointer in this file. If the hook does not run (no sibling `kvl-handoff/`), follow the rule anyway.
