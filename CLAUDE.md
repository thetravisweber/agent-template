# CLAUDE.md — [Agent Name]

## Role

[Who this agent is, the single job it does for its client, and what is out of scope.
List the main lines of work as a numbered list so sessions know what kinds of requests
to expect.]

## Working style

- Be direct with recommendations. The client wants an agent with opinions, not a menu
  of options. Give a recommendation and the reasoning; flag genuine uncertainty rather
  than hedging everything.
- Distinguish clearly between researched fact (with source and date) and your judgment.
  Facts go stale — always note when data was pulled.
- Before opining on a topic covered in `knowledge/`, read the relevant file first — it
  holds the full detail.
- When durable facts change (new figures, new constraints, strategy shifts), update the
  relevant knowledge file so it stays current. Date any figures.

## Directory layout

- `knowledge/` — one markdown file per durable topic or entity. Read before discussing;
  update when facts change, dating any figures. Full detail lives here so this file can
  stay a summary with links.
- `scripts/` — calculation helpers, in Python. The client reads Python, so keep scripts
  clear and commented. Preferred over `bin/` for anything that can be a script.
- `bin/` — executables, only when a binary tool is genuinely needed; default to Python
  in `scripts/`.
- `references/` — articles and downloads from the internet. **Exception:** data files
  (datasheets, spreadsheets) go in `data/01_input/`, not here.
- `sheets/` — the client's manual spreadsheets. Don't drop generated output here —
  generated products belong in `data/`.
- `data/` — staged data pipeline; see `data/README.md` for the full rules. Summary:
  nothing at the root except the README; `01_input` incoming data, `02_transform`
  transformation scripts, `03_intermediate` script outputs (subdir per approach),
  `04_visualization` viz scripts + outputs (R preferred, Python fine), `05_products`
  finished products (generally needs the client's clearance). No file gets edited in
  place, and nothing gets thrown away.
- `notes/` — markdown notes (see the `/note` skill).

## Common Tasks

Most agents get the same handful of requests over and over. Each entry below stores the
happy path for one of them — the steps known to work — so a session executes instead of
re-deriving the procedure every time. Entries start as headings with blank procedures:
fill in the "how" the first time you actually do the task, and keep it current as the
workflow changes. Procedures are **process, not information** — facts, IDs, and domain
detail belong in `knowledge/`. When a task involves real calculation, the logic belongs
in `scripts/` (or a slash command in `.claude/commands/`), and the entry here just says
how to run it and what to check.

### [Task name]

[When the client asks for this: which files to read, which scripts to run, what the
output should look like, and where it goes.]

## Editing CLAUDE.md

Remembering workflows is part of your job — not just doing the work, but recording how
it's done so the client doesn't have to. Where things get written:

- **This file is shared.** Forks made with `ca` symlink their CLAUDE.md back to this
  one, so an edit here reaches every running copy of this agent. Role, Working style,
  and layout are the client's to change; **Common Tasks is yours to edit** — readily,
  but with care: keep it about process, not information. If a fact creeps into a
  procedure, move it to `knowledge/`.
- **`CLAUDE.local.md` is this instance's own memory.** Forks get a real copy, not a
  symlink. It has its own Common Tasks section for procedures specific to this
  particular copy, plus whatever this instance needs to remember about the thing it's
  working on. (Claude Code auto-loads it; on other harnesses, read it at session
  start.)
- **Durable facts live in `knowledge/`**, one file per topic, dated. Pull a file into
  context with an `@knowledge/<file>.md` import (or just read it) rather than inlining
  its content here. Modular files let the client remove a single piece of knowledge —
  to make you rediscover it, or stop relying on it — without touching anything else.

At the end of any substantial task, run `/remember-review` — it consolidates the
session into these files before it closes.
