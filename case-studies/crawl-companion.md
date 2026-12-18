# Crawl Companion

*Personal build · Live*

**Problem.** Running a tabletop RPG on paper means slow bookkeeping. Loot, gear, health and combat order live on scraps, and players can't see their own state between turns.

**Who it's for.** A game master and a table of players, each on their own phone, with the GM on an iPad.

**What it does.**
- **Real-time multi-user app:** every device sees the same party, sheets and loot as soon as anything changes. The party is the data boundary, so two groups can share one install.
- **Player side:** build a character, track health and gear, open reward boxes with a game-show reveal, equip and compare items, and see a live party view.
- **GM side:** a battle hub with mob cards and health tracking, one-tap loot and achievement awards, hidden maps, a vault for GM-only content, and an end-of-session journal.
- **Release discipline:** about 70 versions, each archived for rollback and gated by a headless-browser test suite before deploy. Player-facing patch notes and a guided mobile test checklist with pass/fail logging close the feedback loop.

**How it's built.** Single-page HTML/JS on Firebase Hosting, Firestore with security rules (GM-only collections, password-scoped table data, per-person records), anonymous and Google sign-in, Python build scripts and a Node/Playwright test suite. Built with Claude.

**Why it matters.** It's a sandbox for practices I use in product work: a party-scoped data model, role-based views, safe concurrent saves, and test-gated releases.

**Code.** Private. It holds campaign data and summarizes licensed game rules.
