# Campaign Journal

*Personal build · Prototype engine, one live instance*

**Problem.** Tabletop session recaps tend to be plain notes nobody rereads. An in-character diary is far more fun for the table, but hand-building one per campaign doesn't scale.

**Who it's for.** Tabletop RPG players and game masters.

**What it does.** A data-driven publishing engine: one JSON file becomes an illustrated, handwritten-style journal with a two-page spread, multiple character "hands", clickable enclosures (sealed letters, tickets, torn scraps, sketches), deep links to every page and enclosure, optional side sections such as recipes or patent-style invention drawings, and an interactive ink creature that follows the pointer. A live instance, written in one character's voice, is updated after each session and read by a real gaming table.

**How it's built.** A single self-contained HTML file: vanilla JavaScript, CSS custom properties, inline SVG and canvas, with Google Fonts as the only dependency. A small Python script generates the SVG drawings. Content is plain JSON, so new entries are drafted with Claude and dropped in without touching the markup.

**Code.** [karlo-svg/campaign-journal](https://github.com/karlo-svg/campaign-journal)

**Status.** Prototype engine; the live instance stays private because it retells the GM's setting.

**Screenshots.**

![Demo spread with placeholder content](https://raw.githubusercontent.com/karlo-svg/campaign-journal/main/docs/img/demo-spread.png)
