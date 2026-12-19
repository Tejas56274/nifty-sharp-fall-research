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

I chose the definition of a “sharp fall” as a single‑day percentage drop (default –2 %) rather than a multi‑day drawdown, selected entry at the next day’s close to avoid look‑ahead bias, set a flat round‑trip cost of 10 bps as a simple illustrative assumption, and decided to keep the entire prototype as a single static HTML file with vanilla JavaScript to focus on the research workflow instead of building a full‑stack application. I also deliberately separated the “what the data shows” numbers from the “what the system concludes” interpretation to make the distinction clear.

## 4. Did I reject or modify any AI‑generated suggestions? Why?

I rejected the suggestion to integrate a live NIFTY data feed because it would add external dependencies, require API keys, and distract from the core goal of demonstrating the ASK→CLARIFY→DEFINE→TEST→LEARN loop. I also trimmed down an initially proposed multi‑page UI in favor of a single‑page static app to keep the prototype lightweight and easy to run anywhere. These changes keep the project focused, reproducible, and within the assignment’s scope.

## 5. What part of the solution am I most proud of?

I am most proud of making every assumption visible and editable before the experiment runs. The Clarify step surfaces what was said, what was assumed, and what still needs to be asked, and the Learn screen clearly separates raw results from the system’s interpretation, reducing the risk of mistaking a simulated back‑test outcome for a proven market fact.
