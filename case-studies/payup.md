# PayUp: shared bills, split to the cent

PayUp keeps track of who owes whom for people who live, travel or eat together. You type a sentence, check the draft, and the bill is split.
I did the product, the design and the engineering.

**Live:** [yopayup.com](https://yopayup.com) (web app, installs on a phone) · Role: product, design and engineering (solo, built with Claude Code) ·
TypeScript · Next.js · Postgres · Claude API · Model Context Protocol

![PayUp on a desktop and a phone, in front of a bill divided into four blocks of color](img/payup/hero.jpg)
*The wall behind the app is the first bill in its list: $53.74 of groceries, as wide as each person's share. Real app, invented people and amounts.*

## TL;DR
- **What it does:** one place for a household's or a trip's bills, with five ways to split them, plus chores, recurring payments and a shopping list. It knows 162 currencies and speaks five languages.
- **The hard part:** money that adds up. Leftover cents and mixed currencies both have wrong answers that look right.
- **Where AI stops:** one model turns words or a receipt into a draft. Your own assistant can file bills through 17 tools. Neither can mark a debt as paid.
- **What AI may cost:** $1 a person and $25 for the whole platform per 30 days, set aside before each call is made.
- **Where it stands:** live. Currencies without cents are not split exactly yet, and [the last table](#proof-what-is-tested-and-what-is-not) lists what is unproven.

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/payup/page/1-bill-dark.svg"><img src="img/payup/page/1-bill-light.svg" width="100%" alt="Bill: $53.74, paid by one person and not divided yet"></picture>

## Bill: one amount that everyone has to agree on

Maya pays $53.74 for groceries. Four people live in the flat, she had guests, and by the weekend nobody remembers who owes what.

This page follows that bill. In each heading, orange is Maya's block. **Filled** means owed, **empty** means paid back, and **dashed** means waiting for a person.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="img/payup/page/map-dark.svg"><img src="img/payup/page/map-light.svg" width="640" alt="Map: a draft becomes a bill, bills become balances, balances get settled. A model writes drafts, your assistant files bills and reads balances, and only people save drafts and settle"></picture></p>

*The four blocks are PayUp. Orange is what only a person does, thin lines are machines, and the dotted line is the money, which never passes through PayUp.*

![Three phone screens: a flat's balance and bills, a shopping list, and chores that take turns](img/payup/phones.jpg)
*The same flat on a phone. The shopping list sorts itself by aisle, and chores move to the next person.*

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/payup/page/2-entry-dark.svg"><img src="img/payup/page/2-entry-light.svg" width="100%" alt="Entry: the $53.74 as a dashed draft, waiting for a person to save it"></picture>

## Entry: a sentence becomes a draft

![A typed sentence fills in the form, the shares appear, and the saved bill shows four amounts](img/payup/entry.webp)
*Three shares for Maya, two, two and one. The app is real. The model's answer is a stand-in I wrote for the demo.*

- **The model fills in a form.** Claude Haiku answers with fixed fields and is told never to guess an amount. People come back as IDs, and an ID from outside the group is dropped.
- **It can still be wrong.** A misread amount can land in the draft. That is why it is a draft, and why a person saves it.
- **Receipts work too,** as a photo or PDF. The file's first bytes decide what it is, not its name.

**Paying for the call.** A limit that checks the total, makes the call and then adds the cost has a hole: requests that arrive together all see the same total, and all pass. PayUp takes the worst-case price out of the budget before the call, in one database statement, and corrects it afterwards. If the call fails, the estimate stays. The count may be too high, never too low.

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/payup/page/3-split-dark.svg"><img src="img/payup/page/3-split-light.svg" width="100%" alt="Split: $53.74 in shares of 3, 2, 2 and 1, which is $20.15, $13.44, $13.43 and $6.72"></picture>

## Split: where the last cent goes

Split $53.74 between 13 people and each owes $4.1338. An early version gave twelve people $4.13 and the last one $4.18. The total was right and the split wasn't fair. Now the leftover cents go out one at a time: five people pay $4.14, eight pay $4.13.

![A dinner bill: on the left each dish is assigned to a person, on the right what each of the four owes](img/payup/receipt.jpg)
*Tap who had what. Tax and tip follow what each person ate, so Theo's sea bass carries more of both than Jonas's salad.*

**Editing was harder than splitting.** Two failures, both now covered by tests:

- **A bill that would have shrunk.** Early itemized bills stored their total but not the tax and tip inside it. The edit form added up the lines and came out $7.28 short, so saving would have erased that from what people owed. The form now puts the difference back as tax. That changes nobody's share, because tax and tip are divided by the same rule.
- **A 3 to 2 split that reopened as equal.** Only the amounts were stored, not the weights. PayUp now works the weights out from the amounts, and saving an untouched bill changes nothing.

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/payup/page/4-currency-dark.svg"><img src="img/payup/page/4-currency-light.svg" width="100%" alt="Currency: bills of $53.74, €74.50 and £38.00 stand apart and are never added together"></picture>

## Currency: never add dollars to euros

![A trip to Lisbon in dark mode, with bills in euros and one in pounds, and the balance in dollars](img/payup/currency.jpg)
*Each bill stays in the currency it was paid in. Only the balance at the top is converted, for the person looking.*

Several screens once got this wrong. One added up different currencies as if they were the same, another silently left some out. Each number looked plausible.

Now debts are kept per currency, and conversion happens only for display, in one place. Without an exchange rate, an amount is listed as not converted. It is never counted one to one.

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/payup/page/5-settle-dark.svg"><img src="img/payup/page/5-settle-light.svg" width="100%" alt="Settle: two shares are paid back and empty, $6.72 is still owed"></picture>

## Settle: fewer payments, and someone who says it arrived

Smart Settle adds up what each person owes and is owed, then matches the largest debt with the largest credit until nothing is left. One payment can replace several debts.

![Two payments with their reasons: €73.23 to Ines and £9.50 to Priya](img/payup/settle.jpg)
*Maya makes one payment in euros and one in pounds. Each says why it is that amount.*

- **Fewer, not always the fewest.** In some groups a cleverer match would save one more payment. I kept the method that is easy to explain.
- **Pounds don't cancel euros.** That can cost an extra payment, but nobody's debt depends on today's exchange rate.
- **The person who is owed has the last word.** By default "I paid" stays pending and moves no balance until they confirm it.

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/payup/page/6-claude-dark.svg"><img src="img/payup/page/6-claude-light.svg" width="100%" alt="Claude: the bill is filed, and three paybacks are dashed because only a person can confirm them"></picture>

## Claude: it can file a bill, not settle one

PayUp has a connector, so you can ask Claude what you owe the flat or tell it to add the electricity bill. It uses the Model Context Protocol (MCP), with PayUp's own sign-in.

| Claude can | Claude can't |
|---|---|
| Read circles, balances, bills, chores and what is due (7 tools) | Settle a debt or confirm a payment |
| Add a bill, a circle, chores and recurring payments, and invite people (10 tools) | Mark a chore as done |
| Act only in circles you belong to | Add anyone directly: an invitation waits until the person accepts |

Nobody can switch the right-hand column on: those tools don't exist, and a test fails if one appears. A runaway assistant also meets limits, such as 40 bills a day and no bill above 500 in its own currency.

**The connection that went silent.** Claude signed in, and then no call ever arrived. PayUp's logs were empty because a Cloudflare rule against AI crawlers also blocked Claude acting for a real user. The fix was one narrow exception. PayUp now also logs accepted requests, so silence means that nothing arrived.

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/payup/page/7-proof-dark.svg"><img src="img/payup/page/7-proof-light.svg" width="100%" alt="Proof: $0.00 owed, closed with PayUp's mark"></picture>

## Proof: what is tested and what is not

| What | How it is held |
|---|---|
| **Shares add up to the bill** | Tests on every split method, including the 13-person bill |
| **Balances agree** | Calculated in TypeScript and in SQL, and a test compares the two on a real Postgres |
| **Currencies stay apart** | Tests for display and for Smart Settle, including a currency without a rate |
| **Claude's tools** | A test lists all 17 by name and checks that none can settle, confirm or complete |
| **Five languages** | 2,153 texts in each, and a check that fails if one is missing |
| **All unit tests, run for this page** | 781 of 783 passed on my Mac. One of the other two needs a newer Node version, where it passes. The other needs the hosted database's driver |

| Not done or not proven | |
|---|---|
| **Currencies without cents** | Shares are rounded to hundredths, so 1,000 yen between three people shows 333 three times and one yen is missing |
| **A real expense filed by Claude on the live app** | Covered by tests only |
| **Many users at once** | No load test yet |
| **Live updates** | A change by someone else appears when the page reloads |

### Architecture
```mermaid
flowchart LR
  P[Browser or installed web app] --> CF[Cloudflare]
  A[Claude, over MCP] --> CF
  CF --> N[Next.js on Vercel]
  N --> S[Split, balances, Smart Settle]
  S --> DB[(Postgres on Neon)]
  N --> R[(Private receipt storage, R2)]
  N --> H[Claude Haiku: drafts only]
  N --> F[Exchange rates, two sources]
  N --> M[Email, in the reader's language]
```
- **Balances are never stored.** They are worked out from bills and confirmed payments each time. That costs a query, and there is no saved total that can go stale.

### How I built it
I made the product and design decisions and worked with Claude Code on the code. Type checks, unit tests and a production build run on every pull request that touches code.

- **I decided** that nothing automatic may finish a money matter. The drafts, the confirmations and Claude's tools all follow from that.
- **I checked** by clicking through the running app. Scripted clicks once passed on a list where every real click failed.
- **I removed** sounds after building them. They were there to finish a list, and nobody needed them.

---
Screens show the real app with invented people, places and amounts, running on my own machine. The entry film uses a stand-in for the model's answer. The code is private and available on request. © 2026 Charles Bingaman. All rights reserved.
