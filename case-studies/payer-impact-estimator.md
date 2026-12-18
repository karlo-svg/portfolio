# Payer Impact Estimator

*Built at PHAGE · Live, sign-in only · Demo on request*

**Problem.** There was no fast way to turn incidence and biomarker rates into patient counts by payer, state and health system, so market access and trial feasibility teams were rebuilding the same model in spreadsheets.

**Who it's for.** Pharma and diagnostics market access teams, trial feasibility teams and health system strategy leaders.

**What it does.**
- Takes incidence and biomarker subgroup inputs and breaks the patient population out by payer, state and health system quartile across all US states.
- Adds tabs for predictive coverage, payer behavior lineage and policy signals.
- Produces a one-click executive summary PDF and CSV exports.

**How it's built.** HTML/JS app, Python data preparation, hosted on Cloudflare behind an email sign-in gate. It runs on licensed covered-lives data, which is why the app itself isn't public.

**Screenshots.** Shown on synthetic demo data: generated payers and an illustrative biomarker rate.

![Patient funnel and state map](img/payer-impact-estimator-funnel-map.png)
![Patients by payer](img/payer-impact-estimator-payer-table.png)
