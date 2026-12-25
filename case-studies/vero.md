# Vero: a private archive my AI agents can read

Vero files my documents, works out what they say and lets Claude answer questions from them. Files it recognizes as passports, tax forms or diaries never reach an AI model. I designed and built it.

**Live:** [myown.life](https://myown.life) (private, sign-in only) · Role: product, design and engineering (solo, built with Claude Code) · TypeScript · Next.js · Postgres with pgvector · Claude, OpenAI and Voyage · MCP

![An open black file drawer with paper tabs, one of them a black tab marked Vault, behind the app's daily brief](img/vero/hero.jpg)
*The drawer is a 3D render. The screen is the real app, run on my own machine with an invented person and invented documents.*

## TL;DR
- **The idea:** one place for leases, letters, receipts and notes, where each fact points back to the document it came from.
- **The hard part:** letting an AI assistant answer from that archive without handing it the passport.
- **The safeguard:** fixed rules sort out sensitive files before any AI model sees them, and the database refuses to store their text.
- **Where it stands:** live and private. [The last section](#limits-what-it-does-not-do) says where the protection stops.

<br>

<img src="img/vero/page/1-what-it-does.webp" width="100%" alt="File tabs, with What it does pulled forward">

## What it does: papers in, answers out

A lease says when to give notice. An offer letter says when to reply. A receipt says what a camera cost. The information is there, spread over drives and inboxes. Vero takes in files from a Mac app, a web upload, forwarded mail, calendar feeds and course systems, reads them, and turns them into dates, deadlines and links you can check.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="img/vero/page/map-dark.svg"><img src="img/vero/page/map-light.svg" width="720" alt="Your papers are sorted by fixed rules before any AI sees them. Ordinary ones are read into dates, claims and deadlines. Private ones go to the vault, where no text is kept and no AI reads them. Claude can look things up, sees only a generic name for vault files, and cannot change anything."></picture></p>

*Solid lines are ordinary documents. Dashed lines are the vault.*

<br>

<img src="img/vero/page/2-filing.webp" width="100%" alt="File tabs, with Filing pulled forward">

## Filing: nobody drags anything into a folder

![A list of documents with type and date. The lease is selected, and a side panel shows its landlord, date, type and rent with the words they were read from](img/vero/evidence.jpg)
*Each numbered field is matched to the words it was read from. The documents and the readings are demo data: I filled in by hand what the model would write.*

A small model reads each ordinary document and records what kind it is, the date it is about, who it came from and how sure it is. Folders are then worked out from those answers, so one letter can sit under Career, under its year and under its employer at once. If I correct a field, a later reading may not overwrite it.

<table>
<tr>
<td width="50%"><img src="img/vero/life-map.jpg" alt="A timeline of studies, jobs, a flat and memberships, with one job selected and its two source documents listed"><br><sub><b>A timeline nobody typed.</b> Select a bar to see the documents behind it.</sub></td>
<td width="50%"><img src="img/vero/claims.jpg" alt="A list of claims, each with its sentence, and one unsure claim posed as a yes or no question"><br><sub><b>Unsure means ask.</b> Below 60 percent a claim becomes a question.</sub></td>
</tr>
</table>

**The version check that could not work.** Drafts of one document should be grouped together. My first method gave each file a short fingerprint and compared them. It ranked two unrelated invoices from one company closer than two drafts of a CV, so no cut-off could separate them. I replaced it with MinHash, which compares the actual overlap of wording.

<br>

<img src="img/vero/page/3-the-vault.webp" width="100%" alt="File tabs, with The vault pulled forward">

## The vault: what no model ever reads

![Three locked entries named Financial document, Identity document and Personal writing, beside a panel that says the preview is locked](img/vero/vault.jpg)
*A vaulted file shows a generic name and stays shut until a passkey check.*

Asking an AI whether a file is sensitive would already send it the file. So the decision is made by fixed rules in my own code, from the file name, its folder and patterns in its text, such as the machine-readable lines of a passport or the layout of a tax form. A file that no reader can open goes to the vault too. A dull file locked away costs a worse search. A passport sent to a model cannot be called back.

For a vaulted file, Vero keeps no extracted text and makes no embeddings, the number lists that search by meaning. Not even encrypted ones, because a good part of a text can be rebuilt from them. This does not rest on the program remembering: the database itself has rules that reject a vault row carrying text or search data, and tests run against a real Postgres.

<br>

<img src="img/vero/page/4-asking.webp" width="100%" alt="File tabs, with Asking pulled forward">

## Asking: Claude can look, not touch

Claude connects through MCP, the protocol that lets an assistant use outside tools. It gets seven tools for searching, browsing and reading, and none that writes. Here is what two requests really returned from the demo archive, shortened to the telling fields:

```jsonc
// Claude asks for the lease
{ "title": "Apartment lease 3B", "tier": "OPEN", "docType": "LEASE",
  "content": "Alder Court Residential. Lease agreement dated 1 August 2026 for unit 3B. [...]" }

// Claude asks for the passport
{ "title": "Identity document", "tier": "RESTRICTED", "docType": null,
  "docDate": null, "content": null }
```

A file that does not exist and one that belongs to someone else get the same answer, so an agent cannot probe for what is there. Each call is written to a log. Results are labeled as data, and the assistant is told not to follow instructions found inside a document.

<br>

<img src="img/vero/page/5-checking.webp" width="100%" alt="File tabs, with Checking pulled forward">

## Checking: how I know the lock holds

| What | How it is checked |
|---|---|
| **Vault files stay unread** | Database rules that reject text or search data for them, with tests on a real Postgres |
| **Agents get no vault content** | A script calls every tool as an agent. All 122 checks passed on my Mac against a local stand-in database |
| **One account cannot see another's rows** | Postgres row-level security and the queries each filter by owner. Tests also run with the database rule out of the way |
| **AI spending** | A daily ceiling, $20 unless I change it. Work under $0.50, or ordinary documents up to $5, starts by itself; larger jobs wait for me |
| **The whole test suite** | 7,039 passed and 3 skipped in CI |
| **The live site** | After each release, a check loads every page and rolls the release back if one is broken |

### Architecture
```mermaid
flowchart LR
  IN[Mac app, web upload,<br/>mail, calendars] --> R2[(Cloudflare R2)]
  R2 --> W[Worker on Fly.io:<br/>text and OCR, vault rules,<br/>spend check]
  W -->|ordinary files only| AI[OpenAI, Claude, Voyage]
  W --> DB[(Postgres and pgvector<br/>on Neon)]
  DB --> APP[Next.js on Vercel]
  DB --> MCP[Read-only MCP server]
  MCP --> C[Claude]
```
- **A separate worker.** Reading scans and Office files needs programs that a serverless web app does not have. It sleeps when there is nothing to do.
- **Cheapest model that is good enough.** A small OpenAI model extracts, a small Claude model adds context for search, and Voyage builds the search index. Changed prompts re-run only what they affect.

### How I built it
I made the product and design decisions and worked with Claude Code on the code.

- **I decided** that the vault gets no search index at all, and that agents get no tool that writes.
- **I checked** that the queries keep accounts apart even with row-level security out of the way.
- **I turned down** the fingerprint method for grouping drafts, after it failed on real examples.

<br>

<img src="img/vero/page/6-limits.webp" width="100%" alt="File tabs, with Limits pulled forward">

## Limits: what it does not do

- **No encryption of its own.** The storage and database providers encrypt what they hold. Vero adds no layer on top, so someone who controls those accounts could read the files. Per-file keys are designed and not built.
- **The vault rules are patterns.** A photo in which text recognition finds nothing counts as ordinary. Bank statements and payslips are not vaulted for being what they are.
- **The files still travel.** Vault rules run before any AI model, not before storage: every file is first uploaded to private cloud storage.
- **Sign-in** is by passkey, with an emailed recovery link as the way back.
- **The agent check is run by hand.** It is not yet part of CI.
- **Search quality** has not been measured on a large enough set to quote a number.
- **Photo libraries** are outside what it is for.

---
Screens show the real app, run on my own machine. The person, companies, documents and amounts are invented, and no AI model ran: readings, claims and links were filled in by hand. The drawer is a render. The code is private and available on request. © 2026 Charles Bingaman. All rights reserved.
