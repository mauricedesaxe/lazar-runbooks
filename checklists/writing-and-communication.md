# Writing and communication

Technical writing fails when it hides the answer under filler, vague metaphors, or machine-generated prose. Write the shortest version that carries the point, in plain spoken English.

## Core rules

- **Conclusion first.** Open every report, pull request description, design doc, and status update with the answer or outcome. Put supporting evidence and methodology below it.
- **Active voice.** Name the actor. Write "the compiler validates queries" instead of "queries are validated". Use passive voice only when the actor is genuinely unknown or irrelevant.
- **Concrete mechanisms over feelings.** Replace vague claims ("SQL you can read", "the database stays close at hand") with exact mechanisms or numbers ("`.toSQL()` returns the exact query string", "a column rename fails the build"). If a sentence could be pasted unchanged into another project's README, cut it.
- **One idea per sentence.** Split dense multi-clause sentences so readers never have to backtrack.
- **Visuals near the top.** Embed an architecture diagram, flowchart, or concrete before/after figure near the top of every explainer and major decision document, and keep it in sync with the text. Fold raw logs, long diffs, and process details below the open summary so a reviewer can decide without wading through walls of text.
- **Sentence-case headings.** Write `## Database migrations`, not `## Database Migrations`.
- **Straight quotes only.** Use `"` and `'`, never curly typographic quotes.

## Patterns to cut (the unslop checklist)

Scan every draft before publishing and strip these tells:

- **Em dashes.** Cut em dashes completely. End the sentence with a period or use a comma. Do not replace them with en dashes, double hyphens, or parenthetical piles.
- **Mid-sentence colons.** Colons belong before a list or an example, not as a crutch connecting two clauses.
- **AI filler vocabulary.** Cut "delve", "tapestry", "landscape" (abstract), "pivotal", "testament", "foster", "underscore", "showcase", "interplay", "intricate", "vibrant", "crucial", "additionally", "utilize", "leverage", "facilitate". Use plain words ("use", "help", "many", "if").
- **Fancy ways to say "is".** Replace "serves as", "stands as", "boasts", and "features" with "is" or "has".
- **Puffery and promotional adjectives.** Cut "groundbreaking", "breathtaking", "evolving landscape", "setting the stage for", and "indelible mark". State what actually happened.
- **Superficial `-ing` clauses.** Cut tacked-on clauses like "highlighting the importance of...", "ensuring reliability...", or "reflecting a broader shift...".
- **"Not just X, but Y" and forced rules of three.** State the actual point directly and use the natural number of items.
- **Abstract metaphor jargon.** Replace "substrate", "wedge", "vector", "nexus", "bedrock", "paradigm", "flywheel", "north star", and "gold-plating" with the concrete thing you mean.
- **Filler openers and hedging.** Replace "In order to" with "To", "Due to the fact that" with "Because", delete "It is important to note that", and cut stacked hedges ("could potentially possibly").
- **Decorative emojis and chatbot sign-offs.** Never add emojis to headings or bullets, and never end technical writing with "I hope this helps!" or "The future looks bright."

## Keep a human voice

Stripping tells alone produces sterile text. Good technical writing still has judgment:

- State clear opinions instead of neutral pro/con tables when one option is obviously better.
- Vary sentence length. Short sentences land a point. Longer ones can take their time to explain a mechanism.
- Name real tradeoffs and uncertainties plainly.

## Pre-publish writing checklist

- [ ] First sentence states the conclusion or what changed.
- [ ] Zero em dashes, zero curly quotes, zero decorative emojis, sentence-case headings.
- [ ] Every architectural explainer includes a diagram or concrete figure near the top.
- [ ] Every claim names a concrete mechanism, number, or source rather than a vague feeling.
- [ ] Filler, hedging, and AI vocabulary are stripped.
