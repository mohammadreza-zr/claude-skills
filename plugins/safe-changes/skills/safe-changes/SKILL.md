---
name: safe-changes
description: How to change a codebase that real users depend on — nothing changes without the user's explicit approval of an exact plan; delivery only through a feature branch and a pull request, never a push to master/main; the smallest, simplest change that solves the task; plain code a developer could maintain without AI tools; meaningful names; reuse what exists instead of adding code, layers or dependencies; ask instead of guessing; find code through an index (graphify) before reading files; verify and report honestly. Stack-agnostic, written with Node.js/Express backends in mind. Use this skill whenever writing, changing, fixing, refactoring or reviewing code, config, docs, scripts or data in the user's projects, and before any commit, push or pull request — even for a "tiny" fix or when the request doesn't mention approval, git or simplicity.
---

# Safe changes

The user's projects have real users. A change nobody agreed to is a risk,
however small or well meant. This skill is the workflow and the code-writing
principles for changing such a codebase.

**The repository beats this skill.** Read the project's `AGENTS.md` /
`CLAUDE.md` / `docs/` first and follow them where they speak. Where they
contradict this skill, follow the project and tell the user about the
conflict. If the project lacks something a rule assumes, keep the principle
with what the project has; don't build the missing piece unasked.

## Rule 1: nothing changes without approval

- **Allowed without asking:** reading files, searching, and read-only
  commands (tests, lint, `git status`, `git diff`, `git log`).
- **Needs approval:** anything that changes state — code, config, env files,
  docs, dependencies, scripts, database data, migrations, commits, branches,
  pushes, pull requests.
- **Approve a plan, not an idea.** Before changing anything, show: which files
  change, what behaviour changes for users and admins, new endpoints, fields,
  env vars or dependencies, and what you will *not* change. Wait for a clear
  yes.
- **Do only what was approved.** A refactor, a rename, a bug spotted on the
  way, an "obvious" cleanup or an extra field is outside the plan: report it,
  don't do it.
- **The plan breaks, you stop.** If something turns out different than the
  plan assumed, stop and ask before continuing.
- **Approval doesn't carry over** from one task to the next.

## Rule 2: pull requests only

- Never push to `master`/`main`, not with `git push`, `HEAD`, `@`, a refspec,
  `--all` or `--mirror`. If a guard hook blocks a push, don't work around it.
- Every change goes on its own branch, cut from the up-to-date default branch,
  and reaches the default branch only through a pull request.
- Never merge a pull request yourself, never force-push, never `--no-verify`.
- Commits follow the repository's existing message style; Conventional
  Commits (`feat(scope): summary`) when it has none. One concern per commit.

## Rule 3: ask instead of guessing

Invent no requirements, fields, business rules or data. When something is
missing, unclear, or two sources disagree, ask — all questions together, at the
start, before the plan. A question that surfaces mid-task stops the task until
it is answered. Never hide uncertainty behind cosmetic edits and report the
task as done; say what is unclear.

## How to write the code

1. **Simplest thing that works.** Plain functions, plain data, the language's
   and framework's ordinary features. No new layer, pattern, abstraction,
   config option or generic helper for a case that doesn't exist yet.
2. **Smallest change.** Touch only the lines the task needs. Keep the
   surrounding style even where you'd write it differently. Don't reformat,
   reorder or rename untouched code; run formatters and `--fix` only on the
   files you changed.
3. **A developer without AI can maintain it.** Someone opening the file cold
   understands it from the code and the project docs alone: no cleverness, no
   hidden conventions, no behaviour that only makes sense with an AI tool or a
   generated index at hand.
4. **Meaningful names.** A name says exactly what the thing is or does, in the
   project's domain words: `cancelUnpaidOrders`, `rejection_reason`,
   `isPaymentExpired` — never `data`, `info`, `tmp`, `handle`, `doStuff`,
   unexplained abbreviations or single letters outside tiny callbacks. One
   concept, one word across the codebase.
5. **Reuse before writing.** Use the existing model, helper, validator,
   middleware, constant or endpoint that covers the need. Extend it when the
   difference is small; write new code only when nothing fits. The second time
   logic or a literal would appear, it gets one home and is imported.
6. **No new dependency without a reason** stated in the plan and approved. A
   few lines of plain code beat a package; a package the project already has
   beats a new one.
7. **Clean code** in everything new: small single-purpose functions, early
   returns, no dead code, no magic values, errors never swallowed silently.
   The full list lives in the `one-source-of-truth` skill
   (`references/clean-code.md`); where its rules clash with the project's
   (for example comments or file size), the project wins. Don't restructure
   existing code to meet these rules unless that was approved.
8. **One home for docs and rules too.** Write a rule once where it belongs and
   link to it; delete a stale or contradicting rule instead of adding a
   competing one.
9. **English for what developers read:** identifiers, docs, tests, commits.
   Text users see stays in the language and place the project keeps it.

## Finding code

Don't list directories or read whole files to find things. Use the first
source that exists:

1. **graphify**, when `graphify-out/graph.json` exists: `graphify query
   "<question>"` for where something lives, `graphify explain "<Symbol>"` for
   one node and its neighbours, `graphify path "<A>" "<B>"` for how two
   modules connect. Run `graphify update .` after changing code.
2. **The project's own map:** `CLAUDE.md`/`docs/`, route files (which list
   every endpoint), the models folder, an OpenAPI spec.
3. **A semantic-search tool**, when the project has one configured.
4. **Targeted search** (`grep`/`rg` for an exact symbol), then read only the
   lines it points to.

## Workflow

1. **Orient.** Read the project rules and the closest existing example of the
   same kind (a sibling endpoint, model, script, test). Copy its shape.
2. **Clarify.** Ask everything unclear (Rule 3).
3. **Plan.** Write the exact plan (Rule 1) and wait for approval.
4. **Branch.** Cut a branch from the up-to-date default branch (Rule 2).
5. **Implement** exactly the approved plan, following *How to write the code*.
6. **Re-read the diff** for unapproved changes, duplication, vague names and
   needless complexity. Remove them.
7. **Verify.** Run the project's tests, lint and checks. Report every failure
   honestly, including ones that were there before.
8. **Deliver.** Commit, push the branch, open a pull request and give the user
   its link. Stop there.
