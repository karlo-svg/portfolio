# CRM Pipeline Playbook

*Built at PHAGE · Live*

**Problem.** One founder was running three different sales motions at once: life-science research services, an AI-governance shared-services offer, and channel-partner placements on retainer. Follow-ups lived across email, a spreadsheet and chat threads, and things slipped.

**Who it's for.** Founders and small teams selling several offers out of one entry-level CRM, who open the CRM rarely and catch up in batches.

**What it does.**
- Fits three business lines into a two-pipeline CRM plan: one pipeline for channel partners, and one shared pipeline for the other two lines, split by a custom "business line" field.
- Models channel partnerships in two layers: one retainer deal per vendor, plus one deal per vendor-to-account placement, so every introduction is tracked to an outcome.
- Makes CRM tasks the single follow-up list, with one rule: every open deal carries a dated next-step task.
- Gives an AI assistant a written skill for slotting work into the CRM the same way every time: pick the line, search before creating, change only what was asked, flag any guessed date or stage.
- Separates lead generation from active pipeline with a clear handoff rule, so nobody in a live conversation gets a cold campaign.

**How it's built.** HubSpot Sales Hub Starter (deal pipelines, custom properties, tasks), the HubSpot connector for Claude, and a Claude skill written in Markdown. Forecast reporting is not built yet.

**Diagram.** Both pipelines, the retainer and placement model, and the slotting rules. All deal names are made up.

![Two-pipeline CRM structure with retainer and placement deals](images/crm-pipeline-playbook-diagram.svg)
