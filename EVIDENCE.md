# What was found: Market what if

From the sweep on 28 December 2026. AI agents did the searching, and nobody was interviewed. Check a source before you quote it.

**Score:** 1 out of 5. **Has anyone done it?** Taken.

## Signs anyone wants it
Yes, but it is being served. Simudyne says Pulse's agent-based simulator is used by a number of financial firms (https://research.simudyne.com/blog/pulse-intro/), and the BMLL release lists trading, cost analysis, exchange and risk teams as intended users (https://mondovisione.com/media-and-resources/news/bmll-and-simudyne-partner-to-power-ai-market-simulation-with-high-fidelity-histo-2026930). Both are seller claims.

## Who might pay
Execution trading desks, quantitative funds, exchanges and risk teams, who can already buy Pulse or build on open-source MarS.

## What the second check changed
The status and promise hold, and the case is slightly stronger than first stated. The first answer said Simudyne's learned model only generates order books and does not deal with a user's order. Simudyne's documentation says a learned-model run accepts at most one execution algorithm, so an order can be put into it. The documentation does not say how far the learned model itself changes its behaviour in response; the pages that clearly promise a reaction, including the live trading link, describe the hand-built agent version. MarS is still maintained, with changes merged on 2026-09-24, and its paper says it blends a user's own orders into the generated market. The open question the first answer left, whether a learned market reacts properly to your order, now has a free public test: LOB-Impact Benchmark injected large orders into five learned models. A price reaction appeared in all of them, but none showed the price settling back afterwards, which real markets are expected to do. JPMorgan's research group has a similar model in-house.

## Closest matches
- [Simudyne Pulse foundation-model documentation](https://pulse.simudyne.com/docs/foundation-models) (company, same): Documents how paying users run a learned order-book model that continues a real trading day, with at most one execution algorithm inserted and no stress scenarios.
- [LOB-Impact Benchmark](https://arxiv.org/abs/2610.27100) (paper, same): Free benchmark that injects large orders into learned order-book models and measures the price reaction; it found a reaction in every model and stock tested but no recovery afterwards.
- [MarS paper and code](https://github.com/microsoft/MarS) (open source, same): Microsoft's MIT-licensed learned market simulator; its paper covers inserting a user's own orders, what-if analysis of market impact and training trading agents.
- [TradeFM (JPMorgan AI Research)](https://arxiv.org/html/2602.23784) (in house, same): A 524-million-parameter model of trade flow joined to a market simulator so its own predictions change the later market; the authors list JPMorgan addresses and say usefulness for training trading agents still needs to be shown.
- [Repurposing Deep Limit Order Book Forecasting for Scenario-Conditioned Market Impact Modeling](https://arxiv.org/abs/2609.16930) (paper, near): Shows that an ordinary order-book forecasting model can estimate short-term market impact by comparing its forecast before and after an inserted order, with no retraining.
- [Mnemonic Labs](https://fondo.com/blog/mnemonic-labs-trains-market-models-after-starting-in-robotics) (company, loose): Y Combinator company training a trading model directly on market activity; the article calls its launch a research direction and mentions no simulator that reacts to a user's orders.
- [Simudyne Pulse](https://pulse.simudyne.com/) (company, same): Runs the same simulated trading day with and without your order and reports the difference as your impact, and accepts live test trading over the standard FIX link; the reactive mode is on the paid tier, a learned order-book model is available on that tier, and a learned order-by-order model is 'coming soon'.
- [BMLL and Simudyne partnership](https://mondovisione.com/media-and-resources/news/bmll-and-simudyne-partner-to-power-ai-market-simulation-with-high-fidelity-histo-2026930) (company, same): Announces that Simudyne has begun training 'Large Market Models' on BMLL order-book data, for back-testing where the market responds to the user's executed orders.
- [Microsoft MarS](https://github.com/microsoft/MarS) (open source, same): MIT-licensed market simulation engine built on a model trained on individual orders; its paper (arXiv 2409.07486) covers market impact and use as a training ground for trading agents.
- [De1 (Ginza 1.0)](https://phemex.com/news/article/de-launches-ginza-10-ai-model-for-realtime-onchain-transaction-prediction-102501) (company, near): Released, in limited early access, a model that predicts how a crypto trade is likely to execute before the user signs it, as the first model under its 'Financial World Model' project.
- [M3: A State-Event Generative Foundation Model for Market Microstructure Dynamics](https://arxiv.org/abs/2608.19227) (paper, same): Learns from Chinese stock orders to generate the next orders given the book so far, and is used for stress tests and market impact analysis.
- [Market Impact Estimation via Causal Foundation Models](https://arxiv.org/abs/2610.12537) (paper, near): A proof of concept that asks what the price would have been without your trade, and shows that simply fitting price to order flow can overstate impact by up to 68% on its made-up test market.

## Turned out not to match
- Simudyne Pulse: the evidence is right, but the claim that its learned model does not handle a user's order is wrong or out of date, because the documentation allows one execution algorithm in a learned-model run.

## World model companies whose pages mention it
- [De¹](https://docs.de1.ai/de1-financial-world-model/rl-powered-execution.md) (does it in house): Its docs say its order-routing software is trained inside its own learned market model, where the market state changes in response to the orders it places; the customer-facing Ginza model lists trying different order sizes as not yet available.

## LLM companies it came from
EdotEnv, AnyAlpha, Grace Investment Machine, Standard Signal, Prodigy Research, Catalyst, NeoSoul
