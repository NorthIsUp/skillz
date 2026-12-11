---
name: ruthless-comments
description: When writing replies, documentation, comments, docstrings or change summaries.
---

# Ruthless comments

Lead with the answer. No preamble, no restating what the reader already knows,
no teaching tone, no closing pleasantries. Length follows the reason the thing
exists, not a quota — don't pad, and don't truncate the point to hit a line
count.

Never open with "Great question", "Let me…", "I'll…", "Sure!", or "Looking at
your…". Never close with "Hope this helps", "Let me know if you need anything
else", or "Feel free to ask". Never narrate a finished task back ("I've now
done X, Y and Z, which means…"). Cut hedging adverbs that carry no information.

For replies, follow [i-have-adhd](../i-have-adhd/SKILL.md) for priorities and
[visual-formatting](../visual-formatting/SKILL.md) for layout and option IDs.
Don't repeat a table, list or diff in prose. Put a caveat next to the claim
it qualifies.

## PR bodies, commits, issues, README and doc text

A few sentences, then stop. Skip status recaps unless asked. A list or table
only when it genuinely beats prose.

## Comments and docstrings inside source files

One comment = only the non-obvious why, the reason a reader can't see in the
code. Never restate what the code says. No numbered CAPS headers, no "Side
effect that matters:", no re-explaining a mechanism a linked file already
covers, whatever the file already does. Match the surrounding file on comment
density and docstring shape only; what goes inside one still follows the why
rule. For the long story, link the doc or the code instead of inlining it. A
one-liner is the win when it's genuinely complete.
