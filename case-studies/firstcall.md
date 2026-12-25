# FirstCall: solving a customer's problem in one call

FirstCall is a training app for a phone company's call agents. They practice hard calls on a customer played by AI, and managers see what fewer hand-offs could be worth. I designed and built it alone.

**Live:** [firstcall-psi.vercel.app](https://firstcall-psi.vercel.app) (demo with invented data, one click, no sign-up) · Role: product, design and engineering (solo, built with Claude Code) · JavaScript · Node · Postgres · Claude API

![A phone bill with $186 of roaming charges, next to the practice call where the customer agrees to pay $50](img/firstcall/hero.jpg)
*The bill and a practice call about it, in the real app. Maria and the phone company are invented, her replies here are scripted rather than AI, and [PIN] and [DOB] mark details the app blacked out.*

## TL;DR
- **The problem:** a caller gets passed from one agent to another. At the invented phone company, that happens on 24% of calls.
- **The practice:** an agent takes the call with the account and buttons they would have at work, then gets a score.
- **The case for change:** a model, meaning a calculation from invented inputs, says training alone could fix 43% of the avoidable hand-offs. The rest need new rules, tools and call routing.
- **The safeguards:** card numbers, PINs and similar details are blacked out of calls and notes before they are saved. Names, account numbers and ZIP codes are not.
- **Where it stands:** a live demo. Nothing yet shows that it changes real calls. [The last section](#proof-what-is-tested-and-what-is-not) says what else is not proven.

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/firstcall/page/1-call-dark.svg"><img src="img/firstcall/page/1-call-light.svg" width="100%" alt="Call: Maria calls about a $186 bill"></picture>

## Call: the bill that starts it

Maria has come back from her sister's wedding in Mexico to $186 of roaming charges. Her plan doesn't include roaming and nobody told her. She isn't asking to leave. She wants it to be fair.

This page follows her from start to end. She is one of the practice calls in the app, and everything about her is made up. So is Northwind Telecom, the phone company she is calling. A workshop for a large telecommunications company was behind this project.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="img/firstcall/page/map-dark.svg"><img src="img/firstcall/page/map-light.svg" width="720" alt="Six steps: an agent takes Maria's practice call, her card and PIN are blacked out, Claude plays Maria, the app scores the call, the words stay with the agent, teammates see only the score"></picture></p>

*One practice call. Step 3 uses Claude only while the day's AI budget lasts. After that, scripted replies take over.*

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/firstcall/page/2-transfer-dark.svg"><img src="img/firstcall/page/2-transfer-light.svg" width="100%" alt="Transfer: the agent passes Maria on"></picture>

## Transfer: why callers get passed on

In Northwind's numbers, only 66% of calls are solved the first time. Hand-offs have five causes. In four of them the agent doesn't know the fix, isn't allowed to apply it, can't reach the tool, or follows a rule that forces the hand-off. The fifth, a case that really needs a specialist, is the only good reason.

![A table of transferred calls by type of call and by cause](img/firstcall/diagnose.jpg)
*Read across a row to see why one kind of call gets passed on. The shares behind these numbers are invented inputs. No real calls were analyzed.*

In the story, agents used to send callers like Maria to the billing department. The fix was to add Travel Pass, a daily roaming add-on, back to the start of the trip, and they weren't allowed to.

That is why the answer isn't only training. Training can teach a fix, but it can't give an agent permission or a tool. So the app sizes four changes separately: training, more authority with fewer forced hand-offs, more tools on the agent's screen, and better routing of the calls that do need a specialist.

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/firstcall/page/3-money-dark.svg"><img src="img/firstcall/page/3-money-light.svg" width="100%" alt="Money: passing Maria on costs money"></picture>

## Money: what a hand-off costs, and what a fix is worth

A hand-off costs a second agent's minutes, sometimes a repeat call, and sometimes the customer. The app turns that into money. Every input is marked as company data (invented here), my assumption, or a published benchmark. The four benchmarks match [SQM Group's research on solving calls the first time](https://www.sqmgroup.com/pdf/FCRWhitepaperPart2.pdf).

With the middle set of assumptions, the model says the changes are worth $25.7M a year, or $56.4M over three years after their cost. With the cautious set, $16.7M over three years. These are modeled results, not savings anyone has made.

![A chart of how much each input moves the three-year value](img/firstcall/case.jpg)
*Each bar moves one input by 20%. In this model the case holds unless the changes deliver less than 8% of what was planned, which says as much about the assumptions as about the changes.*

More authority isn't free. A higher limit on bill credits means fewer hand-offs and more money given away.

![A slider for the credit limit set to $200, with the net value below zero](img/firstcall/whatif.jpg)
*In the model, the net value is highest at a $150 limit and turns negative at $200.*

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/firstcall/page/4-practice-dark.svg"><img src="img/firstcall/page/4-practice-light.svg" width="100%" alt="Practice: agents practice with an AI Maria"></picture>

## Practice: the call before it is real

![An agent apologizes, checks who is calling, backdates the roaming add-on and ends the call with a score](img/firstcall/call.webp)
*Watch the charges drop to $50 once the add-on is backdated. Replies, suggestions and score here come from scripts and simple rules, so that no paid AI was used.*

The agent types or speaks. With voice, the browser turns speech into text, and its maker may process the audio. The screen has the account and the bill, and buttons with real limits: nothing changes until identity is checked, and credits above the limit are blocked.

<table><tr>
<td width="50%"><img src="img/firstcall/copilot.jpg" width="100%" alt="A suggested next step with wording the agent can use"></td>
<td width="50%"><img src="img/firstcall/debrief.jpg" width="100%" alt="A score of 86 with six skills"></td>
</tr><tr>
<td><sub><b>Help during the call.</b> The assistant suggests one next step, inside the same limits as the agent.</sub></td>
<td><sub><b>A score after it.</b> Solved on the first call, with six skills rated.</sub></td>
</tr></table>

With AI on, Claude plays the customer, suggests steps, rates how the agent listened and took charge, and writes what to say instead. In a practice call, whether the problem was solved is never the AI's opinion. The code reads it from what the agent actually did.

Three things make it safe to leave a demo like this open:

- **A spending cap.** AI costs for the whole site stop at $1 a day. The highest possible price of a call is set aside before it runs, so many requests at once cannot slip past.
- **A plan for no AI.** When the budget is used up, every AI feature has a scripted or rule-based stand-in.
- **Separate guests.** Each visitor gets a private demo account, and what a guest writes is hidden from everyone else.

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/firstcall/page/5-test-dark.svg"><img src="img/firstcall/page/5-test-light.svg" width="100%" alt="Test: try it on some teams first"></picture>

## Test: how I would find out if it works

A score in practice proves nothing about real calls. So the app lays out a trial: two teams get the training, two similar teams don't yet, and only the difference between how the two groups change is counted. Anything that would have happened anyway, such as a quiet season, cancels out.

It also works out how many agents the trial needs: 81 in each group to notice a gain of three points in calls solved first time. SQM's research says only 5% of call centers improve that figure by 5% or more in a year, so a promised jump deserves to be tested before every site gets it.

![Charts comparing trained and untrained teams week by week, marked Simulated](img/firstcall/program.jpg)
*No trial has run. This readout is simulated to show how the result would be read, and the app labels it that way.*

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/firstcall/page/6-proof-dark.svg"><img src="img/firstcall/page/6-proof-light.svg" width="100%" alt="Proof: solved, Maria pays $50 and not $186"></picture>

## Proof: what is tested and what is not

| What | How it is checked |
|---|---|
| **Maria's call** | An automated test plays it: check identity, backdate the add-on, end the call. It must count as solved |
| **Typed and spoken calls** | The same test plays both and requires the same score |
| **Blacked-out details** | Tests send card numbers, PINs, phone numbers, emails and more, and check none is stored |
| **Spending cap** | Tests fire requests at the same time and check the total stays under the limit |
| **Guests** | A test checks that nothing a guest writes is shown to other users |
| **Cause numbers** | A test checks that the table adds up to the 24% headline |
| **All of these, run for this page** | 42 of 42 tests passed on my Mac, with no AI key |

| Not done or not proven | |
|---|---|
| **Real use** | No real agents, calls or customers. "Recorded calls" in the app are sample texts |
| **Quality of the AI** | Not measured. The app has a screen for human reviewers to score the same calls, and it is empty |
| **Personal details** | Names, account numbers and the city and ZIP code after a street are not blacked out |
| **Private scores** | The app's own trust policy calls practice scores private. They aren't yet: any signed-in user can read a member's scores |
| **Money and trial** | Every amount is modeled from assumptions and invented data. The trial is simulated |

### Architecture
```mermaid
flowchart TD
  B[Browser] --> S[Node server]
  S --> R[Black out personal details]
  R --> C[Claude API]
  R --> D[(Postgres)]
  S --> M[One model for every money figure]
```
- **No framework and no build step.** The browser gets plain JavaScript, and the charts are drawn by the app's own code.
- **One model, several screens.** The business case and the one-page summary for managers call the same function, so changing an assumption changes both.
- **Data rules live in the database query.** A request for someone else's private record looks the same as one for a record that does not exist.

### How I built it
I built it with Claude Code on my [hackathon template](hackathon-template.md), which supplied sign-in, the security basics and the design system.

- **What the AI may judge in practice:** tone and wording, never whether the problem was solved.
- **What I label:** invented data, assumptions and simulated results say so on screen.
- **What checks a change:** tests, safety rules and a scan for secrets check what is pushed, and a change that fails them is undone automatically.

---
The phone company, its numbers, its customers and its agents are invented. Screens show the real app, run on my own machine without paid AI. The bill is drawn. The code is private and available on request. © 2026 Charles Bingaman. All rights reserved.
