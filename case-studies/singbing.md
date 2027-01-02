# SingBing: a Mac music player that plays in color

**Code:** [charlesbingaman/SingBing](https://github.com/charlesbingaman/SingBing) (public to read) · Role: product, design and build (solo, AI-assisted) ·
Swift 6 · SwiftUI · Metal · Accelerate · MPSGraph · MusicKit · SQLite

![SingBing playing Fast Car by Tracy Chapman over blue and amber halftone dots, above a glockenspiel with glowing glass bars](img/singbing/hero.jpg)
*A real song, with the Halftone visualizer moving to it behind the page. The app paired the amber cover with blue. The glockenspiel is a 3D render.*

SingBing plays the music I own, from a folder on my Mac. It composes a color scheme for each cover, moves it with the beat, sings along word by word, and can take a song apart
into voice, drums, bass and the rest.

## TL;DR
- **The app:** a native Mac player for a 16-inch screen, with a library, a queue, playlists, lyrics, karaoke, an equalizer with a mixer, and a companion for the iPhone. With a subscription it plays Apple Music too.
- **The idea of its own:** color that is composed, not copied. Eight ways of pairing colors answer the cover, and the song's tempo, beat and sections move them.
- **The hard part:** a neural network that separates a song into four parts, running on the Mac's graphics chip through code written for it. Around it are ten Swift modules, nearly 490 tests and no package dependencies.
- **What it leaves alone:** the music folder. SingBing has permission to read it and none to write. There are no accounts and no analytics.
- **Status:** the first full version is built. It is free, and there is no download yet. Several things still need a real screen, a real phone or a pair of ears, and [the last section names them](#proof-what-is-measured-and-what-is-still-open).

<br>

<img src="img/singbing/page/1-idea.webp" width="100%" alt="Idea, on the page's song bar">

## Idea: one page that belongs to the song

I still own music as files. Most players treat such a folder as a list, and look the same whatever is playing. I wanted the opposite: a screen that could only belong to this song, rich
enough for 16 inches and calm enough to leave on all evening.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="img/singbing/page/map-dark.svg"><img src="img/singbing/page/map-light.svg" width="640" alt="SingBing in the middle. On the Mac: the music folder, the measuring helper and the graphics chip. Over the network: song info, Apple Music and my iPhone."></picture></p>

*Solid lines stay on the Mac. Dotted lines cross the network.*

The glockenspiel at the top is the bing in SingBing. Its bars are the bars of the app's song display: what has played on the left, one bright bar for now, what is coming on the right.
You strike it, and nothing on it turns. The headings on this page work the same way, so you can see how much of the song is left.

![The library: thirteen invented albums in a grid, with the queue beside them](img/singbing/library.jpg)
*The library with the Ribbons visualizer behind it, in the colors of whatever is playing. All albums, names and covers here are invented.*

<br>

<img src="img/singbing/page/2-color.webp" width="100%" alt="Color, on the page's song bar">

## Color: composed for the cover, moved by the music

Taking the main color from a cover is easy, and it fails on the covers that need help most: gray, beige, or six colors shouting at once. SingBing treats the cover as the first voice and
writes a second one for it.

![Six albums with six color schemes, from a neon cover to a gray one and a beige one](img/singbing/schemes.jpg)
*One layout, six covers, and a visualizer moving behind each. The gray cover gets coral, the beige one gets blue.*

- **How it chooses:** the cover is reduced to five color groups in OKLCH, a color space built around how people see. Eight pairing rules are tried in order, and the first that fits wins. A gray cover gets
  an invented accent, a loud one gets a calm partner. Any album can be given another pairing by hand.
- **Always readable:** the accent must reach a contrast of 7:1 on its ground, and tests check the text on the brightest pictures.
- **What moves it:** tempo, beats, sections and energy are measured once per song and stored, so the light is scheduled and never guesses.

![The four visualizers moving side by side: Halftone, Ribbons, Contour and Strings](img/singbing/visualizers.webp)
*Halftone and Ribbons above, Contour and Strings below, each in the colors of its album.*

Motion has limits. Hits that come too close together are made smaller, so there are never more than three flashes in a second. With Reduce Motion on, the picture holds still. Between a third and three quarters
of a visualizer is pure black, which an OLED screen shows by switching those pixels off.

<sub>Read the code: [the composer](https://github.com/charlesbingaman/SingBing/blob/e5cc15ec5ca60bdd065593dba75148700419635c/Sources/LivingColor/Composer.swift) · [the clockwork](https://github.com/charlesbingaman/SingBing/blob/e5cc15ec5ca60bdd065593dba75148700419635c/Sources/LivingColor/Clockwork.swift) · [the shaders](https://github.com/charlesbingaman/SingBing/blob/e5cc15ec5ca60bdd065593dba75148700419635c/Sources/LivingColor/Shaders.swift)</sub>

<br>

<img src="img/singbing/page/3-touch.webp" width="100%" alt="Touch, on the page's song bar">

## Touch: nothing you have to turn

I set one rule for every control: press it or swipe it, but never rotate it. So the volume is a roller that you push up and down, scroll, or drag with a finger. The song itself is the
progress bar, tall enough for a fingertip.

![The control strip below a page with Ribbons behind it: cover, play button, the song as bars, and the volume roller](img/singbing/strip.jpg)
*The strip is on every page. The bars show how loud the song is at each place.*

<table>
<tr>
<td width="50%" valign="top"><img src="img/singbing/edge.jpg" width="100%" alt="The same strip standing on the left edge of the screen"><br><sub><b>Any edge will do.</b> The strip sits at the bottom, top, left or right. Standing up, the song runs from top to bottom.</sub></td>
<td width="50%" valign="top"><img src="img/singbing/command.jpg" width="100%" alt="The search panel with artists, songs, albums and composers for two typed letters"><br><sub><b>Command+K finds it or does it.</b> Two letters bring songs, albums, composers and commands. The arrow keys and Return do the rest.</sub></td>
</tr>
</table>

Playing a song from an album lines up the rest of that album. Up Next goes before it, the history stays above it, and clearing the queue can be undone. Every command has a key, and every key can be changed.

<sub>Read the code: [the volume roller](https://github.com/charlesbingaman/SingBing/blob/e5cc15ec5ca60bdd065593dba75148700419635c/Sources/App/Design/VolumeRoller.swift) · [the song as bars](https://github.com/charlesbingaman/SingBing/blob/e5cc15ec5ca60bdd065593dba75148700419635c/Sources/App/Design/WaveBar.swift) · [the queue](https://github.com/charlesbingaman/SingBing/blob/e5cc15ec5ca60bdd065593dba75148700419635c/Sources/Playback/PlayQueue.swift)</sub>

<br>

<img src="img/singbing/page/4-words.webp" width="100%" alt="Words, on the page's song bar">

## Words: the line you are about to sing

Lyrics come from the file itself or from LRCLIB, a free public collection. Many of them only know when a line begins. For English songs, SingBing listens to the separated voice and works out when each
word is sung, so the color can run through the line.

![Karaoke: a large line of lyrics in color, the cover beside it, and a bar for the voice](img/singbing/karaoke.jpg)
*Karaoke with the singer turned down to 45%. The words are invented as well.*

In Karaoke, one bar decides how much of the singer stays: gone, a quiet guide, or all of it, and any amount between. It works on the songs I own. There is no special karaoke version to find, because the app makes it
from the song.

<sub>Read the code: [finding lyrics](https://github.com/charlesbingaman/SingBing/blob/e5cc15ec5ca60bdd065593dba75148700419635c/Sources/SongInfo/LyricsSearch.swift) · [when each word is sung](https://github.com/charlesbingaman/SingBing/blob/e5cc15ec5ca60bdd065593dba75148700419635c/Sources/SongParts/SungWords.swift)</sub>

<br>

<img src="img/singbing/page/5-inside.webp" width="100%" alt="Inside, on the page's song bar">

## Inside: you are the dot in the middle

Inside the Song puts the four parts around you. Drag the drums closer and they get louder. Move the bass to the left and you hear it from the left. Flick a part away and it is gone, hold it and it plays alone.

![Inside the Song: voice, drums, bass and the rest drawn as living shapes around a small dot](img/singbing/inside.jpg)
*Each part has a shape of its own, and each shape moves with its own sound.*

- **The model:** a BS-RoFormer, trained and published under the MIT license by [Roman Solovyev](https://github.com/ZFTurbo). I run it with my own code on MPSGraph, Apple's layer for the graphics chip, so there is no Python and no machine-learning package in the app.
- **Nothing to wait for:** parts that aren't ready yet play as the original song, then change over without a click. A test listens for that click.
- **The limit:** songs streamed by Apple Music can't be taken apart, equalized or measured. Apple plays them itself, and the app says so.

![The equalizer: a curve over a spectrum in eight colors, with a fader for each band below](img/singbing/equalizer.jpg)
*The equalizer and the mixer are one page. Each band has its color in the curve, in the spectrum and on its fader. One button makes it all black and white.*

<sub>Read the code: [the network](https://github.com/charlesbingaman/SingBing/blob/e5cc15ec5ca60bdd065593dba75148700419635c/Sources/SongParts/Network.swift) · [the splitter](https://github.com/charlesbingaman/SingBing/blob/e5cc15ec5ca60bdd065593dba75148700419635c/Sources/SongParts/Splitter.swift) · [the equalizer](https://github.com/charlesbingaman/SingBing/blob/e5cc15ec5ca60bdd065593dba75148700419635c/Sources/Playback/EqualizerKernel.swift)</sub>

<br>

<img src="img/singbing/page/6-pocket.webp" width="100%" alt="Pocket, on the page's song bar">

## Pocket: the same library on a phone

The iPhone app plays from the Mac over the home network, from files on the phone, or from a folder on a network drive. It has the same colors, the same visualizers and the same way of finding things, laid out
for one thumb.

![Three iPhone screens: the library, a song with the Strings visualizer, and lyrics](img/singbing/phones.jpg)
*The iPhone app in Apple's simulator, with invented music.*

Sharing is off until I switch it on. To pair, both devices show the same six digits and both have to be tapped. The phone then remembers the Mac's certificate, and the Mac keeps only a hash of the phone's key.
The phone app's code isn't public yet. The Mac's side is.

<sub>Read the code: [pairing](https://github.com/charlesbingaman/SingBing/blob/e5cc15ec5ca60bdd065593dba75148700419635c/Sources/Link/Pairing.swift) · [what the Mac hands out](https://github.com/charlesbingaman/SingBing/blob/e5cc15ec5ca60bdd065593dba75148700419635c/Sources/Link/Host.swift)</sub>

<br>

<img src="img/singbing/page/7-quiet.webp" width="100%" alt="Quiet, on the page's song bar">

## Quiet: it reads, and keeps to itself

Somebody's music folder is years of work. So the first rule was that SingBing can't damage it, even with a bug.

- **Reading only:** the app runs in Apple's sandbox, with [five permissions](https://github.com/charlesbingaman/SingBing/blob/e5cc15ec5ca60bdd065593dba75148700419635c/Config/SingBing.entitlements), and the one for the folder allows reading. As a test, a signed copy of the app tried to create, overwrite, rename and delete a file there. macOS refused all four.
- **Its own shelf:** covers, corrections, play counts and playlists go into the app's own storage.
- **Few questions, asked plainly:** missing covers and facts come from MusicBrainz, the Cover Art Archive, Wikipedia, LRCLIB and Apple. They receive names and the length of a song. Each has its own switch, and [one gate](https://github.com/charlesbingaman/SingBing/blob/e5cc15ec5ca60bdd065593dba75148700419635c/Sources/AppSecurity/NetworkGate.swift)
  refuses any address that isn't on the list.
- **A helper with empty hands:** measuring beats needs 500 to 600 MB of memory, so a small helper does it and then quits. It has no network and no folders.
- **Dark when unseen:** paused, hidden or covered, the app draws nothing at all.

<br>

<img src="img/singbing/page/8-proof.webp" width="100%" alt="Proof, on the page's song bar">

## Proof: what is measured and what is still open

| Measured on a MacBook Pro, M5 Pro | Result |
|---|---|
| One frame of the live background, 3472 x 2266 pixels | 0.43 ms on the graphics chip |
| One frame of Strings, Contour, Ribbons, Halftone | 0.10, 0.58, 0.75, 0.79 ms. At 120 a second there are 8.3 ms |
| Ribbons before and after moving its curves to a pass of their own | 2.84 ms, now 0.75 ms |
| Frame rhythm with the app's main thread busy 45 of every 60 ms | steady, 8.3 ms apart |
| Graphics power, Halftone | 0.5 W at 60 frames a second, 1.0 W at 120 |
| Search after a key | 3 to 6 ms |
| Looking through an unchanged music folder | 0.1 s |

| Tested how | What |
|---|---|
| **By nearly 490 automatic tests** | Joins without a gap, equalizer changes without a click, text contrast, flashes, queue and undo, pairing, and that Apple Music files are never shared with a phone |
| **In its real window on GitHub's Macs** | A script clicks and types its way through the app with an invented library, and keeps the pictures |
| **In the iPhone simulator only** | The whole phone app |
| **Not yet** | 120 frames a second judged by eye on the real screen, battery life while playing, touch, sound judged by ear, VoiceOver, Apple Music songs in the newest version, pairing with a real iPhone |

### Architecture
```mermaid
flowchart LR
  FOLDER[Music folder, read only] --> LIB[MusicLibrary: scan, search]
  LIB --> APP[SingBing: the SwiftUI app]
  FOLDER --> PLAY[Playback: queue, gapless, equalizer]
  PARTS[SongParts: voice, drums, bass, the rest] --> PLAY
  PLAY --> APP
  HELPER[Measurer: a helper without permissions] --> AN[Analysis: beats, sections, energy]
  AN --> COLOR[LivingColor: schemes, visualizers]
  COLOR --> APP
  INFO[SongInfo: covers, credits, lyrics] --> GATE[AppSecurity: folder access, network gate]
  INFO --> APP
  CMD[Commands: every action and its key] --> APP
  APP --> LINK[Link: pairing, sharing] --> PHONE[iPhone app]
```
- **Light has its own thread.** The visualizers don't wait for the interface, so a busy list can't make them stutter.
- **Beats are stored, not chased.** A song is measured once. After that the app knows when the next beat falls.
- **Each song goes to the player that may play it.** My own files run through SingBing's engine with everything it can do. Apple Music goes to Apple's player, and one queue holds both.
- **Only Apple's frameworks.** The app has no outside packages. The separation model is the one thing I didn't make.

### How I built it
I wrote the brief, chose the design from sets of prototypes, and set the rules. Claude Code wrote most of the code under them. No interface code was written until the design was settled, and a design system came before the first screen.

**Decisions that shaped it**
- **The folder is read-only, whatever it costs.** Every feature that would rather write into the files had to find another way.
- **Nothing rotates.** A knob looks good in a picture and is awkward under a finger or a mouse. The roller came out of that rule.
- **Color goes beyond the cover.** Plain sampling was the easy answer, and dull covers stayed dull.
- **Free to build and to run.** No paid service, no subscription of its own, no trial. That ruled out several shortcuts.
- **Black is part of the design.** In full screen the space between the panels is switched-off pixels, or frosted glass if you prefer it.

---
Screenshots show the real app. The first one plays real songs, and their covers belong to their owners. All others use a demo library whose albums, artists, covers, lyrics and credits are invented. The Mac pictures were drawn by the app's own views and shaders without a screen, so Liquid Glass highlights are missing. SingBing is an independent
app, not affiliated with Apple. © 2027 Charles Bingaman. All rights reserved.
