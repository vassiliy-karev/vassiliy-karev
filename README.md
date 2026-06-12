# Vassiliy Karev
Senior Data Analyst / Data Lead

Moscow, Russia · jack0karev@gmail.com · [LinkedIn](https://www.linkedin.com/in/vassiliy-karev-5b9ab6215/) · [GitHub](https://github.com/vassiliy-karev)

## Summary
Data Lead / Senior Data Analyst with 5+ years of experience in fintech and banking, specializing in analytical infrastructure, self-service BI, and data team leadership. Expert in Python, SQL, Airflow, and BI tools, with a strong track record of building scalable reporting systems, product metrics frameworks, and AI-ready data foundations. I turn complex data into business impact—helping teams make faster decisions, improve performance, and reduce time to insight.

## Experience

### Raiffeisen Bank — Data Lead                                                                                 
Jan 2026 — Present

<details>
<summary>
Led a 7-person cross-functional data team across analytics, ML engineering, and backend development in Trade Finance, designing an ownership-based operating model where analysts own business domains, ML engineers own project lifecycles, and engineering owns productionization — shifting the team from task execution to domain ownership across sales analytics, ML initiatives, and production integration.
</summary>

**The problem.** A mixed team — 2 data analysts, 3 ML engineers, and 1 senior backend developer, spanning intern to senior level — was at risk of operating in a classic task-execution mode: business requests came in, I translated them into tasks, and people executed. That model does not scale: the lead becomes the bottleneck for context and prioritization, individual contributors do not grow into ownership, and the business receives reports and models instead of owned, evolving capabilities.

**What I designed.** An operating model built on one principle: every person should own something larger than their tasks, scoped to their maturity.

* Domain ownership for analysts. I made the middle analyst responsible for Sales Analytics — not as a report queue, but as a business-facing domain. He shapes the roadmap, identifies reusable analytics products, and proactively proposes improvements. My role shifted from assigning his work to coaching his strategy.
* Lifecycle ownership for ML engineers. With the junior ML engineer, the growth focus is delivery maturity: how to structure a project, define requirements, communicate with stakeholders, and build relationships with business customers — growing from model-builder to someone who can run an ML initiative end-to-end.
* Process ownership for engineering. The senior backend developer owns how ML solutions reach production: deployment approach, image builds, rollout, integration patterns, and technical implementation. I keep his autonomy high and focus our interaction on strategic alignment and prioritization, not implementation.
* My role. Direction, prioritization, and translation of business needs into analytical, ML, and engineering priorities — with deliberately different leadership per person: strategy coaching for the domain owner, delivery mentoring for the junior, and alignment-only interaction with the senior engineer.

**The output/result.** A team where context and initiative no longer route only through the lead: analysts bring roadmaps instead of waiting for tasks, ML projects are driven by engineers from requirements to stakeholder communication, and productionization runs as an autonomous engineering process aligned with product priorities. Ownership expanded across 3 core workstreams: sales analytics, ML initiatives, and production integration.

**Where I’d take it next.** Formalizing the growth path from task executor → project owner → domain owner as an explicit team framework; pairing interns with domain owners for structured apprenticeship; and extending domain ownership to cover the full Trade Finance analytics map so every business area has a named owner.

</details>

<details>
<summary>
Designed the analytical concept for a client–product propensity scoring framework covering an active base of 1,000+ corporate clients across the Trade Finance portfolio (guarantees, letters of credit), enabling data-driven sales prioritization that doubled new-to-product client acquisition from ~200 to ~400 per year.
</summary>


**The problem.** When I joined, client data existed — financials, customs register records, tender participation (44-FZ, 223-FZ), guarantee and LC issuance history — but it was scattered, and the real targeting logic lived in managers' heads. A manager might know that a clothing retailer renting mall space could replace its cash security deposit with a rent guarantee — but that insight reached exactly the clients that one manager happened to think of. There was no systematic answer to "which client, which product, why now."

**What I designed.** A two-layer scoring framework matching method complexity to signal certainty:

- *Deterministic business rules* where domain logic is near-certain: a client in the customs register holds funds in customs accounts — a customs guarantee is an almost guaranteed fit. No model needed; a transparent rule that sales trusts.
- *ML models (logistic regression)* for probabilistic demand: tender participation and cash-reservation patterns predict tender guarantee fit, weighted toward large-ticket clients where a guarantee frees the most trapped cash. For the most uncertain product — payment guarantees — we modeled counterparty relationships and payment patterns to find where a guarantee could replace prepayment.

A key structural insight: tender-related products form a lifecycle chain (bid guarantee → performance guarantee → advance return → warranty), so a single tender event predicts a sequence of product needs with known timing — one signal, multiple offers.

The output went beyond a score: for each client–product pair, the framework estimated suitable commercial terms — expected commission, pricing range, offer conditions — so sales got not just *whom* to call, but *what* to put on the table.

**The result.** Sales managers moved from intuition and static stats to concrete, explainable triggers: this client, this product, this reason, these terms. New-to-product acquisition doubled from ~200 to ~400 clients per year across the 1,000+ active base.

**Where I'd take it next.** Separating propensity from expected value explicitly (rank by P(need) × economics), closing the feedback loop by retraining on trigger→contact→outcome data, and moving from propensity to uplift modeling — targeting clients whom outreach actually persuades, not those who'd convert anyway.

</details>

<details>
<summary>
Designed and led an "AI-ready Data" initiative across the Trade Finance product area, translating 60+ recurring business questions into 15+ reusable data products (dashboards, alerts, analytical marts, Text-to-SQL scenarios) covering ~80% of standard analytical needs — underpinned by a business context layer and usage-based governance that improved data discovery, self-service analytics, and Text-to-SQL readiness.
</summary>

**The problem.** The analytical environment had grown organically: scattered reports, duplicated data marts, and no reliable way to distinguish trusted assets from abandoned ones. Business teams routed recurring questions through analysts as ad hoc requests, and emerging AI-assisted tools (Text-to-SQL) lacked the business context to produce reliable answers. The data was available — but not discoverable, not contextualized, and not connected to business meaning. Storage wasn't the bottleneck; usability was.

**What I designed.** A framework connecting three layers that usually live apart — BI, governance, and AI-readiness:

- *Dashboard Map / data product discovery.* Drawing on my BI background, I ran structured sessions with business and product teams to surface 60+ recurring business questions and the decisions behind them, then defined the core set of data products to answer them — deliberately broader than dashboards: alerting scenarios, Text-to-SQL use cases, analytical marts, reusable metrics, and business-facing views for self-service. The result is a structured map from business question → decision → metric → reusable product, replacing the report-by-request pattern.
- *Context layer for AI and discovery.* I defined the components and construction rules for a semantic layer that lets both humans and LLM-based tools understand the data: what each mart represents, which business process it serves, how entities and metrics are defined, how business terms map to fields, which assets are certified vs. deprecated, and what logic applies when answering business questions. The goal: teach AI systems and analysts to speak the language of the business, not just query tables.
- *Governance as an enabler, not a checklist.* I reviewed and classified 50+ analytical assets using usage monitoring, decommissioned or flagged 20+ unused, duplicated, or low-value ones, and certified 10+ trusted assets — connecting them to the context layer so the same signals that clean the environment also reduce ambiguity for AI-assisted querying.

**The output/result.** A consolidated environment of 15+ governed, documented, business-contextualized data products covering ~80% of standard recurring analytical needs. Business teams answer most recurring questions through dashboards, alerts, and self-service views instead of analyst tickets. By linking certified assets, business definitions, and query logic into the context layer, the initiative reduced ambiguity in AI-assisted analytics and established the foundation for reliable Text-to-SQL — data that is AI-ready, not just AI-compatible.

**Where I'd take it next.** A formal evaluation methodology for Text-to-SQL answer quality (golden question sets, accuracy benchmarks against certified assets); feedback loops from failed AI queries back into context-layer improvements; automated freshness and quality SLAs surfaced in the context layer; and extending the framework beyond Trade Finance as a bank-wide pattern for AI-ready data domains.

</details>
 

### Raiffeisen Bank — BI Analyst / BI Analytics Lead                                                                          
Aug 2023 — Dec 2025
- Bullet 1
- Bullet 2

### Raiffeisen Bank — Intern Data Analyst / Middle Data Analyst
Aug 2021 — Jul 2023


## Skills
**Technical:** Python, SQL

**Other:** Jira, Confluence, Figma

**Languages:** English(B2), Russian(native)
