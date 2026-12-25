# PayUp: split the bill, tip included

PayUp is an app for people who share costs: photograph the receipt, tap who had what, add the tip, and everyone sees what they owe. I designed and built all of it.

**Live:** [yopayup.com](https://yopayup.com) (web app, installs on a phone) · Role: product, design and engineering (solo, built with Claude Code) · TypeScript · Next.js · Postgres · Claude API

![A paper receipt with a handwritten tip, next to a phone that shows what each of four friends owes](img/payup/hero.jpg)
*The tip is written on the paper after the bill is printed. The phone shows the same $118.60 split between four friends. The app is real, the people and the restaurant are invented.*

## TL;DR
- **What it does:** splits a restaurant bill dish by dish. It also keeps track of a household's or a trip's other bills, payments that repeat, the shopping list and the chores.
- **Why I built it:** none of the splitting apps I found handled an American receipt well enough, where tax and tip come on top of what you ordered.
- **What the AI does:** it reads the receipt and fills in the form. A person checks the form, and only people can say that a debt is paid.
- **Where the money goes:** straight from friend to friend. PayUp keeps count and never touches it.
- **Where it stands:** live. [The last section](#proof-what-is-tested-and-what-is-not) says what is not proven yet.

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/payup/page/1-dinner-dark.svg"><img src="img/payup/page/1-dinner-light.svg" width="100%" alt="Dinner: Maya pays $118.60 for four friends"></picture>

## Dinner: the bill that started it

In the US, the price on the menu is not the price you pay. Tax is added at the bottom of the receipt. The tip comes even later, by hand, when the receipt is already printed. So when four friends share a dinner, somebody sits there with a calculator, or everyone pays the same and the person with the salad pays for the fish.

I looked for an app that reads the receipt and deals with tax and tip properly. None I found went deep enough. I also wanted shared bills, payments that repeat, the shopping list and the chores in one place, because the same people share all of them.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="img/payup/page/map-dark.svg"><img src="img/payup/page/map-light.svg" width="720" alt="Six steps: Maya photographs the receipt, PayUp's AI fills in the form, Maya checks it and saves, friends see what they owe, they pay Maya outside PayUp, Maya confirms it arrived"></picture></p>

*The photo goes to an AI model and comes back as a filled-in form. The money in step 5 moves through whatever the friends already use.*

![Three phones: a flat's balance and bills, a shopping list sorted by aisle, and chores that take turns](img/payup/phones.jpg)
*The same friends as flatmates. The shopping list sorts itself by aisle, and chores take turns.*

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/payup/page/2-receipt-dark.svg"><img src="img/payup/page/2-receipt-light.svg" width="100%" alt="Receipt: AI reads it, Maya adds the $18 tip"></picture>

## Receipt: read the paper, then add the tip

![The receipt is scanned, each dish goes to the person who ate it, and typing the tip changes all four amounts](img/payup/receipt.webp)
*Watch the four amounts when the tip is typed. The app is real. The answer from the AI is a stand-in I wrote for this demo.*

- **Dishes first.** Every dish starts as shared by everyone. You tap the people who had it. A plate for the table stays shared.
- **Tax and tip follow the food.** They are divided in proportion to what each person ordered, never evenly. Theo had the sea bass, so he carries $5.97 of the tip. Jonas had the salad and carries $3.03.
- **The tip stays open.** The tip field sits right above the four amounts, and each keystroke works them out again. That is there because the tip is often on a different piece of paper than the dishes.
- **Doubts are marked.** The model lists the fields it isn't sure it read correctly, and the form marks those in red.

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/payup/page/3-sentence-dark.svg"><img src="img/payup/page/3-sentence-light.svg" width="100%" alt="Sentence: one typed sentence works too"></picture>

## Sentence: no receipt, one line of text

![A typed sentence fills in the form, the shares appear, and the saved bill shows four amounts](img/payup/entry.webp)
*A grocery bill this time: three shares for Maya, two each for Theo and Priya, one for Jonas. The AI's answer is a stand-in here too.*

The model has to answer in fixed fields and is told never to guess an amount. It picks people from a list, and PayUp drops anyone who isn't in the group. It can still misread a number, so the result is a draft.

**The spending limit that could be passed.** Each reading costs me money, so one person can cause at most $1 of AI cost per 30 days, and everyone together $25. The first version checked the total, called the model and then added the cost. Many requests at the same moment would all have seen the same total, and all of them would have passed. I found that in an audit of my own code. Now the highest possible price is set aside in one database step before the call and corrected afterwards.

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/payup/page/4-split-dark.svg"><img src="img/payup/page/4-split-light.svg" width="100%" alt="Split: everyone pays for what they ate. Maya $31.58, Theo $39.32, Priya $27.72, Jonas $19.98"></picture>

## Split: every cent has to go somewhere

Split $53.74 between 13 people and each owes $4.1338. An early version gave twelve people $4.13 and the last one $4.18. The total was right, but the split wasn't fair. Now the leftover cents go out one at a time: five people pay $4.14, eight pay $4.13.

**The bill that would have shrunk.** Early itemized bills stored the total, but not the tax and tip inside it. When you opened one to edit it, the form added up the dishes and came out $7.28 short. Saving would have erased that from what people owed. The form now puts the difference back as tax. Nobody's share changes, because tax and tip are divided by the same rule, and a test holds exactly that.

<!-- LEAD: yen sentence. Set to fixed or open once PayUp pull request 176 is decided. -->
**Yen are not exact yet.** Shares are rounded to hundredths, so 1,000 yen between three people shows 333 three times, and one yen is missing.
<!-- LEAD: end of yen sentence -->

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/payup/page/5-currency-dark.svg"><img src="img/payup/page/5-currency-light.svg" width="100%" alt="Currency: euros and pounds stay separate"></picture>

## Currency: never add euros to pounds

![Bills from a trip, five in euros and one in pounds, next to one balance in dollars](img/payup/currency.jpg)
*A trip to Lisbon. Each bill stays in the currency it was paid in. Only the balance is converted, for the person looking.*

Several screens once got this wrong. One added different currencies together, another silently left some out, and each number looked plausible. Now debts are kept per currency and converted only for display, in one place. If there is no exchange rate, the amount is shown as not converted. It is never counted one to one.

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/payup/page/6-settle-dark.svg"><img src="img/payup/page/6-settle-light.svg" width="100%" alt="Settle: Theo and Priya have paid Maya back, Jonas still owes $19.98"></picture>

## Settle: fewer payments, and someone who says it arrived

PayUp adds up what each person owes and is owed, then matches the largest debt with the largest credit until nothing is left.

![Two payments with their reasons: €73.23 to Ines and £9.50 to Priya](img/payup/settle.jpg)
*Maya owes Ines €116.20, and the others owe Maya €42.97 between them. One payment of €73.23 covers both. The pounds stay a separate payment.*

- **Fewer, not always the fewest.** In some groups a cleverer match would save one more payment. I kept the method that is easy to explain.
- **The person who is owed has the last word.** By default "I paid" stays pending and changes no balance until they confirm it.

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/payup/page/7-claude-dark.svg"><img src="img/payup/page/7-claude-light.svg" width="100%" alt="Claude: AI enters bills, people confirm payments"></picture>

## Claude: it can enter a bill, not settle one

PayUp also connects to Claude, the AI assistant, so I can ask it what I owe or tell it to add a bill. It has entered real expenses for me on the live app. The connection uses the Model Context Protocol (MCP), a standard way to give an assistant tools.

| Claude can | Claude can't |
|---|---|
| Read groups, balances, bills and chores (7 tools) | Settle a debt or confirm a payment |
| Add bills, groups, chores and repeating payments, and invite people (10 tools) | Mark a chore as done |
| Act only in groups you belong to | Add anyone directly: an invitation waits until the person accepts |

Nobody can switch the right-hand column on. Those tools don't exist, and a test fails if one appears. A runaway assistant also meets limits, such as 40 bills a day.

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/payup/page/8-proof-dark.svg"><img src="img/payup/page/8-proof-light.svg" width="100%" alt="Proof: checked, nobody owes anything"></picture>

## Proof: what is tested and what is not

| What | How it is held |
|---|---|
| **Shares add up to the bill** | Tests on every way to split, including the 13 people |
| **Balances agree** | Calculated in TypeScript and in SQL, and a test compares the two on a real Postgres |
| **Currencies stay apart** | Tests for display and for settling, including a currency without a rate |
| **Claude's tools** | A test lists all 17 by name and checks that none can settle, confirm or complete. Real use: confirmed by me |
| **Five languages** | 2,153 texts in each, and a check that fails if one is missing |
| **All unit tests, run for this page** | 781 of 783 passed on my Mac. One of the other two passes on a newer Node version, the other needs the hosted database's driver |

| Not done or not proven | |
|---|---|
| **How often receipts are read correctly** | Not measured. That is why a person checks the form |
| **Many users at once** | No load test yet |
| **Live updates** | A change by someone else appears when the page reloads |

### Architecture
```mermaid
flowchart LR
  P[Browser or installed web app] --> CF[Cloudflare]
  A[Claude, over MCP] --> CF
  CF --> N[Next.js on Vercel]
  N --> S[Split, balances, settling]
  S --> DB[(Postgres on Neon)]
  N --> R[(Private receipt storage, R2)]
  N --> H[Claude Haiku: reads receipts and sentences]
  N --> F[Exchange rates, two sources]
  N --> M[Email, in the reader's language]
```
- **Balances are never stored.** They are worked out from bills and confirmed payments each time. No saved total can go stale.
- **Receipts are private.** Files are checked by their first bytes, not their name, and never get a public address.

### How I built it
I made the product and design decisions and worked with Claude Code on the code. Type checks, unit tests and a production build run on every pull request that touches code.

- **I decided** that no AI may settle a debt. The drafts, the confirmations and Claude's tools all follow from that.
- **I checked** who can call what. My audit found twelve server functions that trusted whoever called them. Each one now checks, and a test reads the code and fails if a new one doesn't.
- **I removed** the sound effects. They were built because they were the last item on a list, not because anyone wanted them.

---
Screens show the real app with invented people, places and amounts, running on my own machine. The receipt is drawn, and both films use a stand-in for the AI's answer. The code is private and available on request. © 2026 Charles Bingaman. All rights reserved.
