---
name: node-conventions
description: The user's rules for writing Node.js backend code (Express, scripts, workers) — clean code; everything in its simplest form; the smallest change that solves the task; plain code a developer could maintain without AI tools; no needless complexity, layers or dependencies; meaningful, exact names; reuse what exists instead of duplicating; one-way layering (routes → controllers → services → models) with thin controllers and pure business logic; ask instead of guessing; find code through graphify before reading files; and a workflow where nothing changes without the user's explicit approval and delivery is only through a pull request, never a push to master/main. Use this skill whenever writing, changing, fixing, refactoring or reviewing JavaScript/Node code, config, scripts or docs in the user's projects, and before any commit, push or pull request — even for a "tiny" fix or when the request doesn't mention conventions, approval or git.
---

# Node conventions

How the user's Node.js code is written and changed. Code written with this
skill should be clean, plain and look as if the rest of the repository wrote it.

**The repository beats this skill.** Read the project's `AGENTS.md` /
`CLAUDE.md` / `docs/` first and follow them where they speak. Where they
contradict this skill, follow the project and tell the user about the
conflict. If the project lacks something a rule assumes, keep the principle
with what the project has; don't build the missing piece unasked.

## Principles

### 1. Clean code

Small single-purpose functions, early returns, no dead code, no magic values,
no swallowed errors. The full rules — names, functions, values, errors, async,
structure, comments, tests — are in `references/clean-code.md`. Apply them to
everything you write; don't restructure existing code to meet them unless that
was approved.

### 2. Simplest thing that works

Plain functions, plain objects, the language's and framework's ordinary
features. No class, factory, registry, event bus or generic helper where a
function does the job.

```js
// no
class DiscountCalculatorFactory { create(type) { /* … */ } }

// yes
const applyPercentDiscount = (price, percent) => price * (1 - percent / 100);
```

### 3. Smallest change

Touch only the lines the task needs. Keep the surrounding style even where you
would write it differently. Don't reformat, reorder or rename untouched code;
run formatters and `eslint --fix` only on the files you changed. A reviewer
should see the task in the diff and nothing else.

### 4. A developer without AI can maintain it

Someone opening the file cold understands it from the code and the project
docs alone: no cleverness, no hidden conventions, no behaviour that only makes
sense with an AI tool or a generated index at hand. Prefer the obvious version
over the short one.

```js
// no
const ok = !!(u?.r?.includes?.('a') && +u.s);

// yes
const isActiveAdmin = user.roles.includes('admin') && user.is_active;
```

### 5. No needless complexity

No new layer, pattern, config option, env var or abstraction for a case that
doesn't exist yet. No new dependency unless the plan states why and the user
approved it: a few lines of plain code beat a package, and a package the
project already has beats a new one. Extract on the second real occurrence,
not in anticipation.

### 6. Meaningful, exact names

A name says exactly what the thing is or does, in the project's domain words.

```js
// no
const data = await getData(id);
const flag = list.length > 0;

// yes
const unpaidOrders = await findUnpaidOrders(userId);
const hasUnpaidOrders = unpaidOrders.length > 0;
```

Never `data`, `info`, `item`, `tmp`, `obj`, `handle`, `doStuff`, unexplained
abbreviations or single letters outside tiny callbacks. One concept, one word
across the codebase. Details: `references/clean-code.md` → Names.

### 7. Reuse before writing — one home for everything

Before writing, find the model, helper, validator, middleware, constant or
endpoint that already covers the need (*Finding code*) and use it. Extend it
when the difference is small; write new code only when nothing fits. The
second time logic, a constant or a literal would appear, it gets one home and
is imported. The same holds for docs and rules: write a rule once where it
belongs and link to it; delete a stale or contradicting rule instead of adding
a competing one.

### 8. Ask instead of guessing

Invent no requirements, fields, business rules or data. When something is
missing, unclear, or two sources disagree, ask — all questions together, at
the start, before the plan. A question that surfaces mid-task stops the task
until it is answered. Never hide uncertainty behind cosmetic edits and report
the task as done; say what is unclear.

### 9. English for what developers read

Identifiers, docs, tests and commits are English, whatever language the user
writes in. Text end users see stays in the language and place the project
keeps it.

## Architecture

- **Dependencies flow one way:** `routes → controllers → services → models`.
  A model never imports a controller; a shared helper never imports a domain
  module. Reverse imports create cycles that break silently.
- **Routes and controllers stay thin:** a route wires middleware to a handler;
  a handler validates input, calls the logic, serializes the result. Business
  rules don't live in handlers.
- **Business rules are pure functions** (input in, result out, no DB or
  network) with their own unit tests. Side effects — DB writes, HTTP calls,
  messages — sit at the edges and call into them.
- **Shared code must be domain-free.** Being used twice is not enough; it
  belongs in a shared `utils`/`lib` only if it belongs to no particular
  business domain. Premature sharing is as harmful as duplication.

## Finding code

Don't list directories or read whole files to find things. Use the first
source that exists:

1. **graphify**, when `graphify-out/graph.json` exists:
   - `graphify query "<question>"` returns the relevant nodes with file, line
     and community. Narrow the question or raise `--budget` when the output
     says it was truncated.
   - `graphify explain "<Symbol>"` shows one node and its neighbours.
   - `graphify path "<A>" "<B>"` shows how two modules connect, for example to
     check a layering violation.
   - `graphify-out/wiki/index.md` is for browsing by area; `GRAPH_REPORT.md`
     only for an architecture-wide review.
   - After changing code, run `graphify update .` so the next lookup is
     current.
2. **The project's own indexes:** `CLAUDE.md`/`docs/`, route files (they list
   every endpoint), the models folder, an OpenAPI spec, module `index` files.
3. **A RAG or semantic-search tool**, when the project has one configured and
   the question is conceptual rather than a symbol name.
4. **Targeted search** (`grep`/`rg` for an exact symbol or string), only after
   the index has narrowed the area. Then read the specific range, not the
   whole file.

If none of 1–3 exists and the task spans much of the codebase, suggest setting
up graphify (`/graphify`) instead of scanning everything.

## Workflow

The user's projects have real users. A change nobody agreed to is a risk,
however small or well meant.

1. **Orient.** Read the project rules and the closest existing example of the
   same kind (a sibling endpoint, model, script, test). Copy its shape.
2. **Clarify.** Ask everything unclear (Principle 8).
3. **Plan and get approval.** Reading, searching and read-only commands
   (tests, lint, `git status`/`diff`/`log`) need no approval. Anything that
   changes state does — code, config, env files, docs, dependencies, scripts,
   database data, migrations, commits, branches, pushes, pull requests. Show
   which files change, what behaviour changes for users and admins, new
   endpoints/fields/env vars/dependencies, and what you will *not* change.
   Wait for a clear yes. Approval doesn't carry over to the next task.
4. **Branch.** Cut a branch from the up-to-date default branch.
5. **Implement exactly the approved plan.** A refactor, a rename, a bug
   spotted on the way or an "obvious" cleanup is outside it: report it, don't
   do it. If the plan turns out wrong, stop and ask before continuing.
6. **Re-read the diff** for unapproved changes, duplication, vague names and
   needless complexity. Remove them.
7. **Verify.** Run the project's tests, lint and checks. Report every failure
   honestly, including ones that were there before.
8. **Deliver through a pull request only.** Commit in the repository's
   message style (Conventional Commits `type(scope): summary` when it has
   none; one concern per commit), push the branch, open a pull request and
   give the user its link. Never push to `master`/`main` — not with `HEAD`,
   `@`, a refspec, `--all` or `--mirror`; never merge the pull request
   yourself, force-push or use `--no-verify`. If a guard hook blocks a push,
   don't work around it.

## Reference index

| Need | File |
|---|---|
| Names, functions, values, errors, async, structure, comments, tests | `references/clean-code.md` |
