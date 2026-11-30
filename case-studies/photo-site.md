# charlesbingaman.com: a personal site, photography portfolio and client platform on one admin

**[Live](https://charlesbingaman.com)** · Code: private, read access on request · Role: product, design and engineering;
photographer (solo, AI-assisted) · Jul–Nov 2026 · TypeScript · Astro · Next.js · Postgres + pgvector · Cloudflare R2 and
Pages · Vercel

![The personal site's home page](img/photo-site/personal-hero.jpg)
*The home page: the portrait sits over a contour field, and a fluid brush under the cursor reveals a second layer.*

## TL;DR
- **Two sites, one back office.** [charlesbingaman.com](https://charlesbingaman.com) is a fast, static personal site
  (work, journeys, places lived, a photo atlas). [www.charlesbingaman.com](https://www.charlesbingaman.com) is the
  photography portfolio and client platform. Every word and photo on both is edited from one admin, with no code.
- **The personal site went from teardown to live in five active days:** 303 commits, 31 merged pull requests, 96 automated
  checks that gate every merge.
- **Privacy is enforced in the pipeline:** protected photos never leave the photo site, and map locations are rounded on
  the server before they are exported. Exact spots need a fresh passkey check.
- **The photo platform replaces two paid products** (SmugMug-style portfolio, Pixieset-style client delivery) on near-free
  infrastructure, with subject-aware cropping that runs at no API cost.

## The problem
A recruiter gives a personal site about 30 seconds. A friend or a photo client might give it ten minutes. Templates serve
neither: they look the same as everyone else's, and a site that can't be edited in two minutes goes stale. Photographers
have a second problem. Portfolio and client delivery are split across paid products, and an original sent to a client
carries GPS precise enough to find the house where a family session was shot.

## Part 1: the personal site
![Every move, trip and desk](img/photo-site/personal-journeys.jpg)
*Journeys: every role, degree and move with city and year, in one scannable list.*

**What it does.** The hero line and one scroll say who I am, what I do and where I've been. "On the clock" covers work
and study and "Off the clock" covers travel, photography and places lived. A journeys timeline carries the résumé, which
downloads as a PDF, and the photo atlas puts my galleries on a globe.

**Approach and key decisions**
- **Study the best, then make it mine.** I started with a teardown of an award-winning motion site: its HTML, CSS and
  1.3 MB JavaScript bundle, measured scroll by scroll. I copied techniques only. The palette, type, logo, motif and every
  photo are my own, and the hard rule is "no generic, AI-looking UI".
- **Static where it can be, dynamic where it must be.** The public site is static Astro on Cloudflare Pages, so pages load
  fast and there is no server to attack. All editing lives in a "Personal site" section of the existing photo-site admin.
- **Publishing is one deliberate action.** The admin shows what changed, Publish saves a version and starts a rebuild,
  and any earlier version can be restored. Drafts can be previewed privately before anything goes live.
- **Under $10 a month to run,** with a target of roughly nothing extra.

<table>
<tr>
<td width="50%"><img src="img/photo-site/personal-in-short.jpg" alt="In short section: strategy consulting and corporate finance"><br><sub><b>In short:</b> the 30-second version in giant type.</sub></td>
<td width="50%"><img src="img/photo-site/personal-places.jpg" alt="Places lived, each photo in an arched mask"><br><sub><b>Places lived:</b> each city in the site's arch mask, with years.</sub></td>
</tr>
<tr>
<td width="50%"><img src="img/photo-site/personal-atlas.jpg" alt="Photo atlas globe with gallery markers"><br><sub><b>Photo atlas:</b> galleries on a globe, at each gallery's public precision.</sub></td>
<td width="50%" align="center"><img src="img/photo-site/personal-phone.jpg" alt="Home page on a phone" width="45%"><br><sub><b>On a phone:</b> the layout scales from one design, like an artboard.</sub></td>
</tr>
</table>

**Three hard problems**

**1. One admin feeding two very different sites.** The photo site exports the personal site's content through a
read-only, versioned endpoint that checks a token, and the static build validates every export against a shared JSON
schema. The same schema file lives in both repositories, byte for byte, so a change on one side fails the other's build
until both agree. The build also refuses any export that still holds placeholder text, and any location finer than
the export says it allows, since that can only mean a broken or tampered file.

**2. Privacy that holds after the photo leaves.** Photos marked Protected in the library never reach the personal site:
the export carries only a blurred placeholder, and a test scans the built site to prove no protected file address made
it into the output. Atlas locations are rounded on the server to the coarsest of three settings (the gallery's, the
site-wide limit and my choice for that page). Showing an exact spot needs a fresh passkey check.

**3. Motion without giving up speed or access.** The hero runs a GPU fluid simulation at a quarter of screen resolution over a
generated contour field. Every animation respects reduced-motion settings, the globe falls back to a self-drawn version
when WebGL isn't available, and a build gate rejects inline scripts and styles and any third-party request, so the
Content Security Policy stays strict.

**How it was built.** I ran it as a small team of Claude Code agents. A lead session held the plan, the owner's decisions
(112 of them, logged with my own words) and the merge queue. Up to two worker sessions built components, and a separate
reviewer audited security-relevant work it hadn't written. A merge counted only when the lead re-ran the full suite
itself (type check, build, 96 checks, and a layout run across sizes in a real browser), not when a worker reported green.

## Part 2: the photography portfolio and client platform
![Mt. Washington project on desktop and phone](img/photo-site/hero-mt-washington-framed.jpg)
*The Mt. Washington project on desktop and phone.*

**What it does**
- **Public portfolio:** strictly monochrome, image-first galleries with focal-point-aware cropping, modern image formats,
  and no trackers or cookie banner.
- **Client projects:** public, private, or shared by password link or named accounts, with proofing, favourites, review,
  expiry, tiered downloads and emailed zip delivery.
- **Admin vault for thousands of photos:** culling with quality scoring and burst detection, semantic search over
  multimodal embeddings, bulk edits with undo, and keyset paging that stays fast through a whole library.
- **Photo map:** every geotagged photo on a 3D globe, with trip paths, GPS-track import, location estimates for photos
  without GPS, and shoot planning by sun angle.
- **Backups:** originals and an encrypted database dump are copied to a second cloud provider on a schedule.

**Approach and key decisions**
- **Designed from the photographer's chair:** every admin screen maps to a real job in the week (cull, deliver,
  follow up, protect), and anything that doesn't earn its place is left out.
- **Near-free running cost as a design rule:** open-licence models run in WebAssembly inside the serverless function
  instead of a paid vision API, and the map uses a self-hosted tile archive instead of a map provider.
- **One gateway for location data,** with a build-time guard that fails the build if anything else reads coordinates.
- **Snap, don't jitter:** public photos snap to reference points many photos share, because random jitter averages back
  to the true spot.

![Client proofing and downloads](img/photo-site/client-proofing-downloads.jpg)
*Proofing: the client marks picks, then downloads the set or asks for an emailed link.*

![Admin vault semantic search](img/photo-site/admin-vault-semantic-search.jpg)
*Semantic search in the admin vault: "chalk cliffs above a turquoise sea" matches by meaning, not by keyword.*

![Photo map with a trip path](img/photo-site/admin-photo-map-trip-globe.jpg)
*The photo map: a Morocco trip as a path across the 3D globe.*

### Inside the admin
A photographer's whole week, from culling to delivery to follow-up, in one calm interface. Real app, demo data:
fictional clients, my own landscapes.

<table>
<tr>
<td width="50%"><img src="img/photo-site/admin-dashboard.jpg" alt="Admin dashboard"><br><sub><b>Start the day:</b> storage, galleries, clients and location coverage at a glance.</sub></td>
<td width="50%"><img src="img/photo-site/admin-cull-compare.jpg" alt="Cull mode comparing two photos with quality scores"><br><sub><b>Cull a shoot:</b> near-duplicates side by side with a quality score; pick or reject by key.</sub></td>
</tr>
<tr>
<td width="50%"><img src="img/photo-site/admin-project-sharing-expiry.jpg" alt="Client project settings"><br><sub><b>Deliver to a client:</b> access type, passwords, named accounts and a one-click expiry extension.</sub></td>
<td width="50%"><img src="img/photo-site/admin-inquiries.jpg" alt="Inquiries inbox"><br><sub><b>Answer new work:</b> site inquiries stay flagged until handled, with an intake form one step away.</sub></td>
</tr>
<tr>
<td width="50%"><img src="img/photo-site/admin-focal-point.jpg" alt="Focal point placed on the subject"><br><sub><b>Frame every crop:</b> the focal point lands on the subject at upload and moves by hand.</sub></td>
<td width="50%"><img src="img/photo-site/admin-security.jpg" alt="Security settings"><br><sub><b>Stay in control:</b> who is signed in, client accounts, two-factor and passkeys on one page.</sub></td>
</tr>
</table>

### Three hard problems
**1. Location that is useful privately and safe publicly.** Public precision is per gallery (country, region, city or
exact), with privacy zones and per-photo opt-outs. Full-resolution client downloads have GPS and street-level place names
scrubbed **in place**, with same-length byte patches inside the metadata, so image, camera data and file size are untouched.

![Privacy zones on the admin map](img/photo-site/admin-privacy-zones.jpg)
*Privacy zones: photos inside a zone show only their town publicly, and a pre-publish check flags galleries that would show more (demo zone on a public landmark).*

**2. Putting photos in order when cameras lie about time.** Cameras record wall-clock time with no time zone, bodies
drift, and phones disagree. The archive stores each photo's zone and derives a true instant; admin tools shift a
selection, set the first photo's real time, or align a camera to a phone shot of the same moment, all previewed and
undoable. On a 20,000-photo stress test, simplified trip paths cut ~20,000 segments to ~3,000 and redraw time from
~0.9 s to ~0.5 s.

![Camera clock correction with preview](img/photo-site/admin-camera-clock-preview.jpg)
*Camera clock correction: shift a selection and preview every camera's new times before applying.*

**3. Cropping to the subject automatically, for free.** Hand-placing 2,000 focal points doesn't scale. Uploads run two
small open-licence models (face, then person/animal/vehicle, else centre). Scored against 835 hand-placed points, 69%
land within a tenth of the crop, vs 18% for centre-cropping and 14% for the built-in "attention" crop. A manual point
always wins.

![Public gallery](img/photo-site/gallery-al-dhafra.jpg)
*A public gallery: every crop follows the photo's focal point.*

## Architecture
```mermaid
flowchart LR
  B[Browser] -->|presigned PUT| M[(R2 masters<br/>private)]
  B --> V[Photo site + admin<br/>Next.js on Vercel]
  V --> DB[(Neon Postgres<br/>+ pgvector)]
  V -->|sharp, EXIF, ONNX focal| D[(R2 derivatives)]
  D --> CDN[Cloudflare CDN]
  CDN --> B
  V --> AI[Voyage embeddings<br/>small LLM descriptions]
  V --> E[Resend email]
  V -->|Publish: deploy hook| P[Personal site build<br/>Astro]
  P -->|token, read-only export v1| V
  P --> CP[Cloudflare Pages<br/>static personal site]
  CP --> B
  B --> T[(Self-hosted PMTiles<br/>basemap on R2)]
```
Uploads go straight to private storage, then a server step builds immutable CDN-served derivatives, reads EXIF and places
the focal point. Photo-site public pages are static and revalidated on admin edits. Publishing the personal site starts
a static build that pulls one schema-checked export and serves the result from Cloudflare's edge.

## Results
- **Photo platform:** 1,184 commits on `main` and 589 merged pull requests over 48 active days, about 220k lines of
  TypeScript.
- **Personal site:** 303 commits and 31 merged pull requests in five active days, about 21k lines, 96 automated checks.
- Passkeys and two-factor sign-in, a secret scanner in CI, no third-party trackers, and running costs kept to near-free
  infrastructure.

![Works index](img/photo-site/works.jpg)

---
Code: private snapshots of both codebases; read access on request.
