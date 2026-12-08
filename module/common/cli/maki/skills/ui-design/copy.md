# Interface Copy

Words exist to make the interface easier to understand and use. Treat them as design content with the same restraint as spacing and color.

- Write from the user's side in plain language; describe what something is or does instead of selling it. Specific beats clever.
- Consequential actions say exactly what happens: "Save changes", "Delete project", not "Submit" or "OK". Platform-standard step labels ("Next", "Continue") are fine for advancing a step flow. Keep an action's name through the flow ("Publish" → toast "Published").
- Keep nouns consistent; introduce as few terms as possible and never use two names for one thing.
- Errors state what happened and how to fix it, without apology or blame: "Your API key has expired. Generate a new one in Settings." Never vague ("Something went wrong") when the cause is known.
- Empty states invite the next action. Confirmation dialogs name the object and the consequence ("Delete 3 files? This cannot be undone.").
- Use sentence case unless the project convention differs. Follow the platform's ellipsis convention, commonly `…` for commands that need more input before acting ("Rename…") and for in-progress states ("Saving…").
- Use numerals for counts. Format numbers, units, dates, and currency with locale-aware formatting, and keep a number from breaking away from its unit.
- Cut filler, redundant labels above content, and headings that repeat the obvious. Each piece of text does one job.
- Write copy in the product's language. For Chinese UI, use full-width punctuation, put spaces between Chinese and Latin text or numbers when the project does so, and avoid literal translations of English idioms.
