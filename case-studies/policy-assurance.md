# Policy Assurance

*Built at PHAGE · Prototype*

**Problem.** Claims get denied because the documentation doesn't meet payer policy, and nobody finds out until after billing.

**Who it's for.** Health system revenue cycle, clinical documentation integrity and utilization review teams, and the automation partner who would build it into production.

**What it does.**
- A worklist-first app that checks each case against four layers in a fixed order: law, contract, clinical criteria, then payer policy. Every result records which layer decided it.
- A deterministic denial risk score, so the same case always gets the same answer and the reason can be audited.
- A policy copilot, reviewer override with sign-off, an autonomy ladder that controls how much the system can do on its own, and a claim output shaped like an 837.
- A guided walkthrough that takes an evaluator through the key workflows step by step.

**How it's built.** Single-page HTML/JS with a deterministic rules engine. Policy source files are pulled from public payer policies. Six versions, each kept as a rollback point.

**Data.** Patients are synthetic. Example policies are public documents.

**Screenshots.** Synthetic patients, a placeholder payer and placeholder vendors.

![Worklist ordered by denial risk and filing deadline](img/policy-assurance-worklist.png)

![Case detail with denial risk drivers, recommended policy and the annotated note](img/policy-assurance-case-detail.png)
