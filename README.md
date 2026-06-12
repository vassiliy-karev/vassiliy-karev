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
- 
- Bullet 2    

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
