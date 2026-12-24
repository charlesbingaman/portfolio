# Charles Bingaman: selected work

I build AI agents that run real workflows, and the evals and guardrails that make them safe to rely on. I build with
Claude Code and have several shipped products, mostly solo; the two hackathon projects were team efforts and say so.
The agent case studies below follow one chain: the customer problem, the workflow, the agent at the center, why it has to
be strong, how I made it reliable, and the outcome. Code is mostly private and available on request; Clickstop's is public to read.

## [PayUp](case-studies/payup.md): shared expenses that get split right, in any currency
[![PayUp](case-studies/img/payup/app-hero-framed.jpg)](case-studies/payup.md)
One typed sentence or a receipt photo becomes a correctly split expense across 162 currencies, and an AI assistant can
run the household's admin through 17 MCP tools. It can read and file, but no tool settles anything, and a test asserts that. 377 commits in 25 active days.
[Case study](case-studies/payup.md) · [Live](https://yopayup.com)

## [Clickstop](case-studies/clickstop.md): the whole photo studio on one Mac
[![Clickstop](case-studies/img/clickstop/hero.jpg)](case-studies/clickstop.md)
A native Mac app that runs the camera by cable or Wi-Fi (Canon EOS today, more brands coming soon), puts an encrypted remote on any phone or tablet, shows the shoot to the client,
listens, checks each photo for mistakes, and makes choosing fast: the next 45 megapixel photo is on screen in 5 ms. All of it runs on the Mac, with no account, server or upload.
It speaks the camera's own protocol without the maker's developer kit. It is written in Swift and SwiftUI, follows Apple's Human Interface Guidelines, and every change has to pass more than 580 tests.
[Case study](case-studies/clickstop.md) · [Code](https://github.com/charlesbingaman/clickstop)

## [FirstCall](case-studies/firstcall.md): why calls get transferred, what fixing it is worth, and the AI that fixes it
[![FirstCall](case-studies/img/firstcall/landing.png)](case-studies/firstcall.md)
A (fictional) operator transfers 24% of its calls. I diagnosed why (training fixes only 43% of avoidable transfers), sized
each lever in dollars, designed a matched-control pilot, and built the AI practice agent that delivers the training:
voice calls with an AI customer, a copilot and debriefs, with PII redaction, schema-checked output, a $1/day cost cap and
a blind coach-vs-AI scoring design. One-click demo, built in one day. The pilot readout is simulated.
[Case study](case-studies/firstcall.md) · [Live demo](https://firstcall-psi.vercel.app)

## [Vero](case-studies/vero.md): an operating system for your life's information
[![Vero](case-studies/img/vero/hero-framed.jpg)](case-studies/vero.md)
It files itself, builds your timeline, claims and connections with evidence, briefs you daily, and gives AI agents safe access. Agents work from it over seven read-only MCP tools, and vaulted documents are never embedded or returned to them. A 30-query retrieval eval gates search quality. 1,398 commits in 28 active days.
[Case study](case-studies/vero.md) · [Live](https://myown.life) (private)

## [Kindred](case-studies/kindred.md): volunteer once, qualify everywhere
[![Kindred](case-studies/img/kindred/hero.jpg)](case-studies/kindred.md)
A two-sided volunteering marketplace where one shared training credential replaces per-charity onboarding: 12 minutes
of learning unlocks 14 shifts at 6 charities, booking is one tap, and every shift has a group chat. Row-level security
on every table and AI with a hard daily budget. **Built in two days, 208 tests.**
[Case study](case-studies/kindred.md) · [Live demo](https://kindred-seven-gold.vercel.app)

## [charlesbingaman.com](case-studies/photo-site.md): a personal site, photo portfolio and client platform on one admin
[![charlesbingaman.com](case-studies/img/photo-site/personal-hero.jpg)](case-studies/photo-site.md)
A static, motion-rich personal site (journeys, places lived, a photo atlas) fed by the same admin that runs my
photography portfolio and client delivery. Publishing is one versioned, restorable action; protected photos never leave
the photo site, and map locations are rounded on the server. The personal site went live in five active days, built by a
lead agent managing worker and reviewer agents, with 96 checks gating every merge.
[Case study](case-studies/photo-site.md) · [Personal site](https://charlesbingaman.com) · [Photography](https://www.charlesbingaman.com)

## [Hackathon template](case-studies/hackathon-template.md): from two questions to a live, secure app a whole team can build on
[![Hackathon template](case-studies/img/hackathon-template/hero.jpg)](case-studies/hackathon-template.md)
One command turns an idea and a team list into a live app with a security and design baseline, so 6–8 beginners can
build on the same live site without breaking it. **FirstCall was its first full run.**
[Case study](case-studies/hackathon-template.md)

## [What's the Move Boston](case-studies/whatsthemove.md): eight people, mostly beginners, one live app in 90 minutes
[![What's the Move Boston](case-studies/img/whatsthemove/app-hero-framed.jpg)](case-studies/whatsthemove.md)
"What should we do tonight?" for solo nights and group plans with voting. I set up the system that let a team of 8
build on one live site at once. **Built in 90 minutes.**
[Case study](case-studies/whatsthemove.md) · [Live](https://whatsthemoveboston.com)

---
© 2026 Charles Bingaman. All rights reserved.
