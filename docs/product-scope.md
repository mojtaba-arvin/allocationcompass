# Product scope

## Product boundary

AllocationCompass is intended to support personal asset-allocation decisions by comparing portfolio scenarios against financial goals, risk preferences, and asset-class trade-offs, with explainable assumptions.

The product boundary is scenario analysis and decision support. It is not described as discretionary asset management, custody, automated trading, or regulated investment advice.

## Capability areas in the product concept

| Capability area | Intended purpose | Documentation status |
|---|---|---|
| Financial-goal context | Consider user-stated goals when comparing allocation scenarios. | Part of the stated product concept; goal definitions and priority remain open. |
| Risk preferences | Include user-stated risk preferences in scenario comparison. | Part of the stated product concept; elicitation and interpretation are undecided. |
| Asset-class trade-offs | Explain differences between scenarios across asset classes. | Part of the stated product concept; supported asset classes remain open. |
| Portfolio-scenario comparison | Compare alternative portfolio allocations under stated assumptions. | Part of the stated product concept; scenario methods are undecided. |
| Explainable assumptions | Make relevant assumptions visible so users can understand comparisons. | Part of the stated product concept; explanation and evidence requirements remain open. |

## Product-level expectations

The concept suggests that scenario comparisons should be:

- grounded in the goals and preferences actually provided;
- clear about which assumptions are being used;
- understandable in terms of relevant asset-class trade-offs;
- explicit about missing, uncertain, or outdated information; and
- presented as decision support rather than as an instruction to invest.

These are product expectations to validate, not measured properties or existing implementation guarantees.

## Non-goals and boundaries

- **Not discretionary asset management.** No authority to manage a user's portfolio is established.
- **Not custody.** No holding or custody of user assets is part of the documented concept.
- **Not automated trading.** No execution of purchases, sales, or rebalancing is established.
- **Not an investment-return promise.** No return, outperformance, or risk-reduction result is guaranteed.
- **Not an established regulated-advice service.** No legal or regulatory classification has been determined.
- **Not a proven deployed product.** This documentation does not establish implementation, customer adoption, production operation, or measured portfolio outcomes.

## Scope still to be resolved

- initial users and supported jurisdictions;
- asset classes and financial instruments in scope;
- definitions and elicitation of financial goals;
- risk-preference categories and interpretation;
- scenario assumptions and comparison criteria;
- treatment of costs, taxes, fees, liquidity, and time horizons;
- data sources, permissions, and user-provided information;
- explanations, limitations, and uncertainty communication; and
- the boundary between education, analytics, and any regulated service.

## Relationship to implementation

This document describes only the product-level scope currently supported by the concept. It intentionally does not prescribe portfolio models, optimization algorithms, databases, market-data providers, account aggregation, APIs, trading interfaces, programming languages, or deployment topology.
