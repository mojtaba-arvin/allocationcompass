# Discovery and validation

## Purpose

This document records questions and proposed validation expectations that remain open for the AllocationCompass product concept. It is not an approved execution plan, investment methodology, architecture, legal assessment, or release gate.

## Users and goals

- Who is the primary intended user?
- Which personal financial goals should be considered in the initial use cases?
- What time horizons and goal priorities matter to those users?
- Which allocation decisions are users currently finding difficult to compare?
- What level of financial knowledge can be assumed, and what explanations are needed?

## Risk preferences and scenarios

- How should user risk preferences be captured and represented?
- How should conflicting goals and risk preferences be handled?
- Which asset classes and financial instruments are in scope?
- What scenario comparisons are most useful to intended users?
- Which assumptions are necessary to make scenarios comparable?
- How should uncertainty and sensitivity to assumptions be communicated?
- Which costs, taxes, fees, liquidity, or other factors need consideration?

## Data, privacy, and permissions

- Which portfolio or financial information will users provide?
- Will any external account or financial-data sources be considered, and under what permissions?
- Who controls each data source, and what rights exist to access and use it?
- What sensitivity classifications, access restrictions, security, retention, and deletion expectations apply?
- What audit information is appropriate for consequential actions or changes?
- Which financial-data and privacy requirements apply in the selected jurisdictions?

## Regulatory and product boundaries

- Is the intended initial product educational information, analytical decision support, or something else?
- Which jurisdictions and user types are in scope?
- What future functionality, if any, could constitute regulated personalized investment advice?
- How will the product avoid implying discretionary management, custody, trade execution, or guaranteed returns?
- What legal or compliance review is needed before making claims about financial advice or regulated services?

## Evaluation and evidence

- Which representative user scenarios should be used to evaluate the product?
- What makes a portfolio-scenario comparison understandable and useful?
- How can assumptions and trade-offs be checked independently?
- What should happen when inputs are missing, malformed, unauthorized, stale, or contradictory?
- Which outcomes can be measured reproducibly, and which require user judgment?
- What evidence would support any future claim about accuracy, performance, risk, or financial outcomes?

## Proposed validation expectations

The product research suggested the following categories as possible checks. They are retained as proposed validation expectations, not approved requirements or evidence of existing implementation.

1. With authorized representative inputs, the described scenario comparison should return the intended decision-support output and record relevant assumptions.
2. Outputs should be traceable to input context and to the applicable versions of scenario definitions, schemas, or calculation rules, once those concepts are defined.
3. Missing, malformed, unauthorized, or stale inputs should be handled explicitly rather than producing fabricated comparisons.
4. Access boundaries should prevent cross-customer data exposure, and sensitive actions should be auditable where relevant.
5. Human review should remain available for consequential financial decisions; no automatic execution or discretionary action is implied by the product concept.
6. Scenario assumptions should be visible enough for users or qualified reviewers to inspect and challenge them.

## Evidence required before claims are made

Do not claim investment returns, outperformance, reduced portfolio risk, suitability, accuracy, regulatory status, or financial benefit without evidence and the appropriate review for the exact claim and context.

Useful evidence may eventually include representative portfolio fixtures, expected scenario comparisons, assumption-sensitivity cases, missing-data and stale-data scenarios, privacy and authorization tests, and feedback from intended users. The exact evidence set and pass criteria have not been selected.

## Decisions intentionally left open

No architecture or implementation decision is established by this document. In particular, it does not choose a technology stack, asset-class universe, jurisdiction, market-data provider, account-aggregation approach, portfolio model, calculation algorithm, database, API, integration pattern, trading functionality, deployment platform, delivery form, or release process.

Those decisions should follow validated user needs, financial-data permissions, the decision-support boundary, applicable regulatory review, and measurable requirements rather than being inferred from this discovery note.
