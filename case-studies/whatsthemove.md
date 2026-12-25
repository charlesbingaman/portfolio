# What's the Move Boston: decide what to do tonight

A web app for picking a night out in Boston. For this hackathon project I built the base app, group plans with voting, friends and invitations, and the demo that runs today.

**Live:** [whatsthemoveboston.com](https://whatsthemoveboston.com) (a demo: no sign-up, and a reload starts it over) · Hackathon project · Plain JavaScript · Node · Vercel · Claude Code

![A group plan called Friday night out, with three options and their votes, above a night model of central Boston](img/whatsthemove/hero.jpg)
*The city is a 3D render. The screen is the real app with demo data. [Map data © OpenStreetMap contributors](https://www.openstreetmap.org/copyright).*

## TL;DR
- **The app:** collect a few options for the evening, let each person vote, and keep the friends you invite in one place.
- **My part:** the base every screen plugs into, login and database at the time, group plans, friends, the landing page and a daily limit on AI cost.
- **The hard part:** a public page that pays for every AI answer needs a ceiling that holds when many requests arrive at once.
- **Today:** a demo. Accounts, shared votes and live AI ideas are switched off. [The last section](#proof-what-was-checked) says what else is not done.

<br>

<img src="img/whatsthemove/page/1-tonight.webp" width="100%" alt="Tonight: a question that needs an answer">

## Tonight: a question that needs an answer

"What should we do tonight?" tends to end with nobody deciding. The app turns it into a short list that can be voted on.

Underneath is a small base that I built first and everything else plugs into:

- **One file per screen.** Each screen registers itself with the base and gets its own area to draw in, so adding one does not mean editing the others.
- **Shared tools.** One way to call the server, to draw an idea card and to show typed text safely.
- **No build step.** Plain HTML, CSS and JavaScript, served as they are written.

<br>

<img src="img/whatsthemove/page/2-plans.webp" width="100%" alt="Plans: add options and vote">

## Plans: add options and vote

![Two phone screens: a plan with vote counts, and an invitation above the add a friend box](img/whatsthemove/phones.jpg)
*The same screens on a phone. Left, a plan. Right, an invitation waiting for an answer.*

A plan is a title, its members and a list of options, and each option holds the names of the people who voted for it. Tapping again takes your vote back. You can type an option or ask the app to suggest some. In the full version, opening an invite link added you to the plan and everyone read the same record from one database. In the demo the votes live in your own browser and the link reaches nobody else.

<br>

<img src="img/whatsthemove/page/3-friends.webp" width="100%" alt="Friends: invite people you know">

## Friends: invite people you know

![The friends screen: add a friend by email, one request waiting, one sent, and a list of four friends](img/whatsthemove/network.jpg)
*Every person on this screen is invented.*

You add someone by email, and they accept or decline. Any saved idea can then be sent to friends as an invitation, which they answer with "I'm in" or "Maybe not". In the demo these requests are simulated: nothing is sent.

<br>

<img src="img/whatsthemove/page/4-budget.webp" width="100%" alt="Budget: a public AI with a ceiling">

## Budget: a public AI with a ceiling

While the AI was on, anyone with an account could make it run, and every run cost money. I capped the whole site at $1 a day.

Checking the total and then calling the model would not have held: requests arriving together would all see room left. So each request first set aside the most it could possibly cost, in a single database statement that checks and adds in one step. After the answer came back, the real cost replaced that figure. A call that timed out kept the full figure, because it might still be billed. If the database could not be reached, the model was not called. Once the day's money was set aside, people got built-in ideas and a note saying why.

I re-ran it for this page with a stand-in for the model: 40 calls at once against a cap with room for 7, and 7 went through. That run used the local file version. The database statement the live site used was not re-run.

<br>

<img src="img/whatsthemove/page/5-demo.webp" width="100%" alt="Demo: what is switched off">

## Demo: what is switched off

The site is now a showcase, so it keeps no accounts and calls no paid AI. A stand-in written in JavaScript answers the same calls the server used to answer, and the server refuses every one of the old addresses.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="img/whatsthemove/page/map-dark.svg"><img src="img/whatsthemove/page/map-light.svg" width="100%" alt="Vercel sends the files. The screens in the browser call a stand-in that answers from memory. The database and the Claude API are switched off."></picture></p>

*Solid lines work today. Dashed lines lead to what was switched off.*

| Works in the demo | Switched off or simulated |
|---|---|
| Adding options and voting, in your browser | Votes shared between people, and invite links |
| Friends and invitations, with invented people | Real requests and invitations |
| Suggested options from a short written list | Ideas written live by Claude |
| Opening the app without signing up | Accounts, passwords and reset emails |

<br>

<img src="img/whatsthemove/page/6-proof.webp" width="100%" alt="Proof: what was checked">

## Proof: what was checked

| What | How it is checked |
|---|---|
| **The server answers no old request** | A test calls sign-up, log-in, plans, ideas and account deletion and expects a refusal with no cookie |
| **Private files stay private** | The same test asks for the secrets file, the server code and the old data file and expects "not found" |
| **The demo starts clean** | The test loads it in a simulated browser, changes things, reloads and expects the starting data again |
| **All of the above** | 23 of 23 checks pass, run for this page |
| **The spending cap held** | 40 calls at once against room for 7, on the local file version only |
| **The browser loads only what it should** | The live site sends a content security policy that blocks outside scripts |

| Not done or not proven | Where it stands |
|---|---|
| **Phone layout** | The row of tabs runs off the side of a narrow screen |
| **The landing page** | It still promises dates, comments, RSVP and live votes, which the demo does not have and in part never had |
| **Button text** | White on the coral to violet buttons is below the usual contrast minimum |
| **Automatic checks** | Nothing runs the tests on its own when the code changes |

### Architecture
```mermaid
flowchart LR
  B[Browser] --> CF[Cloudflare]
  CF --> V[Vercel: static files]
  B --> S[Screens] --> F[Stand-in, in memory]
```
- **One stand-in instead of a rewrite.** The screens still ask the same questions; only the thing answering changed.
- **Refuse, don't hide.** The old addresses answer "gone", so nothing can be signed up for by accident.

### How I built it
I worked with Claude Code, an AI assistant that edits the code. The full version used scrypt password hashes, locked an account after five wrong tries and stored sessions only as hashes; that code is retired with the accounts. The code is private and available on request.

- **I decided** that AI spend gets a hard daily ceiling.
- **I checked** that the ceiling holds when requests arrive together.
- **I removed** accounts, database and AI calls to turn the site into a demo.

---
Screens show the real app, run on my own machine with invented people and plans. The demo banner is hidden and the invite field shows the live address. © 2026 Charles Bingaman.
