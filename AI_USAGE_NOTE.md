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

I defined the core research workflow and the user experience. Specifically I chose:
- To model a “sharp fall” as a single‑day percentage drop (default −2 %) rather than a
  multi‑day drawdown, because it is the most intuitive interpretation for most users.
- To enter the trade on the **next** day’s close to avoid look‑ahead bias.
- To keep the entire application as a single static HTML file with vanilla JavaScript,
  eliminating any build step or backend dependency.
- To expose every assumption (threshold, holding period, cost, etc.) as editable
  controls before the experiment runs, ensuring transparency.
- To separate the raw numerical result from the system’s interpretation, clearly labeling
  the latter as an opinion rather than a fact.

These choices shape the prototype’s focus on reasoning rather than on data engineering
or production‑grade trading infrastructure.

## 4. Did I reject or modify any AI‑generated suggestions? Why?

Yes. The AI initially suggested pulling real historical NIFTY data via an external API.
I rejected that because the assignment explicitly allows simulated data and because
introducing external data sources would add network, licensing, and reproducibility
complexities that distract from the core research‑workflow demonstration. I also trimmed
some UI embellishments (e.g., fancy charting libraries) that the AI proposed; keeping
the UI minimal reduces surface area and aligns with the “single static file” constraint.

## 5. What part of the solution am I most proud of?

I am most proud of making the **assumptions visible** and editable before any
computation runs. The Clarify step surfaces what the user said, what I assumed, and
what the system needs to ask, preventing hidden biases. Additionally, the clear split
between “what the data shows” and “what the system concludes” forces the user to treat
the back‑test result as evidence, not as a definitive market truth.