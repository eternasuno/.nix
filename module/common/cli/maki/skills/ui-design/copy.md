# Interface Copy

Treat words as design content with the same restraint as spacing and color.

- Write from the user's side in plain language; describe what something is or does instead of selling it.
- Consequential actions say exactly what happens: "Save changes", "Delete project", not "Submit" or "OK". Platform-standard step labels ("Next", "Continue") are fine for advancing a step flow. Keep an action's name through the flow ("Publish" → toast "Published").
- Keep nouns consistent; introduce as few terms as possible.
- Errors state what happened and how to fix it, without apology or blame: "Your API key has expired. Generate a new one in Settings." Never vague ("Something went wrong") when the cause is known.
- Explain why a state is empty. Offer only steps the user can take. Confirmations name the object and consequence.
- Use sentence case unless the project convention differs. Follow the platform's ellipsis convention, commonly `…` for commands that need more input before acting ("Rename…") and for in-progress states ("Saving…").
- Use numerals for counts. Format numbers, units, dates, and currency with locale-aware formatting, and keep a number from breaking away from its unit.
- Cut filler, redundant labels above content, and headings that repeat the obvious. Each piece of text does one job.
- Write copy in the product's language. For Chinese UI, use full-width punctuation, put spaces between Chinese and Latin text or numbers when the project does so, and avoid literal translations of English idioms.
