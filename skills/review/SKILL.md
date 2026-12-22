---
name: review
description: "Use after verify passes - runs 5 rounds of self-review against the plan/spec, fixing issues found in each round"
---

# Review

## Overview

5-round self-review cycle. Each round examines the implementation against the plan and spec, identifies issues, fixes them, and re-verifies.

## When to Use

- Called automatically from **pick-issue** after **verify** passes

## Process

### For Each Round (1 through 5):

Launch a separate review agent for each round, so that each round reads
the current diff fresh. Do not reuse the agent of an earlier round.

#### 1. Examine the Diff

Review all changes against:
- The implementation plan
- The design spec (if available)
- The Issue description

#### 2. Check For

**Completeness**:
- All requirements from the plan/spec are implemented
- No TODO or FIXME left unresolved
- Edge cases from the spec are handled

**Correctness**:
- Logic matches the spec
- Error handling is appropriate (not excessive)
- Types and interfaces are consistent

**Scope**:
- No changes outside what was requested
- No unsolicited attributes, parameters, or refactoring
- No extra features or "while I'm here" improvements

**Security** (OWASP Top 10):
- No injection vulnerabilities (SQL, command, XSS)
- No hardcoded secrets
- Input validation at system boundaries

**Tests**:
- Tests cover the implemented behavior
- Tests are meaningful (not just asserting true)
- No missing test cases from the plan

#### 3. Check What the Change Breaks Outside the Diff

Reading the diff only shows what changed, not what depends on it. Do this
in round 1, and again in any later round whose fixes changed a different
symbol.

- **Find the dependents.** For each symbol the diff adds, changes, or
  removes, find its callers and consumers outside the diff. Include other
  commands that route through the changed code (e.g. a change made for
  `plan` also runs under `apply`, `destroy`, and state refresh), and the
  tests of every crate/package that depends on the changed one. Look past
  symbol search too: serialized output, file and wire formats, config keys,
  and feature flags that read the changed value.
- **Name the fact that makes it safe.** Usually one fact covers most
  dependents (e.g. "the new check only rejects inputs that main already
  rejected"). Write it down.
- **Prove it by running code, not by reading.** Run the named tests in the
  dependent crates/packages, or run the binary on the other commands, and
  keep the output. A conclusion reached only by reading the code counts as
  unproven. If it cannot be run, say that it is unproven.
- **Report** the dependents that broke (treat as issues for step 4) and
  the ones you cleared, with the command that cleared each.

#### 4. Fix Issues Found

Judge each finding yourself before acting on it, whoever raised it (a
review agent, `/code-review`, Codex). Check it against the code and the
spec. A finding is not valid because a reviewer said so, and an invalid
objection is not a reason to stop or to change the code. Drop the
findings that do not hold, and list each with the reason in the round's
report.

If any issues hold:
- Fix them immediately
- Re-run the tests for what this round's fixes changed, and confirm they
  pass. Leave the full **verify** to the end (see "After 5 Rounds").
- Exception: when the fixes touch a shared part — a type, function, or
  setting used from more than one package or module — run the full
  **verify** in this round too.
- Continue to the next review round

#### 5. Clean Round

If a round finds no issues, note it and continue to the next round. Even if round 3 is clean, still run rounds 4 and 5 - fresh eyes catch different things.

### After 5 Rounds

Run the full **verify** once after the last round. This run is required
and cannot be skipped, even when the last round found nothing.

Report summary:
- Total issues found and fixed per round
- Remaining concerns (if any)
- What you could not check, and why
- Confidence level

If all 5 rounds pass clean or all issues were resolved, the review is complete. Hand control back to **pick-issue** for PR creation.
