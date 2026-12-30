---
name: design-pass
description: "Run repeated design passes over a branch, directory or set of modules until they stop finding anything: overbuilt code, duplicated behavior, leaky or unenforced boundaries, blurred ownership and implicit state machines. Keeps a ledger so later rounds don't re-argue settled findings. Use for 'design pass', 'is this overdone', 'check duplication and boundaries', or before closing out a feature branch."
---

# Design pass

Review a body of code for design cost, not bugs. Fix what the user authorizes, then pass again until a round finds nothing new.

Use [review](../review/SKILL.md) for a PR you did not write and [blast-radius](../blast-radius/SKILL.md) for safety. This skill asks whether the code is the right shape.

## Scope

The scope is what the user names: a branch, a directory or a list of modules. For a branch, review the whole tree its commits touched, from the merge base with its base branch, not just the last diff. Read the project's own boundary rules first (agent instructions, architecture docs, dependency checks) and judge against them.

Before the first round, build the ownership map. For each module in scope, write:

- **Owns:** one line, without "and", naming the decision, data or integration it is the only authority for. Persisted data counts: name the tables, files, keys or queues only it may write.
- **Public API:** the functions, types or endpoints other modules may call. Everything else is internal.
- **Depends on / used by:** found from imports and call sites, not from memory.
- **Enforced by:** the check that fails when another module breaks this boundary, such as a dependency declaration, layer test, import linter, visibility rule or package-private access. Write `none` when nothing fails.

If you cannot fill a line, that is the first finding. Compare the observed dependencies with the project's declared rules; every difference is a finding, whichever side is wrong.

## Ledger

Keep findings in `.design-pass.md` at the repository root, or in a tracker issue if the user names one. Do not commit the file unless the user asks. Each entry has an id, a check, `file:line`, the finding, and a status: `open`, `fixed`, `intentional` or `rejected`. `intentional` and `rejected` need a one-line reason.

Read the ledger before each round. Do not raise a finding again if it is marked `intentional` or `rejected`, unless the code it cites has changed. Before a fix moves something, check whether an earlier `fixed` entry moved it already. Moving the same thing twice means the first owner was wrong: decide the final owner before moving it again.

## Checks

Run all six each round. Every finding cites real callers, found by search, not a guess.

1. **Overbuilt.** Apply [minimize reader load](../review/references/minimize-reader-load.md). Flag layers with one caller, interfaces with one implementation, pass-through wrappers, options and config nobody sets, generic code with one use, state that could be derived, dead branches, production code only tests call, and features nobody uses any more.
2. **Duplication.** Flag two implementations of the same behavior. Compare inputs, outputs, errors, side effects and permissions before calling them the same. Code that looks alike but changes for different reasons stays separate. Code that differs in shape but means the same thing does not. Name the one owner the behavior should live in. Look hardest for hand-kept parallel lists: names, kinds, permissions, routes, settings or secrets written out in more than one place. Generate the copies from one table, or add a test that fails when they drift. Flag strings repeated where a type or constant belongs.
3. **Boundaries.** For each module boundary, flag a dependency the map or the project's rules do not allow, a dependency pointing the wrong way, and any boundary whose `Enforced by` is `none`. Then flag a caller reaching into internals, a type that leaks the implementation, an interface wider than its callers use, arguments threaded through layers that ignore them, return shapes callers immediately reshape, and callers that build or reach around the owner, such as a command that skips the check its API makes. Prefer interfaces that hide a decision.
4. **Ownership.** Flag data, a decision, a permission check or an external integration with no owner or with more than one. Flag writes to another module's data, even through a shared repository, ORM or query helper, and reads that depend on its private schema rather than its API. Flag a module that needs another's private knowledge to work, cyclic or upward dependencies, a module whose one line from the scope step needs "and", and files named by size or leftovers rather than what they own, such as `more.go` or `misc.ts`. A large file that keeps regrowing points to a missing owner, not just a missing split. When a new way to do something exists, apply [migrate callers, then delete legacy APIs](../review/references/migrate-callers-then-delete-legacy-apis.md).

5. **State machines.** Explore lifecycles hidden in combinations of flags, nullable fields, status strings, call ordering and callbacks. Trace real readers and writers, including jobs and persisted state, to identify reachable states, events, guards, transitions and side effects. Make the machine explicit with a compact state/transition table tied to code; distinguish observed behavior from intended rules and record uncertainty. Flag impossible combinations the representation permits, scattered transition decisions and ordering assumptions callers must remember. Where fixes are authorized, give transitions one clear owner and represent valid states directly, using the smallest suitable type, transition function or table. Preserve independent state dimensions rather than combining them into an oversized enum. Preserve existing transaction, retry, concurrency and recovery semantics; use an existing state model or verification skill when applicable, and check allowed and rejected transitions and relevant invariants. A diagram alone does not fix scattered transition logic, and a small lifecycle does not need a state-machine framework.

6. **Tests.** Test through the outside, never the inside. Test everything end to end, black-box, as far as practical: drive the real entry point (HTTP, CLI, UI, queue) against real dependencies where you can. For behavior an end-to-end test can't reach cheaply, write an integration test at a sub-package's public boundary, black-box (for example a Go `package foo_test`, or a test that imports only what the package exports). Write no unit tests of internal functions, private helpers or call order. Flag unit tests, tests that import internals, tests placed outside the project's e2e or integration folders, and behavior no outer test would catch breaking. Apply [test behavior, not implementation](../review/references/test-behavior-not-implementation.md) to each test that stays. Where fixes are authorized, replace unit tests with the outermost test that catches the same failure, delete the rest, and add or extend a layout check that fails when a test lands in the wrong place or imports internals, so the next round doesn't find it again.

Fix a boundary finding by moving the code to its owner or giving the owner the API the caller needs. Do not fix it by exporting internals, widening an allowlist, adding an exception to the dependency rules or moving the caller into the owner's namespace so the check stops seeing it. An exception that must stay goes in the ledger as `intentional` with the reason and the condition for removing it, and in the rule file with the same reason where that format allows.

Keep deliberate boundaries that protect authorization, validation, transactions, recovery or parts that change on different schedules. Fewer lines is not proof of a better design. Splitting a package that changes as one unit adds ceremony, not clarity.

## Round

1. Run the checks on the scope and add new findings to the ledger.
2. Rank them: ownership and interface findings first, since fixing them often removes duplication and layers further down.
3. Unless the user asked only for a review, fix the open findings, smallest change first. Move callers and delete the old path in the same change. A design fix changes no behavior; if one must, split it out and say so. Every boundary or ownership fix ends with a mechanical check that fails if the violation returns: extend the project's existing dependency or layer tool rather than adding a second one, and prove the check by making it fail once on the old code or a deliberate violation. Prose in a doc or a review comment is not enforcement. Update the ownership map. Do not add a new abstraction to remove a few repeated lines.
4. Run the project's checks for what changed. A fix that breaks a test is not done.
5. Mark each finding `fixed`, or `intentional` or `rejected` with the reason.

Start the next round from step 1 on the changed code and its callers.

## Stop

Stop when a round adds no new finding above the user's bar, or after three rounds. Report what is still open rather than starting a fourth. List anything you chose not to change as "Not now" with the reason, so the next pass starts from it. A round with no findings is a valid result.

## Report

Write it through [unslop](../unslop/SKILL.md) and keep it short.

- **Scope:** branch and base SHAs, or the paths.
- **Owners:** the ownership map, updated after the fixes, with each boundary's enforcing check, and any boundary still `none` listed under Open.
- **State machines:** lifecycles found, their explicit states and transitions (or a link to the maintained model), and any unresolved assumptions.
- **Rounds:** for each, findings raised, fixed and set aside.
- **Changes:** each fix with `file:line` and the check it answered.
- **Open:** what remains, why, and what it would take.
- **Checks run:** commands and results.
