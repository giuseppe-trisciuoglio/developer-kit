---
name: prove-it
description: 'Verifies work before it is called done: picks the smallest real check that could prove the claim wrong, runs it, shows the evidence, and states exactly what was checked and what was not. Use when about to claim work is done, fixed, working or passing, and before committing or opening a PR. Triggers include "is it done", "did you test it", "verify this works", "ship it", tests green, ready to merge, claiming a bug is fixed.'
allowed-tools: Read, Write, Bash, Grep, Glob
---

# Prove It

## Overview

A claim without a check is a guess. Before you say done, run the check.

Most bad "done" messages share one shape: the work probably is fine, and
nobody can tell from the message whether it was ever tried. This skill is
the habit that fixes that. It takes two minutes and it is the whole
difference between "here is what I ran" and "here is the evidence".

## When to Use

- Before saying work is done, fixed, working, passing or ready
- Before committing or opening a pull request
- When a user asks "did you actually test it?" or "is it done?"
- After fixing a bug, when the claim is "the bug is gone"

## Instructions

1. **Name the claim.** One sentence: what exactly is supposed to work now.
   "The login fix is in" is not a claim. "A user with a wrong password now
   sees the error message instead of a blank page" is.
2. **Pick the smallest check that could prove it wrong.** A test that fails
   without the change and passes with it, a build, running the thing
   itself, a screenshot for anything visual. Reading the code again is
   not a check.
3. **Run it for real, after the last edit.** Show the output, or a short
   summary that says where the full output lives. Never report a result
   you did not see, and never reuse a result from before the last change.
4. **State the scope plainly.** "Checked X on Y" is honest. "The app
   works" from one passing test is not. If you used a formal check, say
   whether it was exhaustive, bounded or sampled, and on what model.
5. **Say what is unverified.** If a check cannot run here, name it, say
   why, and say what would settle it. An honest "not checked" beats a
   confident guess.

### Choosing the check

Match the check to the claim, smallest first:

| Claim | Smallest real check |
|---|---|
| A bug is fixed | Reproduce the bug on the old code, then show it gone on the new code |
| Code changed | The failing-then-passing test, or the existing suite for that area |
| A build or config change | Run the build or the command the config controls |
| Something visual | A screenshot, actually looked at, not just taken |
| A refactor changed nothing | The same tests, same results, before and after |
| Words only (docs, copy) | Say so. The check is names, links and commands spelled right |
| Data or migration | Row counts or a spot check against the source, before and after |

If the smallest check is expensive (a full end-to-end suite), run the
cheap one now and name the expensive one as unverified, with the command
that would run it.

## Examples

Input:

```text
Fixed the login bug, ready to open the PR?
```

Output:

```text
Not called done yet. Claim: a user with a wrong password sees the error
message instead of a blank page. Smallest check: the new test
test_wrong_password_shows_error, watched failing on the old code first,
then passing. Full suite: 42 passed. Not checked: the reset-password
email, no mail server on this machine.
```

Good:

> Fixed. The wrong-password case showed a blank page; the new test
> `test_wrong_password_shows_error` failed before the change and passes
> now. Full suite: 42 passed. The reset-password email is not checked,
> it needs a mail server this machine does not have.

Bad:

> Fixed the login bug, should work now.

Nothing in the bad version is checkable: no test named, no output, no
scope. "Should" is the tell.

Cannot run it here:

> The change is in and the unit tests pass (18 of 18). I could not run
> the browser check, there is no browser on this machine, so the layout
> at mobile width is unverified. `npm run test:visual` on a machine with
> a browser settles it.

That is still a good message. The reader knows exactly what is known
and what is not.

### Score yourself before you send

Five questions. All five yes means you may say done.

1. Did I name the claim in one sentence?
2. Did a real check run after my last edit?
3. Can the reader see the output, or where it lives?
4. Did I state the scope (what the check covered, on what)?
5. Did I name anything that is still unverified?

A no on 2 means do not say done yet. A no on 5 usually means the message
is about to overclaim.

## Best Practices

- **No old green.** Reporting CI or tests from before the last change is
  the most common way a done claim goes wrong.
- **Watch the test fail first.** A new test that passes on the broken
  code too proves nothing. Always watch it fail, or say you did not.
- **Look at the screenshot.** The file existing is not evidence.
- **Check more than the happy path.** Checking only the case that
  already worked leaves the claim untested where it matters.
- **Effort is not evidence.** "I spent an hour on it" proves nothing.
- **End with one plain sentence:** what was checked, on what, and what
  was not checked. Like: "Ran the 42 unit tests on this commit, all
  pass; the export flow is not checked."

## Constraints and Warnings

- Never invent, summarise from memory, or copy check output you did not
  just see. If the output is long, quote the decisive lines and say
  where the full output lives.
- A check run before the last edit does not count, however green it was.
- If no real check can run in this environment, say the work is
  unverified and name the exact command that would settle it. Do not
  soften that into "should work".

## Related Skills

- `bug-fix-brief` documents the fix and its root cause; prove-it is the
  step that checks the fix actually holds before anyone says so.
- `pr-review-comments` publishes findings on a PR; prove-it is how you
  make sure your own claims in that PR are backed first.

---

Vendored from the [100x Engineer Skill](https://github.com/DeadInternetStudios/100x-engineer-skill)
suite (MIT, upstream standalone `prove-it` v0.2.0), adapted to this
repository's skill format. This skill works on its own; no other files
needed.

MIT License

Copyright (c) 2026 Dead Internet Studios

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
