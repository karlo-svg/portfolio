# Crawl Companion

*Personal build · Live for a private group · Code is private*

**Problem.** When a group shares one fast-changing set of records, paper falls behind. People can't see their own status, and one person ends up doing all the bookkeeping. Here the group is a tabletop game night, which made it a low-stakes place to practice a real product cycle.

**Who it's for.** One host and a table of players, each on their own phone.

**What it does.** Everyone sees the same live records as soon as something changes. Players manage their own character. The host runs the session and keeps some information hidden until it's time to reveal it.

**What it was practice in.**

- **Ideation to deliverable.** It went from a paper problem to an app a group uses, reworked after each round of play testing.
- **Roles and permissions.** The database decides who can read or change each record, so hidden information stays hidden even if someone goes around the screen. Those rules have their own tests.
- **Safe releases.** Each change runs through automated tests. If they pass, the live data is backed up before the new version goes out, and a restore tool has been tested.
- **Privacy by default.** Sign-up alerts say that someone joined and never include a name or email.
- **Building with AI.** I set the direction, play tested and made the calls, with Claude as the coding partner.

```mermaid
flowchart LR
  idea["Idea or<br/>play-test note"] --> build["Build<br/>with AI"]
  build --> tests["Automated<br/>tests"]
  tests -- fail --> build
  tests -- pass --> backup["Back up<br/>live data"]
  backup --> release["Release"]
  release --> play["Used at<br/>the table"]
  play --> idea
```

**How it's built.** A web app on Firebase, with Firestore for live data, sign-in by Google or verified email, and GitHub Actions for testing and release. Browser tests use Playwright.

**Why the code is private.** The repo includes a real group's records and summaries of published game books that aren't mine to republish.

**Screenshots.** A test build with an invented player.

<img src="img/crawl-companion-player-view.webp" width="300" alt="Phone view of a player's inventory, with slots to fill and a prompt showing what still needs sorting">
