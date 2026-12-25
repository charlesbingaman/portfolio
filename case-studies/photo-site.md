# My sites: two websites, one photo library

My personal website and my photography site, fed by one private photo library. Visitors see galleries, clients pick their favorites, and I edit both sites from one place. I designed and built them.

**Live:** [charlesbingaman.com](https://charlesbingaman.com) and [charlesbingaman.com/photography](https://charlesbingaman.com/photography) · Role: product, design and engineering (built with Claude Code) · TypeScript · Astro · Next.js · Postgres

![My career list on the live site, over a light table with landscape prints and a loupe](img/photo-site/hero.jpg)
*The window is the real, live "On the clock" page of my site. The light table is a 3D render, and the prints on it are my own photos.*

## TL;DR
- **Two sites, one library:** a personal site about my work, and a photo site with public galleries and private pages for clients.
- **The hard part:** a photo can say where it was taken. Each place it can appear needs its own rule about how much of that to show.
- **What leaves the library:** every upload, private ones included, goes to paid AI services that write its title and description, rate it and make it searchable.
- **Where it stands:** both are live. [The last section](#proof-what-is-tested-and-what-is-not) says what is not measured.

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/photo-site/page/1-sites-dark.webp"><img src="img/photo-site/page/1-sites-light.webp" width="100%" alt="Sites: one library behind two websites"></picture>

## Sites: two addresses, one place to edit

The photo site at `/photography` holds the library and the admin. My personal site is a set of ready-made files that asks the library for what it needs, can only read from it, and checks what comes back before it builds.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="img/photo-site/page/map-dark.svg"><img src="img/photo-site/page/map-light.svg" width="640" alt="My photos go into a private photo library. Every upload goes to paid AI services and into a nightly backup. From the library come the galleries I publish, the client pages I share, and my personal site"></picture></p>

*Solid lines happen on their own. Dotted lines show only what I chose to show.*

![A globe on my personal site with dots where photos were taken](img/photo-site/atlas.jpg)
*The globe on the live personal site. It is drawn from the library, with places rounded before they leave it.*

![A public gallery called Normandy Coast with two large landscapes](img/photo-site/gallery.jpg)
*A public gallery, black and white around the pictures. The crops follow the subject of each photo. Demo gallery, my own photos.*

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/photo-site/page/2-find-dark.webp"><img src="img/photo-site/page/2-find-light.webp" width="100%" alt="Find: search by description"></picture>

## Find: describe a picture, get the picture

![The admin's photo library with thirteen landscapes and interiors, a search box and a cull button](img/photo-site/library.jpg)
*The library in the admin. Demo data: my own photos, loaded into a copy on my Mac.*

Typing what you remember, such as chalk cliffs over green water, searches by meaning as well as by word. Each photo and each query is turned into a list of numbers by the same model (Voyage), and close lists match. I set the cut-off by trying searches on my real library, where real subjects and nonsense fell clearly apart.

**Cropping without a paid model.** A gallery crop should keep the subject. Two small open models run inside my own server and look for a face, then a person, animal or vehicle. Against 835 points I had placed by hand, 69% of theirs landed within a tenth of the picture, and 18% for always cropping the center. I tuned it on those same points, so a fresh set would probably score lower.

**A feature I did not ship.** I wanted the library to suggest where an unlabeled photo was taken, from similar pictures. I required it to be right 9 times in 10. The best setting fell far short, so there is no button for it.

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/photo-site/page/3-places-dark.webp"><img src="img/photo-site/page/3-places-light.webp" width="100%" alt="Places: what a location may show"></picture>

## Places: where a photo was taken

<p align="center"><img src="img/photo-site/location.jpg" width="80%" alt="Gallery settings: location on the public page is set to Hidden, and a separate switch puts the gallery on the personal site's globe"></p>

*A new gallery starts hidden. The globe has its own switch, and it starts on.*

- **A gallery page shows no place** until I choose country, region, city or exact. Exact needs a fresh sign-in check.
- **The globe is a separate choice.** It shows my located photos as dots on a grid about 220 km wide, even from a gallery whose own page is hidden. Protected photos and hidden photos stay off it, and so do private and client projects unless I turn them on.
- **The published files carry no location data.** Web versions are saved without it, and client downloads have GPS and street names removed unless that project keeps them.
- **The AI is told roughly where.** The service that writes titles gets the position rounded to about 10 km, so a description can name a coast or a mountain range.

**Snap, don't shake.** Adding random noise to a location looks private, but the noise averages out over many photos and points back to the true spot. Public places snap to fixed reference points that many photos share. One part of the code is allowed to read coordinates, and the build fails if anything else does.

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/photo-site/page/4-clients-dark.webp"><img src="img/photo-site/page/4-clients-light.webp" width="100%" alt="Clients: pick favorites"></picture>

## Clients: pick favorites, then download

![A client page with three of the photos ticked and a download button](img/photo-site/proofing.jpg)
*A client ticks the pictures they want, then downloads them or asks for an emailed link. The project and the client are invented.*

A project can be public, open by a password link, or tied to named accounts. It can ask for favorites first, expire, and offer downloads small, full-size or not at all.

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/photo-site/page/5-publish-dark.webp"><img src="img/photo-site/page/5-publish-light.webp" width="100%" alt="Publish: drafts wait"></picture>

## Publish: my words wait for me

Edits to the personal site are kept as a draft. Publish shows what will change, saves a version I can go back to, and rebuilds the site. The pictures and places it takes from the library update when the library does.

Claude, the AI assistant, can connect to the admin. A test checks that it stays inside the left column.

| Claude can | Claude can't |
|---|---|
| Read the draft and published galleries, and find photos | Publish anything |
| Edit words and pick photos in the draft | Delete anything |
| Suggest titles and descriptions, which I accept or reject | Change security settings, and I can pause it at any time |

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/photo-site/page/6-backups-dark.webp"><img src="img/photo-site/page/6-backups-light.webp" width="100%" alt="Backups: a second copy every night"></picture>

## Backups: a second copy, every night

Every night the original files and an encrypted copy of the database go to a second cloud company. The job limits how many deletions it will pass on, so a fault on one side cannot wipe the other in a single run. The latest run I checked held the same 9,648 files on both sides. I have rehearsed restoring the database into an empty one.

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/photo-site/page/7-proof-dark.webp"><img src="img/photo-site/page/7-proof-light.webp" width="100%" alt="Proof: what is tested"></picture>

## Proof: what is tested and what is not

| What | How it is checked |
|---|---|
| **Photo site** | 3,236 of 3,236 tests passed, run for this page on a copy with no database and no paid service |
| **Personal site** | 270 tests passed and none failed. 49 browser layout tests were skipped in that run |
| **Locations** | Tests on rounding and hiding, plus the build check on who reads coordinates |
| **Protected photos** | A test reads the built personal site and fails if a real file address got in |
| **Large library** | With 124,147 made-up photos, a filtered page answered in 40 to 90 ms at the median. A first word search took 1 to 3 seconds |
| **Speed of the live sites** | The largest picture or heading appeared in 0.26 to 0.34 s on the home page and 0.16 to 0.26 s on the photo site, three loads each from my Mac on a fast line |

| Not done or not proven | Where it stands |
|---|---|
| **How often search finds the right picture** | No labeled test set, so no score |
| **AI titles, ratings and album suggestions** | Not measured. I can correct them by hand |
| **Privacy from the AI services** | Protected photos are sent too. Protection keeps them off the public sites, not away from those services |
| **Restoring from the second cloud** | A full restore of the files is not proven |

### Architecture
```mermaid
flowchart LR
  A[My admin] --> V[Photo site, Next.js on Vercel]
  W[Visitors and clients] --> CF[Cloudflare]
  CF -->|"/photography"| V
  CF -->|everything else| S[Personal site, static Astro]
  S -. read-only export at build .-> V
  V --> DB[(Postgres with pgvector)]
  V --> R[(Originals and web versions, R2)]
  V --> AI[OpenAI, Anthropic, Voyage]
  R --> B[(Second cloud, nightly)]
  DB --> B
```
- **Originals are never public.** Uploads go straight to private storage, and the server makes separate web versions.
- **The personal site cannot write.** It reads one export, in a format both codebases hold an identical copy of.

### How I built it
I made the product and design decisions and worked with Claude Code on the code.

- **I decided** that Claude may edit a draft and never publish it.
- **I turned down** the location guesser when its numbers did not hold.
- **I checked** the backups by having the job compare both sides.

---
Admin and client screens show the real apps, run on my own Mac with my own photos, an invented client and invented titles. The globe and the career list are the live site. The code is private. © 2026 Charles Bingaman. All rights reserved.
