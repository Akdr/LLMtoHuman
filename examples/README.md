# Examples

Real AI-written text, before Humanizer. Each folder will also get the Humanizer rewrite of each text and a list of the tells it found.

- `raw/<model>/`: output from four Claude models (Haiku 5.5, Sonnet 5.5, Opus 5.5 and Fable 5.2) on the same five tasks: a Wikipedia-style biography, a pull request description, a blog post, a Slack reply and a research summary. Each model got a plain system prompt and no style instructions. The biography subject is fictional.
- `slack/`: workplace Slack posts that people wrote with Claude in 2026. They are anonymized: the people, the company, its products, its customers and all internal links are invented. Everything else is unchanged, including typos and formatting.
- `newsletter/`: a monthly engineering newsletter written with Claude, extracted from a PDF and anonymized in the same way.
