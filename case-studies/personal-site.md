# Personal site: who I am, in one scroll

My own website, split into two halves: what I do on the clock, and what I do off it. I designed the look, the motion and the words, and built it so that it still works when the motion is switched off.

**Live:** [charlesbingaman.com](https://charlesbingaman.com) · Role: design, writing and engineering (built with Claude Code) · TypeScript · Astro · WebGL

![The home page split in two: On the clock over a sailing boat, and Off the clock over the Taj Mahal in color, above a landscape of cut paper with pins joined by a red thread](img/personal-site/hero.jpg)
*The window is the live home page, where a visitor picks a half. The one under the pointer opens up and turns to color. The paper landscape is a 3D render.*

## TL;DR
- **Who it is for:** someone who has my name and wants to know what I have done, and what I am like, before we talk.
- **One visual idea:** the horizon. Its curve shapes the photo cards, the page changes and the red footer, and map contour lines run behind the first screen.
- **The hard part:** a first screen you can paint on, which must not slow the page down or shut out people who avoid motion.
- **Before anything is public:** I approve every change, and the build stops if a private photo or an exact location slips in.

<br>

<img src="img/personal-site/page/1-the-look.webp" width="100%" alt="The look">

## The look: one curve, two typefaces, one red

![Journeys page: city photos in arched frames that nest into each other, in brown tones](img/personal-site/journeys.jpg)
*Places I have lived. Each frame has a curved top and the same curve cut from the bottom, so a row of them fits together.*

Headlines are heavy capitals with one word in a soft italic. The colors come from a photographer's darkroom: brown-black, cream paper and the red of a safelight. Photos rest in brown tones and gain color when you point at them.

**Links look like links.** Nothing on the site is a filled button, a pill or a box. A link is a word with a line under it. I set that rule because the first drafts had oval buttons that looked machine-made.

<br>

<img src="img/personal-site/page/2-the-brush.webp" width="100%" alt="The brush">

## The brush: paint a place in behind me

![Moving the pointer across the first screen paints a black and white coastline behind my portrait](img/personal-site/brush.webp)
*The live home page. The pointer paints in one of my photos, and it fades again like ink in water.*

The brush is a small fluid simulation on the graphics card. It runs at a quarter of the screen's width and height, and the edge is smoothed afterwards, which is hard to see and costs far less. The portrait turns slightly toward the pointer, because a depth map tells the page which parts of the photo are closer.

- **It watches itself.** The page times its first frames and lowers the resolution if the computer is slow.
- **It rests.** The simulation stops when the first screen is out of view.
- **It is an extra.** The page arrives with a normal photo in place. If the graphics card can't do this, that photo stays.

**Where the idea came from.** I took apart an award-winning site, landonorris.com, to learn how its motion works. I used the techniques and none of its pictures, 3D models or words.

<br>

<img src="img/personal-site/page/3-on-the-clock.webp" width="100%" alt="On the clock">

## On the clock, off the clock: two halves of a person

<table><tr>
<td width="50%"><img src="img/personal-site/on.jpg" width="100%" alt="On the clock: a dark page that says Start with a guess, then try to prove it wrong"></td>
<td width="50%"><img src="img/personal-site/off.jpg" width="100%" alt="Off the clock: a cream page with a large italic title and a mountain photo"></td>
</tr></table>

*Work is dark and typographic. Life is cream paper and photographs. Both are live pages.*

A résumé hides half of a person and a photo page hides the other half. The two pages share one structure and one type system and differ in ground, accent and pace, so you always know which side you are on.

<br>

<img src="img/personal-site/page/4-the-globe.webp" width="100%" alt="The globe">

## The globe: where I have been, roughly

![A dark globe with red dots over Asia and the words Spin it to see where I've been](img/personal-site/globe.jpg)
*The live Atlas page. Dots stand for areas, not addresses.*

The dots come from [my photo library](photo-site.md), which rounds each place before it sends anything. The site checks again when it is built and refuses a position that is too precise. If the 3D map can't run, a list of the same galleries is already on the page.

<br>

<img src="img/personal-site/page/5-in-motion.webp" width="100%" alt="In motion">

## In motion: and just as good without it

One clock drives the scrolling, the reveals and the 3D scene, so they can't drift apart. Every effect also has a finished still state.

| If a visitor | The site |
|---|---|
| **asks their system for less motion** | shows every section in its final state, and nothing on the site can override that |
| **turns Motion off in the menu** | does the same, and remembers it |
| **has no scripts running** | still shows the text and every place in the page itself |

<br>

<img src="img/personal-site/page/6-my-words.webp" width="100%" alt="My words">

## My words: nothing goes out without me

<p align="center"><img src="img/personal-site/page/map.svg" width="640" alt="I write a draft that waits in my admin. I press publish and see what will change. The build checks for private photos and exact places. You read finished files with no database behind them"></p>

*From a draft to the page you read. Each publish saves a version I can go back to.*

Claude, the AI assistant, can connect to the admin and help with the draft. A test checks that it stays inside the left column.

| Claude can | Claude can't |
|---|---|
| Read the draft and published galleries, and find photos | Publish anything |
| Edit words and pick photos in the draft | Delete anything |
| Suggest titles and descriptions for photos, which I accept or reject | Change security settings, and I can pause it at any time |

<br>

<img src="img/personal-site/page/7-the-proof.webp" width="100%" alt="The proof">

## The proof: what was checked

| What | Result |
|---|---|
| **Test suite** | 270 tests passed and none failed. 49 browser layout tests were skipped in that run; they run on GitHub for each change, and the latest runs passed |
| **Private photos** | A test reads the finished site and fails if a protected photo's real file address got in. Only a blur may leave the library |
| **Outside companies** | The build fails if a page would load anything from an address that isn't mine |
| **Speed** | The largest picture or heading appeared in 0.26 to 0.34 s, three loads of the home page from my Mac on a fast line |

| Not measured | Where it stands |
|---|---|
| **The brush on old computers** | It adapts by rule, but I have no frame rates from a range of machines |
| **What visitors understand** | No test with visitors |

### Architecture
```mermaid
flowchart LR
  L[Photo library and admin] -->|read-only export| B[Astro build]
  B --> G{Checks}
  G -->|pass| P[Static files on Cloudflare Pages]
  G -->|fail| X[Old version stays up]
  P --> V[Visitor]
```
- **A shared contract.** The export has a written format, and both projects hold an identical copy of it.
- **Strict pages.** The security rules allow no scripts or styles written into the page itself.

### Decisions I made
I worked with Claude Code on the code, and I set the direction.

- **I chose** the horizon as the one idea, and dropped anything that did not fit it.
- **I kept** city and year as the most detail any place on the site may show in words.
- **I split** this site from the photo library, so the public pages can't change anything in it.

---
All site pictures are the live site. Company and school names belong to their owners. Map shapes © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) and Natural Earth. The code is private. © 2026 Charles Bingaman. All rights reserved.
