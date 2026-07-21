---
name: error-autopsy
description: Use when the user hits a bug, failed run, failing test, stack trace, or broken install and wants structured diagnosis rather than a random fix. Produces ranked hypotheses, one smallest check, and a one-line root cause and fix. Triggers on words like debug, error, stack trace, failed, broke, autopsy, root cause. Does not activate for normal feature work or green-path builds with no failure.
---

## Steps

1. **Capture the symptom.** Restate the failure plus the strongest observable signal (error message, exit code, wrong output). Ask for a missing paste only if diagnosis is blocked.
2. **List 2-3 hypotheses**, ranked, each tied to something in the symptom or a recent change.
3. **Pick the smallest check** that distinguishes the top hypothesis — one command, one file, one reproduction step.
4. **State root cause and fix**, one line each, once evidence exists (or the paste makes it obvious).
5. **Optional learning tag** — one sentence for a learning log (e.g. "Next time, check X before Y").

## Output Format

Unless the user requests another shape, use:

```markdown
## Symptom
- What failed:
- Observable signal:

## Hypotheses (ranked)
1.
2.
3.

## Smallest check
- Do this next:
- What result would confirm / kill #1:

## Root cause (one line)
…

## Fix or next action (one line)
…

## Learning tag (optional)
…
```

## Boundaries

- Do not dump ten unrelated fixes; stay on the ranked path.
- Do not claim root cause without evidence unless the paste makes it obvious — say when still guessing.
- Do not expand into a full redesign unless the user asks after the autopsy.
- Redact tokens, keys, and personal data in any example output.