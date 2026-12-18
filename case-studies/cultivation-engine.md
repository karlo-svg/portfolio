# Cultivation Engine and lead data system

*Built at PHAGE · Engine: prototype · Data system: live*

**Problem.** Leads were scattered across CRM exports, inboxes, LinkedIn and event lists. Nobody could see who was owned or already contacted, so some people were over-touched and send lists took hours to build.

**Who it's for.** A small business development team with more than one sender.

**What it does.**
- **Cultivation Engine:** a shared, game-style board of every actionable contact by stage. Owners claim and queue leads; the board enforces rest periods and caps, runs pre-flight checks against the CRM and exports send lists.
- **Contact system:** one deduplicated contact file with source, relationship and do-not-contact flags, and a ledger with one row per send. Every list and export is checked against both.
- **Weekday sync:** applies board actions back to the contact file behind guards, pulls new CRM email, rebuilds the board's data with QC and queues CRM updates for approval.
- **Supporting tools:** an attendee matcher, an industry tagger, an email-format finder, a resend checker and a daily email-authentication (DMARC) review.

**How it's built.** Python, CSV/XLSX, CRM and drive connectors, scheduled tasks, and a Claude artifact app with a shared database.

**Data.** Real contact data never leaves the private repo. Screenshots use a scrubbed sample seed.

**Open source.** [attendee-matcher](https://github.com/phageco/attendee-matcher) · [industry-tagger](https://github.com/phageco/industry-tagger)
