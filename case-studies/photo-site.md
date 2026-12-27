# Photo library: finds, maps and delivers my photos

The working library behind my photography: I sort a shoot, search it in plain words, see it on a map, publish galleries and hand pictures to clients. I designed and built it, and I use it for my own photos.

**Live:** [charlesbingaman.com/photography](https://charlesbingaman.com/photography) · Role: product, design and engineering (built with Claude Code) · TypeScript · Next.js · Postgres

![The photo library, showing a day on the Normandy coast, above a light table with prints of the same photos and a loupe](img/photo-site/hero.jpg)
*The window is the real admin, run as a demo copy with my own photos. The light table is a 3D render, and the prints on it are mine too.*

## TL;DR
- **Everyday use:** upload, reject the misses, find a picture by describing it, publish a gallery, or give a client a page of their own.
- **The hard part:** a photo can say where it was taken. Every place it can appear needs its own rule about how much of that to show.
- **What leaves the library:** every upload, private ones included, goes to paid AI services that describe it, rate it and make it searchable.
- **Where it stands:** the public galleries are live and the admin is private. [The last section](#proof-what-is-tested-and-what-is-not) says what is not measured.

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/photo-site/page/1-library-dark.webp"><img src="img/photo-site/page/1-library-light.webp" width="100%" alt="Library: from upload to publish"></picture>

## Library: sort a shoot from the keyboard

![Going through photos of Normandy one at a time and marking each as a pick or a reject](img/photo-site/cull.webp)
*Culling: P keeps a photo, X rejects it, and the next one is an arrow key away. My photos in a demo copy; the scores in the corner are invented.*

A shoot has many near-copies. The library treats photos as one burst only if they were taken within 10 seconds of each other and also look almost the same. Time alone joined different moments, and looks alone joined different portraits against the same wall.

**A score I could not trust.** An AI model rates each photo from 0 to 100. I first sent it small previews because they cost less, and it gave a good panning shot 35. At a larger size the same shot scored 75, and repeat runs agreed. I pay for the larger size.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="img/photo-site/page/map-dark.svg"><img src="img/photo-site/page/map-light.svg" width="640" alt="I upload a photo and the original stays private. My server chooses the crop, paid AI services describe and score it, and the camera gives time and place. From the library come public galleries, client pages and posters, and a second copy goes to another cloud every night"></picture></p>

*One upload, and everything that can come out of it. Deleted photos wait 30 days in a trash before they are gone.*

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/photo-site/page/2-find-dark.webp"><img src="img/photo-site/page/2-find-light.webp" width="100%" alt="Find: search by description"></picture>

## Find: describe a picture, get the picture

Typing what you remember, such as chalk cliffs over green water, searches by meaning as well as by word. Each photo and each query is turned into a list of numbers by the same model (Voyage), and close lists match. I set the cut-off by trying searches on my real library, where real subjects and nonsense fell clearly apart.

**Cropping without a paid model.** A gallery crop should keep the subject. Two small open models run inside my own server and look for a face, then a person, animal or vehicle. Against 835 points I had placed by hand, 69% of theirs landed within a tenth of the picture, and 18% for always cropping the center. I tuned it on those same points, so a fresh set would probably score lower.

![The public photography home page, with the title Normandy Coast beside a bay seen from the cliffs](img/photo-site/home.jpg)
*The public side is black and white, so the photograph is the only color on the page. Demo galleries, my own photos.*

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/photo-site/page/3-places-dark.webp"><img src="img/photo-site/page/3-places-light.webp" width="100%" alt="Places: what a location may show"></picture>

## Places: where a photo was taken

![The private map: a globe with four stacks of photos in Bolivia, Morocco, Normandy and Switzerland](img/photo-site/map.jpg)
*The private map, which only I can open. It can also draw the path of a trip, or place photos from a GPS track. Demo positions. Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), Protomaps, Mapterhorn.*

What I see here is not what visitors see.

- **A gallery page shows no place** until I choose country, region, city or exact. Exact needs a fresh sign-in check.
- **The globe on my personal site is a separate choice.** It shows dots on a grid about 220 km wide, even for a gallery whose own page is hidden. Protected and hidden photos stay off it, and so do private and client projects unless I turn them on.
- **The published files carry no location data.** Web versions are saved without it, and client downloads have GPS and street names removed unless that project keeps them.
- **The AI is told roughly where.** The service that writes titles gets the position rounded to about 10 km, so a description can name a coast or a mountain range.

<p align="center"><img src="img/photo-site/location.jpg" width="80%" alt="Gallery settings: location on the public page is set to Hidden, and a separate switch puts the gallery on the personal site's globe"></p>

*The settings of one gallery. The page starts hidden. The globe has its own switch, and it starts on.*

**Snap, don't shake.** Adding random noise to a location looks private, but the noise averages out over many photos and points back to the true spot. Public places snap to fixed reference points that many photos share. One part of the code is allowed to read coordinates, and the build fails if anything else does.

**A feature I did not ship.** I wanted the library to suggest where an unlabeled photo was taken, from similar pictures. I required it to be right 9 times in 10. The best setting fell far short, so there is no button for it.

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/photo-site/page/4-clients-dark.webp"><img src="img/photo-site/page/4-clients-light.webp" width="100%" alt="Clients: pick favorites"></picture>

## Clients: pick favorites, then download

![A client page with three of the photos ticked and a download button](img/photo-site/proofing.jpg)
*A client ticks the pictures they want, then downloads them or asks for an emailed link. The project and the client are invented.*

A project can be public, open by a password link, or tied to named accounts. It can ask for favorites first, expire, and offer downloads small, full-size or not at all. If I delete one password, everyone who came in with it is locked out, and the others keep working.

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/photo-site/page/5-print-dark.webp"><img src="img/photo-site/page/5-print-light.webp" width="100%" alt="Print: a poster from a shoot"></picture>

## Print: a poster from a shoot

<p align="center"><img src="img/photo-site/poster-builder.webp" width="100%" alt="The poster builder: a photo of Mont Saint-Michel becomes the main picture, the layout changes from a filmstrip to three tall photos to one photo with a map, and the sheet turns black and back to white"></p>

*Building a poster from seven of my Normandy photos. A click picks the main photo, another changes the layout, and the sheet redraws.*

I pick a gallery and get a finished sheet, not a blank page. From there I can swap photos, edit the words on the sheet, change the typeface and go back a step, then save it as a PDF for the printer. The small map is drawn for each poster: the coastline, the line from one photo to the next, and contour lines from height data I host myself. The tool also checks how large each photo can be printed before it goes soft, and picks the paper size from that.

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/photo-site/page/6-backups-dark.webp"><img src="img/photo-site/page/6-backups-light.webp" width="100%" alt="Backups: a second copy every night"></picture>

## Backups: a second copy, every night

Every night the original files and an encrypted copy of the database go to a second cloud company. The job limits how many deletions it will pass on, so a fault on one side cannot wipe the other in a single run. The latest run I checked held the same 9,648 files on both sides. I have rehearsed restoring the database into an empty one.

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/photo-site/page/7-proof-dark.webp"><img src="img/photo-site/page/7-proof-light.webp" width="100%" alt="Proof: what is tested"></picture>

## Proof: what is tested and what is not

| What | How it is checked |
|---|---|
| **The whole app** | 3,236 of 3,236 tests passed, run for this page on a copy with no database and no paid service |
| **Locations** | Tests on rounding and hiding, plus the build check on who reads coordinates |
| **Admin access** | A test lists every admin address and fails if one has no sign-in check |
| **Large library** | With 124,147 made-up photos, a filtered page answered in 40 to 90 ms at the median. A first word search took 1 to 3 seconds |
| **Speed of the public pages** | The largest picture or heading appeared in 0.16 to 0.26 s, three loads from my Mac on a fast line |

| Not done or not proven | Where it stands |
|---|---|
| **How often search finds the right picture** | No labeled test set, so no score |
| **AI titles, ratings and album suggestions** | Not measured. I can correct them by hand |
| **Privacy from the AI services** | Protected photos are sent too. Protection keeps them off public pages, not away from those services |
| **Restoring from the second cloud** | A full restore of the files is not proven |

### Architecture
```mermaid
flowchart LR
  A[My admin] --> V[Next.js on Vercel]
  W[Visitors and clients] --> V
  V -. read-only export .-> S[My personal site]
  V --> DB[(Postgres with pgvector)]
  V --> R[(Originals and web versions, Cloudflare R2)]
  V --> AI[OpenAI, Anthropic, Voyage]
  R --> B[(Second cloud, nightly)]
  DB --> B
```
- **Originals are never public.** Uploads go straight to private storage, and the server makes separate web versions.
- **My personal site only reads.** It is [its own project](personal-site.md) and gets one export from here.

### How I built it
I made the product and design decisions and worked with Claude Code on the code.

- **I decided** that a location stays hidden until I choose to show it.
- **I turned down** the location guesser when its numbers did not hold.
- **I checked** the backups by having the job compare both sides.

---
Library, map, poster and client screens show the real app, run on my own Mac with my own photos, an invented client and invented titles, dates and scores. The code is private. © 2026 Charles Bingaman. All rights reserved.
