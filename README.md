# LLMtoHuman: Humanizer

Humanizer makes AI-written text sound like a person wrote it, without changing what it says. It is built on Wikipedia's [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), the guide Wikipedia editors use to catch AI-generated text.

This repo continues [blader/humanizer](https://github.com/blader/humanizer) by Siqi Chen. Version 4.0.0 of that skill is the base for version 1.0.0 here. The upstream work did the hard part: the pattern list, the before and after examples, and the rules for when not to act. This repo updates it for how models write in late 2026. The newest models no longer write em dashes; they put the punch in a colon, write flat punctuation, add caveats on how to read a fact, cite records as proof, and leave notes for the user after the content. See [CHANGELOG.md](CHANGELOG.md) for the full list.

Humanizer edits for human readers. It does not try to get past AI detectors.

## Examples

[examples/](examples/) holds real AI-written text: output from four Claude models (Haiku 5.5, Sonnet 5.5, Opus 5.5, and Fable 5.2) on the same five tasks, anonymized workplace Slack posts, and a long newsletter. See [examples/README.md](examples/README.md).

## Installation

### Claude Code

```text
/plugin marketplace add Akdr/LLMtoHuman
/plugin install humanizer@llmtohuman
```

If you also have the upstream skill installed (for example in `~/.claude/skills/humanizer`), remove it first, because both use the name `humanizer`.

### Other agents

```bash
npx skills add Akdr/LLMtoHuman --global --agent '*'
```

For an agent the Skills CLI does not cover, copy `SKILL.md` into its skill folder.

## Usage

Call the skill directly:

```
/humanizer

[paste your text here]
```

Or ask in plain language:

```
Please humanize this text: [your text]
```

To rewrite a file, pass its path:

```
Humanize the prose in docs/launch-post.md
```

Humanizer reads the current file in full before editing, including files it wrote earlier in the session. Its summary states how many sections it reviewed and names any it could not cover.

### Match your voice

To make the rewrite sound like you, include a writing sample:

```
/humanizer

Here's a sample of my writing for voice matching:
[paste 2-3 paragraphs of your own writing]

Now humanize this text:
[paste AI text to humanize]
```

Humanizer follows the sample's rhythm, word choice, punctuation, and deliberate quirks, including dashes if you use them.

## How it works

A language model writes whatever is most likely to come next, so by default it makes the choice that fits the widest range of readers and subjects. A person chooses for one reader and one subject. Every tell Humanizer looks for is a form of that default choice: a sentence that signals importance instead of adding a fact, rhythm or formatting applied by rule, an ordinary fact dressed as a pivotal one, text left over from the chat, or a reply that re-explains what the reader already knows.

> "LLMs use statistical algorithms to guess what should come next. The result tends toward the most statistically likely result that applies to the widest variety of cases."
> Wikipedia, ["Signs of AI writing"](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)

Humanizer marks every tell it finds, strongest first. It drafts a rewrite, merging, splitting, or reordering sentences and paragraphs as needed, then checks the draft against the patterns and the original claims before writing the final version. Where the text is generic, it adds a specific detail it knows to be true, and it keeps every claim the original made.

When you paste text, Humanizer shows its work: the first rewrite, a short list of tells that survived it, and the final version. Point it at a file and it edits only the prose, leaving code, data, frontmatter, and link targets alone. Personal writing keeps the writer's opinions and quirks; technical and reference prose stays neutral and plain. Informal human text, such as chat messages, rants, and angry reviews, is left alone unless two unrelated tells appear together, and Humanizer keeps the writer's anger at full strength.

## The 31 patterns

Humanizer numbers the patterns from strongest and most common to weakest. It edits any of the first six on one sighting, and acts on a pattern marked *weak alone* only when other tells appear in the same passage, because a careful writer may use any one of them on purpose. A pattern marked *older* is rare in output from models released after 2025.

### A. Staging instead of stating

| # | Pattern | Before | After |
|---|---------|--------|-------|
| 1 | **Not X but Y** | "It's not just X, it's Y", "Y, not X", "no X, no Y, just Z" | State the point directly |
| 2 | **Corrective framing** | "should be treated as X rather than Y", "does not by itself establish", "The research is mixed" | Give the fact and its strength once |
| 3 | **One-line closers and dramatic fragments** | "That is the real win."; "Bottom line:"; "No prior. No nostalgia." | Cut the closer that repeats; merge fragments into a specific claim |
| 4 | **Sayings that sound deep** | "At its core, what matters is...", "Symmetry is the language of trust" | Replace the saying with the specific claim |
| 5 | **Staged run-up before the point** | "Let's dive in", "Honestly? It depends...", "The hard part is...", "Blockers changed the most." | Remove the run-up and state the point |
| 6 | **Arguing with no one** | "This isn't mainly about...", "A tempting approach would be..." | Remove the unraised objection or fake option |

### B. Rhythm by rule

| # | Pattern | Before | After |
|---|---------|--------|-------|
| 7 | **Forced triads** | "innovation, inspiration, and insights" | Use the number of items the meaning needs |
| 8 | **Punctuation and sentence length by rule** | "—" for punch; "One real downside: we missed each other."; only commas and periods; every sentence 8 to 20 words | Name the relation between clauses; use the whole set of punctuation; vary length |
| 9 | **Repeated sentence openings** | "She noted... She noted... She filed..." | Merge the sentences or change the subject |
| 10 | **Stacked qualifiers** (*weak alone*) | "could potentially possibly be argued" | Keep only qualifiers the source supports |
| 11 | **Hyphenated pairs everywhere** (*weak alone*) | "the report is high-quality" | Keep the hyphen before the noun |
| 12 | **Passive voice and missing subjects** (*weak alone*) | "No configuration file needed" | Name the actor |

### C. Inflation and borrowed authority

| # | Pattern | Before | After |
|---|---------|--------|-------|
| 13 | **Overused AI words** | "delve", "showcasing", "leverage", "multifaceted", grouped by model period | Use plain words |
| 14 | **Inflated significance** | "marking a pivotal moment", "The future looks bright" | Keep the fact and drop the significance |
| 15 | **Records and listings as proof** | "Registry filings identify her as...", "is listed in" | State the fact; cite the source |
| 16 | **Vague connection or association** | "associated with the leadership of", "began his career as" | Name the relationship |
| 17 | **Shallow -ing phrases** | "symbolizing... reflecting... showcasing..." | Keep only what the source supports |
| 18 | **Borrowed authority** | "Experts believe...", "cited in NYT, BBC, FT" | Name a real source or remove the claim |
| 19 | **Avoiding plain words** | "serves as", "authored", "the institution... the venue" | "is", "wrote", repeat the noun |
| 20 | **Sales language** (*older*) | "nestled within the breathtaking region" | State what the thing is |

### D. Formatting by rule

| # | Pattern | Before | After |
|---|---------|--------|-------|
| 21 | **Markdown the target does not use** | `**Next steps:**` in a plain-text email; `<https://url|text>` pasted into Slack | Use the target's own formatting |
| 22 | **Bold and emoji as decoration** | "**OKRs**, **KPIs**"; "**Bottom line:**"; ":loudspeaker: at the start of a line" | Remove the bold and the emoji; turn a labeled list into prose |
| 23 | **Decorative headings** | "Strategic Negotiations And Partnerships", "Awards and recognition", an empty "See also" | Sentence case; name what the section holds |
| 24 | **Curly quotation marks** (*weak alone*) | `said “the project”` | `said "the project"` |

### E. Leftovers from the chat and the draft

| # | Pattern | Before | After |
|---|---------|--------|-------|
| 25 | **Chatbot residue** | "Here's a reply you can post:", "Note: verify before publishing" | Remove the frame and keep the content |
| 26 | **Placeholders and notes to the editor** | "[opening date]", "Reviewer note:" | Fill the slot or tell the writer outside the text |
| 27 | **Procedural change notes** | "improved clarity while preserving meaning; ensured consistency" | Say what changed and why |
| 28 | **Knowledge-limit disclaimers and guesses** | "While details are limited in available sources..." | State what the source does not show |
| 29 | **A heading repeated in the first sentence** | "## Performance" + "Speed matters." | Let the heading do the work |
| 30 | **Writing about the document instead of its subject** | "This function was added to replace..." | Describe the subject |

### F. Writing for the wrong reader

| # | Pattern | Before | After |
|---|---------|--------|-------|
| 31 | **Re-explaining what the reader knows** | A reply that proves the plan before the decision | Lead with the decision |

## Sources

- [blader/humanizer](https://github.com/blader/humanizer) by Siqi Chen, MIT license, is the base of this skill.
- [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), as of December 2026, is the source for the pattern list.
- [WikiProject AI Cleanup](https://en.wikipedia.org/wiki/Wikipedia:WikiProject_AI_Cleanup) maintains the page.
- El Attar, Dönmez, Maurer, and Falenska, ["A Systematic Analysis of Linguistic Features in AI-Generated English Text Detection Across Domains and Models"](https://arxiv.org/abs/2606.04177) (2026) is the source for the caution that most signals change with the model and the text type.

## License

MIT. See [LICENSE](LICENSE). The copyright notice of the upstream project is kept there.
