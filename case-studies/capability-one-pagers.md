# Capability one-pagers and template

*Built at PHAGE · Live · Template is open source: [phageco/one-pager-template](https://github.com/phageco/one-pager-template)*

**Problem.** Health system and life science buyers need to see concrete AI use cases inside their own workflows, and each one-pager was being rebuilt from scratch.

**Who it's for.** Health system executives (operations, nursing, revenue cycle, perioperative, finance, pharmacy, pathology, supply chain, legal, IT) and life science legal teams.

**What it does.**
- A series of one-page workflow maps that place each capability inside the department's end-to-end flow. Examples: a 15-piece health system series (a primer plus 14 workflow maps such as ambient documentation, denials and OR scheduling), a digital pathology map of 21 capabilities across 6 blocks, a 340B program menu, and point-of-care documentation capture.
- A shared template: one CSS layout and a build script that renders the HTML plus an edge-to-edge PDF and flags any page that overflows. This part is public as [one-pager-template](https://github.com/phageco/one-pager-template), with a demo page and no client content.

**How it's built.** HTML/CSS, Node.js and Playwright for rendering, Python for the slide and PPTX versions.

**Screenshots.** Two finished one-pagers. The documentation example uses a synthetic patient.

![Digital pathology capability map](img/capability-one-pagers-digital-pathology.png)

![Point-of-care documentation capture one-pager](img/capability-one-pagers-documentation-capture.png)
