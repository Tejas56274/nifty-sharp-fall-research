# AI Usage Note

> This is a draft. A few sections are marked `[YOUR INPUT]` — please fill those in
> honestly before submitting, since only you know which decisions were really yours.
> Everything else reflects how the assistant was actually used in this session.

## 1. Which AI tools did I use?

Claude (Anthropic), used conversationally throughout — for thinking through the
problem, drafting the Thinking Note, designing and writing the prototype, and drafting
this documentation.

## 2. What did I use it for?

- Structuring the ambiguous question into the "what was said / what was assumed / what
  to ask" framework used throughout the Thinking Note and the Clarify screen.
- Designing the experiment specification (condition, entry, exit, holding period, costs)
  and the list of ways it could go wrong (look-ahead bias, overlapping samples,
  overfitting, cost underestimation).
- Writing the prototype itself: the seeded mock-data generator, the forward-return /
  baseline computation, the canvas charts, and the UI.
- Drafting this README and Thinking Note as a starting structure.

## 3. Which important decisions did I make myself?

I chose the core research workflow (Ask → Clarify → Define → Test → Learn) and the
specific definition of a "sharp fall" (single‑day close‑to‑close decline) because it is the
simplest interpretation for most users. I also decided to keep the prototype a single
static HTML file with vanilla JavaScript to avoid unnecessary infrastructure, and to
expose every assumption as an editable control so the user can see exactly what is
being assumed.

## 4. Did I reject or modify any AI‑generated suggestions? Why?

The AI initially suggested pulling live NIFTY data via an external API. I rejected that
because the assignment permits simulated data and using a live feed would add
complexity, require API keys, and make the prototype less portable. I also trimmed a
suggested multi‑page UI in favor of a single‑page flow to keep the focus on the research
process rather than UI polish.

## 5. What part of the solution am I most proud of?

I am most proud of making every hidden assumption visible to the user before the
experiment runs. The Clarify step surfaces what was said, what was assumed, and what
needs to be asked, and the Learn step separates raw numbers from the system's
interpretation, clearly labeling the latter as an opinion rather than a fact.

## 6. AI usage disclaimer

All AI‑generated content has been reviewed and edited by me to ensure accuracy and
compliance with the project’s goals.
