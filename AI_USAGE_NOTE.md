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

I chose the core research framing and the concrete defaults that drive the prototype:
- Defining a “sharp fall” as a single‑day close‑to‑close decline (default ≤ ‑2 %) rather than a multi‑day drawdown.
- Using the next day’s close as the entry point to avoid look‑ahead bias.
- Selecting a flat round‑trip transaction cost of 0.10 % as a simple illustrative assumption.
- Keeping the entire application in a single static HTML file with vanilla JavaScript to stay focused on the research workflow rather than infrastructure.
- Designing the UI to expose every assumption before the experiment runs and to separate “what the data shows” from the system’s interpretation.

## 4. Did I reject or modify any AI‑generated suggestions? Why?

Yes. The AI suggested adding a live NIFTY data feed, a more elaborate charting library, and a multi‑page React front‑end. I rejected those because:
- A live data feed would require API keys and external dependencies, violating the project’s goal of being self‑contained and reproducible.
- Introducing a charting library or a framework adds build complexity, larger bundle size, and distracts from the core research‑notebook experience.
- The assignment emphasizes the reasoning workflow, not production‑grade tooling, so I kept the implementation minimal and portable.

## 5. What part of the solution am I most proud of?

I am most proud of making every hidden assumption visible to the user. The Clarify step lists what was said, what I assumed, and what the system should ask, and the Learn screen clearly separates raw numbers from the system’s interpretation. This transparency forces the user to confront the limits of the back‑test and prevents the illusion that the result is a proven fact.
