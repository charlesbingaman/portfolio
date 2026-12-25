# Kindred: train once, volunteer at several charities

Kindred is a volunteering marketplace where one training course counts at several charities. Volunteers book shifts with one profile, and charities see who is qualified. I built it with Claude Code as a hackathon project.

**Live:** [kindred-seven-gold.vercel.app](https://kindred-seven-gold.vercel.app) (demo; its sample shifts have dates that run out) · Role: design and engineering · Next.js · Postgres · Claude API

<img src="img/kindred/hero.jpg" width="100%" alt="The Kindred screen after a quiz: Food Safety L1 earned, 14 shifts at 6 charities unlocked for a volunteer who already holds Safeguarding. Below it, a medal reading Food Safety.">

*The screen is the real app showing invented data. The medal is a 3D render. This volunteer already holds the Safeguarding credential, which 4 of the 14 shifts also require.*

## TL;DR

- **The idea:** a volunteer takes a short course once, and every charity that requires it accepts the result.
- **Who it serves:** volunteers who want a shift this week, and coordinators who need to know who may take it.
- **The hard part:** a shared credential is only useful if nobody can fake it or book past it.
- **Kept honest:** quizzes are graded on the server, a test has two people race for the last spot, and the AI can be switched off.
- **Limits:** the charities are invented, and no food safety expert has reviewed the course.

<br>

<img src="img/kindred/page/1-problem.webp" width="100%" alt="Problem">

## Problem: every charity trains you again

Joining an established charity can feel like applying for a job. There is a form, a check, an induction and a course, and the next charity asks for much of it again. Food safety basics do not change between a food bank and a shelter kitchen. Kindred starts from the idea that the course result should travel with the volunteer. A charity posts a shift and says which credentials it needs. The volunteer sees at once which shifts they can book and which course would open the others.

<p align="center">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="img/kindred/page/map-dark.svg">
<img src="img/kindred/page/map-light.svg" width="640" alt="System map: volunteers and charities use the Kindred website, which grades quizzes and counts spots. A database records who holds what. Claude only suggests, and email sends reminders.">
</picture>
<br>
<em>Solid lines are always in use. Dotted lines run only when AI or email is switched on.</em>
</p>

<br>

<img src="img/kindred/page/2-course.webp" width="100%" alt="Course">

## Course: one result, several charities

The demo has five short courses. Food Safety L1 is the one the walkthrough follows, and its lessons cite the FDA Food Code, the CDC and FoodSafety.gov. No food safety expert has signed it off, so I would not use it to train real kitchen volunteers yet. Passing gives the volunteer a credential with a version, a score and an expiry date. When it gets close to expiring, a five question refresher leads with the topics they missed before. For skills that need watching in person, a coordinator can mark a credential as practiced. Anyone with the link can then check the name and the credential on a public page.

<br>

<img src="img/kindred/page/3-shifts.webp" width="100%" alt="Shifts">

## Shifts: what a credential opens

In the demo data, Food Safety L1 is required by 14 shifts across all 6 invented charities. Ten of those need nothing else. The other four also need Safeguarding, which the demo volunteer Maya already holds, so passing one quiz really does open all 14 for Maya. A locked shift names the missing course and links straight to it. After the quiz, the app counts what has opened and offers the list. Once booked, each shift has a group chat for the people on it.

<img src="img/kindred/phones.jpg" width="100%" alt="Three phone screens: a locked shift asking for Food Safety L1, the earned credential with 14 shifts unlocked for a volunteer who already holds Safeguarding, and a shift group chat.">

<sub><b>Locked, earned, joined.</b> The three screens a new volunteer passes through. The count of 14 includes 4 shifts that also need Safeguarding, which this volunteer already holds. Names and messages are invented.</sub>

<br>

<img src="img/kindred/page/4-quiz.webp" width="100%" alt="Quiz">

## Quiz: graded where you can't edit it

A credential that the browser could award to itself would be worth nothing. The answer key therefore sits in a table the app's ordinary database role cannot read, and the server grades each attempt. The Food Safety quiz draws 8 questions from a bank of 30 and needs 7 right. Attempts are rate limited, very fast answers are refused, and a failed attempt has a waiting period before the next one. Booking checks the credential again, so a hidden button is not the only thing in the way. The demo accounts skip the waiting and can fill in the answers, so that a visitor can walk through quickly.

<br>

<img src="img/kindred/page/5-booking.webp" width="100%" alt="Booking">

## Booking: the last spot goes to one person

Two people can tap the last spot at the same moment. Each booking first writes its own row, then takes a spot only if one is left, and is undone if none is. A test sends two volunteers after one spot and checks that exactly one gets it. Another sends five taps from the same person and checks that only one spot is used. A cancellation promotes the first qualified person on the waitlist in the same transaction. On the charity's side, the roster shows who has booked, which credentials they hold and which are about to expire.

<img src="img/kindred/roster.jpg" width="100%" alt="The charity's volunteer roster, with one credential marked as expiring before a booked shift.">

<sub><b>The coordinator's view.</b> A credential that runs out before a booked shift is listed first. Everyone shown is invented.</sub>

<br>

<img src="img/kindred/page/6-ai.webp" width="100%" alt="AI">

## AI: useful, capped and optional

Claude suggests shifts to a volunteer, drafts a shift from one sentence for a coordinator and answers questions inside a lesson. All three go through one function. It sets aside the worst case cost before the call, against a cap of one dollar a day, and settles the real cost afterwards. If AI is switched off, over budget, slow or returns something invalid, a written fallback of the same shape appears. Emails, phone numbers, card numbers and addresses are removed from the text first. Names are not removed. The tests run against a fake client, so they check the guard rails and not the quality of the writing.

<img src="img/kindred/draft.jpg" width="100%" alt="The new shift form. The AI button reports that AI is resting for today, and the title field holds a fallback draft.">

<sub><b>The fallback, on screen.</b> With no AI available, the form still gets a draft and says that AI is resting.</sub>

<br>

<img src="img/kindred/page/7-proof.webp" width="100%" alt="Proof">

## Proof: what is tested and what is not

| Claim | How it was checked |
|---|---|
| 453 tests in 34 files pass | Run for this page on the current code, against a local Postgres. Types and lint were clean too. |
| One winner for the last spot | A test books it for two users at once. |
| New tables and server actions are not left unguarded | A test fails if a table is not on the security list or an action skips the shared checks. |
| AI failures do not break a screen | Tests force each failure with a fake client. |
| Personal data can be exported and erased | Covered by tests. |

| Not done, simulated or unproven | Where it stands |
|---|---|
| Charities, volunteers and shifts | Invented. I have no results from real use. |
| Course content | Written from public sources, not reviewed by an expert. |
| Demo accounts | Skip quiz waiting times and can fill in answers. |
| Database row rules | Reads of user data go through them. Booking, cancelling and grading use the owner connection and check access in code. |
| Redaction before AI | Leaves names in. |
| Terms and privacy pages | Not reviewed by a lawyer. |
| Load | Not load tested. |

One booking, from tap to result:

```mermaid
flowchart TB
    A["Tap Book"] --> B["Signed in, allowed, credential held"]
    B --> C["Write the booking"]
    C --> D{"Spot left?"}
    D -->|yes| E["Take it and confirm"]
    D -->|no| F["Undo the booking"]
```

**How I built it.** I used Claude Code and worked from a written spec and a rules file covering security, the AI fallback and the design system. The rules ask for row rules in the database, a fallback for every AI feature and a demo that can be reset to its starting data. Before a step counted as done, the checks had to pass and the walkthrough had to work in a browser.

---

Screens show the app run on my own machine with invented charities, volunteers and shifts. The medal is a 3D render. The code is private and available on request. © 2026 Charles Bingaman
