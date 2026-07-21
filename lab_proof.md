# Lab Proof - Reflection Skills Lab

## 1. Skills Installed

All three skills are installed in Claude Code's personal skills location: C:\Users\sindh\.claude\skills\

- post-task-retro\SKILL.md (1690 bytes)
- error-autopsy\SKILL.md (1747 bytes)
- weekly-skill-review\SKILL.md (1854 bytes)

Source copies are also kept in this project folder alongside the original brief files.

## 2. Example Output - Post-Task Retro

Trigger phrase used: "Debrief what we just did setting up the post-task-retro skill."

Confirmed trigger: Skill(post-task-retro) - Successfully loaded skill

Outcome: A post-task-retro skill authored to generate short, structured post-task debriefs, triggered by phrases like wrap-up, debrief, close this session. Defines a 5-step process and a fixed Outcome/What I Learned template.

What I Learned: Keeping the skill spec terse worked well. Risk is drift between project-local and global copies if edited separately. Reusable rule: author once in the project, then mirror to the global skills folder.

## 3. Example Output - Error Autopsy

Trigger phrase used: "Here's the stack trace, walk me through an autopsy. TypeError: cannot read property length of undefined at line 42."

Confirmed trigger: Skill(error-autopsy) - Successfully loaded skill

Symptom: script crashed with TypeError, cannot read property length of undefined at line 42.

Hypotheses: 1) a variable expected to be an array/string is actually undefined, 2) an async value accessed before resolving, 3) a missing function parameter at the call site.

Smallest check: open line 42 and trace the source of the undefined variable.

Root cause: could not state yet without seeing the actual code - correctly avoided guessing.

## 4. Example Output - Weekly Skill Review

Trigger phrase used: "It's the end of the week, here are two quick notes about conda environment mistakes and unclear skill descriptions. Cluster these into themes and give me one practice focus."

Confirmed trigger: Skill(weekly-skill-review) - Successfully loaded skill

Themes: 1) pre-action environment checks, 2) precision in specification writing.

Practice focus: pre-action environment checks (conda env activation), chosen because it is a concrete, fast, checkable habit compared to the writing-precision theme.

## 5. What I Changed in Each Description So It Would Actually Trigger

post-task-retro: first draft used second-person instructions and vague trigger words like Summarize that risked false triggers. Rewrote as third-person with specific trigger words like debrief, wrap-up, lessons learned.

error-autopsy: built directly from the brief's suggested trigger words (debug, error, stack trace, failed, broke, autopsy, root cause) and explicitly excluded normal feature-build work.

weekly-skill-review: added a condition requiring multiple pasted notes, so it does not fire on a single fresh task or error.

## 6. Reflection

The hardest description to write was post-task-retro, taking three iterations. The first draft used generic trigger words that could match unrelated requests, and was phrased as an instruction to myself rather than a situational trigger. Fixing both problems (third-person phrasing, specific trigger words) made the pattern click, and the remaining two skills came together in one pass each.
