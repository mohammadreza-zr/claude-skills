# Clean code

The single home of the clean-code rules for the user's projects. Other skills
link here instead of restating them. The project's own rules win where they
differ.

## Contents
- Names
- Functions
- Values
- Errors
- Async (Node)
- Structure
- Comments
- Tests

## Names

- A name says what a thing is or does in domain words: `pending_balance`,
  `cancelUnpaidOrders()`, `isAuctionClosed`. No abbreviations except
  universal ones (`id`, `url`), no `data`, `info`, `item`, `tmp`, `obj`,
  `handleStuff`, single letters outside tiny lambdas.
- Booleans read as questions: `is_verified`, `has_discount`, `canShip`.
- Functions are verbs, values are nouns, collections are plural.
- One concept, one word across the codebase (`store` everywhere, not
  `store`/`shop`/`vendor`).
- Constants are `UPPER_SNAKE` (`MAX_UPLOAD_SIZE_MB`); a list of allowed values
  is one exported constant the validator and the schema both use.

## Functions

- One responsibility per function; if its description needs "and", split it.
- Keep functions short (about 30 lines); extract named steps. Hard limit: 150
  lines.
- Return early instead of nesting; at most two levels of indentation in logic.

  ```js
  if (!order) return res.status(404).send({ message: 'order not found' });
  if (order.status !== 'pending') return res.status(409).send({ message: 'order is not pending' });
  ```

- At most three parameters; beyond that pass one object.
- No boolean flag parameters that switch behaviour; write two functions.
- Pure where possible: inputs in, output out, no hidden reads of globals.
- Derive conditions into named constants before using them
  (`const isExpired = order.expires_at < now;`).

## Values

- No magic numbers or strings: limits, fees, durations, status strings, route
  paths and keys are named constants with one home.
- No duplicated literals across files; the second copy moves to the shared
  constant.
- `null` means "no value"; don't overload `0`, `''` or `false` for it.
- Money, time and ids use the project's dedicated types/helpers, never ad hoc
  math repeated in several places.

## Errors

- Validate input once, at the edge (the request handler or the script's entry);
  trust it inside.
- Never swallow an exception silently: handle it, translate it, or let it
  propagate. A deliberate swallow says why and still logs.
- Don't return `null` to mean "error"; throw, or return an explicit
  `{ error }` the caller must check.
- Answer clients with a stable shape and an honest status code; never leak a
  stack trace or internal message.

## Async (Node)

- `await` every promise whose result or failure matters. A promise left
  un-awaited must come from a function that cannot reject, or its rejection
  becomes an unhandled rejection that can kill the process.
- Run independent work with `Promise.all`; dependent work in sequence.
- Never wait with a fixed sleep for something to finish; wait for the thing
  itself.
- Long-running work belongs in a job or scheduler, not a detached promise in
  a request handler.

## Structure

- Files stay under 300 lines of code; split by responsibility, not by line
  count.
- Modules expose a small public surface; internals stay private.
- No dead code: unused exports, unreachable branches, commented-out code,
  flags that are always on, files nothing imports.
- No speculative abstraction: build for the cases that exist; extract on the
  second real occurrence.
- Consistency beats preference: follow the pattern the codebase already uses
  for the same kind of thing.

## Comments

Whether comments are allowed at all is the project's call (the
`one-source-of-truth` skill bans them). Where they are allowed:

- A comment says *why* — a constraint, a trade-off, a non-obvious decision —
  never *what* the next line does.
- If code needs a comment to be understood, first try a better name or a
  smaller function.
- No commented-out code, section banners, change narratives ("changed X to
  Y"), or JSDoc that only restates a signature. A known follow-up uses the
  project's marker (for example `@todo`).

## Tests

- Business rules get unit tests with explicit inputs: `describe` per
  function, `it('does X when Y')`.
- Endpoints get integration tests through the real HTTP layer: access rules,
  validation, happy path, not-found.
- Assert on outcomes (response, stored rows), not on implementation details.
- Stub only what leaves the process (SMS, payment gateways, third-party
  APIs); use the real database (in-memory if needed) and the real code.
- Cover what carries risk; don't chase coverage numbers.
