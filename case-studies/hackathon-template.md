# Hackathon template: one app, a part for each person

A private starting kit for hackathon teams. It gives them one web app with sign-in, a database and capped AI, gives each person a part to build, and checks changes before they go live. I designed and built it with Claude Code.

**Live:** no public link (private starting kit) · Role: design and engineering (solo, built with Claude Code) · JavaScript · Postgres · Claude API · Vercel · GitHub Actions

![A dark app screen with nine notes from a team getting ready to present, above machined blocks labelled Polls, Notes and Your part](img/hackathon-template/hero.jpg)
*The blocks are a 3D render. The screen above them is the real app, run from a clean copy, with demo data.*

## TL;DR
- **What a team gets:** a working web app before anyone writes a line: accounts, saved data, two example pages and an AI connection with a spending limit.
- **Who does what:** every person has their own files. The shared core belongs to the organizer.
- **When someone slips:** automatic checks refuse common mistakes, and a save that fails them online is undone.
- **The AI bill:** $1 a day per site, unless a project setting raises it.
- **How far it has gone:** one app has been made from it, [FirstCall](firstcall.md), by me alone. I have no results from a team yet, and the checks stop accidents, not a determined person.

<br>

<img src="img/hackathon-template/page/1-start.webp" width="100%" alt="Start: two questions and a plan">

## Start: two questions and a plan

In Claude Code, the AI coding assistant, the organizer types `/hackathon`. That loads a written procedure that Claude follows. It asks what we are building and who is on the team, then shows a one-page plan to approve. After that it writes the first pages and a task sheet for each person, and runs scripts that create the code repository, the database and the hosting.

Some work comes first and stays by hand. The accounts on GitHub, Vercel and Neon have to exist, with the Vercel and Neon access keys stored in 1Password. The organizer also pastes in the AI key for each new project.

![The starting app on a laptop screen and on a phone, both showing three demo notes](img/hackathon-template/app.jpg)
*The app before anyone has built anything. A new account already has demo notes, so no page starts empty.*

<br>

<img src="img/hackathon-template/page/2-parts.webp" width="100%" alt="Parts: each person has their own files">

## Parts: each person has their own files

Several people writing one app tend to overwrite each other. Here a single list says which files each role may change. It is read in three places:

- **Before an edit.** Claude is stopped from changing someone else's file and says whose it is.
- **Before a save.** The save script refuses to send it.
- **After a save.** A check on GitHub compares the files with the sender's account.

Pages are put together from fixed layouts, so work by different people still looks like one product. The checks reject a feature that brings its own colors, font sizes, headings or inline styles.

<br>

<img src="img/hackathon-template/page/3-checks.webp" width="100%" alt="Checks: twice before the live site">

## Checks: twice before the live site

A check runs on the laptop before a save leaves it. It runs again on GitHub, and only a pass is sent to the live site.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="img/hackathon-template/page/map-dark.svg"><img src="img/hackathon-template/page/map-light.svg" width="640" alt="How a save reaches the live site: each person's own files, a first check on the laptop, a second check on GitHub, then the live site on Vercel, which uses a Neon database and Claude. A failed save is undone and goes back to its author"></picture></p>

*The dotted line is the way back: a save that fails on GitHub is undone, and its author gets a note saying why.*

The messages are written for someone new to code. These came from a trial on a throwaway copy:

> `public/features/polls.js:117`: writes raw HTML. Use ``ui.render(el, html`...`)`` so user text is always escaped.

> `server/features/polls.js`: looks like it contains an Anthropic API key. Secrets never go in code: the Integrator adds them to the hosting settings.

> Nothing was saved: you changed files that aren't yours: `server/features/notes.js` (belongs to the Integrator (it’s part of the shared core), not your role (Polls))

*"Integrator" is the template's name for the organizer.*

The undo has happened for real once. In FirstCall, a save failed a statistics test, was reversed automatically and never reached the live site.

<br>

<img src="img/hackathon-template/page/4-ai-cap.webp" width="100%" alt="AI cap: a dollar a day">

## AI cap: a dollar a day unless raised

A public demo with AI in it can be clicked by anyone. So before a request goes to Claude, its highest possible cost is set aside in one database step. Requests that arrive at the same moment cannot all slip under the limit.

When the money for the day is used up, or no key is set, the AI returns nothing and the page shows a backup answer instead. Each feature has to write that backup itself; nothing forces it to.

<br>

<img src="img/hackathon-template/page/5-proof.webp" width="100%" alt="Proof: what was run and what is open">

## Proof: what I ran, and what is still open

| What was run on a clean copy | Result |
|---|---|
| **Security tests** for sign-in, data access and the AI limit, with a stand-in for the AI | 36 of 36 passed |
| **Setup scripts** against stand-ins for each outside service, including that no key is printed | 87 of 87 checks passed |
| **The app with no AI key** | Started, took new accounts and showed the example pages |

| Open or not proven | Where it stands |
|---|---|
| **The file rule can be bypassed** | Someone who skips the save script can give themselves the organizer's role in the same change, and the check accepts it |
| **A check can be skipped** | When saves arrive close together, one may go unchecked, and the next person can be blamed for its fault |
| **Keys are not sealed off** | Anyone allowed to save to the repository could change the automation and read the keys it uses |
| **Public or private** | A new project is private unless created public. On GitHub's free plan a private one gets no branch protection and no secret scanning |
| **A real team** | No results from one yet |
| **Setup from start to finish** | Run for this page against stand-ins only |
| **The scheduled AI reviewer** | It has its own $5 daily limit and has never run on a real project |
| **Screenshot check** | It exists, but is not part of the check on each save |

### Architecture
```mermaid
flowchart TB
  L[Laptop: own files, first check] --> G[GitHub: shared code, second check]
  G -->|pass| V[Vercel: live site]
  G -->|fail| U[Save undone, note to author]
  V --> DB[(Postgres on Neon)]
  V --> B[Daily AI budget] --> C[Claude API]
  K[Keys in 1Password] -.used during setup.-> G
  K -.-> V
```
- **Each person sees only what they may.** The limit is written into every database query, and a forbidden item looks the same as a missing one.
- **The host is not connected to the code.** The live site is updated by the automation after the checks, not by every change that arrives.

### How I built it
I worked with Claude Code on the code.

- **I decided** that everyone works on one shared copy with no approval step between people, so nobody waits for a reviewer.
- **I kept it small.** Plain JavaScript with no build step, and a database that runs inside the app on a laptop.
- **I gave up** real separation between teammates. The rules are there to catch mistakes among people who trust each other.

---
Screens show the real app, run on my own machine with demo data. The blocks are a render. The code is private and available on request. © 2026 Charles Bingaman. All rights reserved.
