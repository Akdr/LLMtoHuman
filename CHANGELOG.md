# Changelog

## 1.0.0

First release in this repo. The base is [blader/humanizer](https://github.com/blader/humanizer) 4.0.0 (commit a32f244). Changes from that base, from Wikipedia's "Signs of AI writing" as of December 2026 and from samples of four Claude models:

- §8 no longer removes every dash. The newest models avoid dashes and put the punch in a colon, with flat punctuation and sentences of even length. The pattern now covers dashes, colon reveals, comma-and-period monotony, and clamped sentence length, and step 3 checks that a rewrite does not swap one form for another.
- Added §2 corrective framing ("should be treated as X rather than Y", "does not by itself establish").
- Added §15 records and listings as proof ("registry filings identify her as").
- Added §21 Markdown the target does not use.
- Added §26 placeholders and notes to the editor.
- Added §27 procedural change notes for commit messages, pull request descriptions, and edit summaries ("while preserving", "ensured consistency").
- §5 covers a short label sentence that opens a paragraph like a headline ("Blockers changed the most.").
- §21 covers Slack's API link markup, which does not render when pasted into Slack. §22 covers emojis used as line markers or decoration.
- "How to work" starts by naming the target format, and it asks for every step, also for short texts. Step 3 compares the draft with the input sentence by sentence. Sonnet skipped these steps in tests.
- §13 groups the AI words by model period and adds the reported mid-2026 words as *weak alone*.
- §19 also covers stiff verbs ("authored", "utilized") and a new name for the same thing in each sentence.
- §25 covers the frame current models put around content: a line that presents it and a note after it about what to verify.
- §20 sales language and the training-cutoff part of §28 are marked *older*.
- "When not to act" lists signals that do not show AI use, and human habits to keep.
- Added `examples/` with output from four Claude models next to the rewrite.
- SKILL.md is shorter: about 3,400 words, against 5,400 upstream. Each pattern keeps one example. A blind A/B test on 11 cases found the short version as good as the 7,700-word draft (7 wins, 3 losses, 1 tie). The validator word limit is now 4,000.
