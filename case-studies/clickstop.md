# Clickstop: a tethered camera app for the Mac that feels like a lens ring

**Code:** [charlesbingaman/open-tether](https://github.com/charlesbingaman/open-tether) (public to read) · Role: product, design and build (solo, AI-assisted) · First version built overnight, December 24, 2026 · Swift, SwiftUI, ImageCaptureCore, VideoToolbox

![Clickstop's shooting screen above a machined aluminum lens ring](img/clickstop/hero.jpg)
*The shooting screen over the object it is drawn from. The ring is a 3D render; the app is a real screenshot with a simulated camera and my own photos.*

A click stop is the small catch that tells your fingers an aperture ring has reached its next value. Camera apps for the computer usually swap that
feeling for menus. In Clickstop, every exposure value is a ring again: scroll it, drag it with a finger or turn it with the arrow keys,
one click at a time.

## TL;DR
- **What it is:** a native Mac app that runs a Canon camera over USB, files every photo as it lands, and lets you choose the
  good ones before the shoot is over. Live view, focus, brackets, focus stacks, import, culling, a photo library, a page for
  the client's phone and a Lightroom Classic plug-in, in one window.
- **What was hard:** it speaks Canon's USB protocol directly, without Canon's developer kit. It opens the next 45 megapixel photo in
  5 ms. And it is built so that a loose cable, a full drive or a crash can't cost you a photo.
- **How it was built:** I wrote the brief, made the product decisions and tested on my EOS R5. Five Claude Code threads
  worked in parallel on shooting, import, library, design review and competitor research. The first commit was at
  02:55, the first test on the real camera 14 minutes later, and by 09:30 there were 23 merged pull requests and 179 tests.
- **Where it stands:** early. Connection, live view, exposure, tap to focus, capture and copying work on a real EOS R5. The rest has
  been tested only with a simulated camera or sample files. [The full list is below](#what-is-tested-and-what-isnt).

## The problem
In a studio the camera is wired to a computer so everyone can see each photo large, seconds after it is taken. That cable
has three jobs behind it: control the camera, choose the photos, and file them. I wanted one app that does all three, that
is as quick from the keyboard as it is by touch, and that hands the result to Lightroom without an export step. I also wanted it to be
good to look at, because it stays on screen all day.

## Approach and key decisions
- **One control, borrowed from the lens.** Shutter, aperture, ISO, compensation and color temperature are rings with engraved
  marks and a blue index dot. Scroll over one, drag it, use the arrows or type a value: it is always the same object, with the same
  stops as the camera.
- **Not everything is a ring.** After trying it on the real camera I drew a line: values you ride during a shoot stay rings, and settings you choose
  once, such as file format or drive mode, are plain grids.
- **Photos are never at risk.** Clickstop has no command that deletes a photo from the card. It never overwrites a file, and rejecting a photo only marks it.
  Speed work had to fit inside those rules.
- **Apple's rules for structure, ours for character.** Standard toolbar, menus, sheets and shortcuts, and Liquid Glass only on
  controls that float over the picture. The brand shows in the rings, the large numerals and one blue.
- **Fake the camera first.** A simulated camera answers the same USB commands as a real one, with a loose cable and a dying battery on
  request. That is what made overnight work possible without a camera on the desk.

## What it does
![Turning the shutter speed ring, with the live view following](img/clickstop/dial.webp)
*Scrolling over the shutter speed. The picture follows each stop.*

<table>
<tr>
<td width="50%"><img src="img/clickstop/assistants.jpg" alt="Live view with focus peaking and a histogram"><br><sub><b>See before you shoot:</b> focus peaking, false color, highlights and a histogram on the live view.</sub></td>
<td width="50%"><img src="img/clickstop/focus-stack.jpg" alt="Focus stack panel over the live view"><br><sub><b>Stack focus:</b> set the near and far points on the live view and let the camera walk between them.</sub></td>
</tr>
<tr>
<td width="50%"><img src="img/clickstop/grid.jpg" alt="Camera settings as grids"><br><sub><b>Settings that rarely change:</b> file format, white balance, drive and metering are one click away, in plain grids.</sub></td>
<td width="50%"><img src="img/clickstop/marking.jpg" alt="Marking zones on the filmstrip"><br><sub><b>Mark by touch:</b> up to six sets of zones for stars, flags and colors. Size, icon, color and key are all yours.</sub></td>
</tr>
<tr>
<td width="50%"><img src="img/clickstop/import.jpg" alt="Import screen grouping a card into shoots"><br><sub><b>Import a card:</b> photos are grouped by day and by pauses, so a morning and an afternoon become two shoots to name.</sub></td>
<td width="50%"><img src="img/clickstop/library.jpg" alt="Photo library"><br><sub><b>Find a photo:</b> every shoot in one library, with searches such as <code>iso&gt;800 lens:50 is:pick</code>.</sub></td>
</tr>
<tr>
<td width="50%"><img src="img/clickstop/compare.jpg" alt="Two photos side by side with one shared zoom"><br><sub><b>Compare a burst:</b> side by side with one shared zoom. K keeps this photo and rejects the rest.</sub></td>
<td width="50%"><img src="img/clickstop/client.jpg" alt="Client page on two phones"><br><sub><b>Show the client:</b> a page on their phone with hearts and notes, over the studio network. Nothing is uploaded.</sub></td>
</tr>
</table>

![Culling a burst with the arrow keys](img/clickstop/cull.webp)
*Culling with the keyboard: arrows to move, K to keep one photo of a burst and reject the rest, P to pick, 5 for five stars.*

It also takes brackets, focus stacks, intervals and Bulb exposures, saves whole setups to Option-1 to 9, reads a barcode in the
live view to name the next set, keeps a second copy on another drive, and sends photos to Lightroom Classic with
their marks and a develop preset.

I listed 31 features of competing tethering apps from their own web pages. Clickstop has 25 of them, two only in part. Missing are several cameras
at once, wireless, control from an iPhone or iPad, scripting, shared sessions, and white balance shift.

## Four hard problems
**1. Talking to a Canon without Canon.** Canon hands out its developer kit on application. Clickstop doesn't wait for it: it sends
the camera's own USB commands through Apple's ImageCaptureCore framework. The protocol isn't published. I learned the command codes from
[libgphoto2](https://github.com/gphoto/libgphoto2), whose authors worked them out over years, and copied no code. Some things only showed up
on the wire. Apple's header file and documentation disagree on the order of two values in one callback, so Clickstop recognizes the camera's
answer by its exact byte layout instead. The R5 announces each photo once per memory card, so my first try with the real camera saved every photo twice.
Asking for one particular property can hang a camera, so the app never does.

**2. The next photo in 5 ms.** Culling is a rhythm, and a spinner breaks it. Apple's usual image path took 71 ms for a 45 megapixel JPEG, then
blocked the window for another 57 ms to put it on screen. Clickstop decodes on the Mac's video hardware (39 ms, about 60 photos a second with four
at once), hands the result to the screen as shared memory (under 1 ms), and opens the next photos before you reach them.
From arrow key to sharp photo it takes 5 ms at the median and 9 ms at worst, over 64 photos. RAW files are fast too, because it reads the
full-size JPEG that Canon stores inside each one.

**3. Never losing a photo.** Every copy is written under a temporary name, pushed all the way to the drive, read back and compared. Only then
does it get its real name, and only if that name is free. If the cable falls out, the app reconnects, finishes the copy it was making, and
collects whatever was shot in the meantime. With the simulated camera and six cable drops in the middle of a series, 16 of 16 photos arrived.

**4. Testing a camera app without a camera.** The simulator is a small state machine that speaks the same protocol at the same level as the USB cable, so
the whole app runs on it unchanged. Tests can make any command fail on purpose, slow the cable down or pull it out. The camera-independent parts
also build on Linux, which keeps a logic check to seconds.

## Measured, on real hardware
| | Result | Measured on |
|---|---|---|
| Connect to the camera | 1.5 s median | EOS R5 |
| Live view | 28 frames a second | EOS R5 |
| Change a setting | 9 ms median | EOS R5 |
| Copy a photo over the cable | 28 MB/s, limited by a USB 2 cable | EOS R5 |
| Arrow key to a sharp 45 MP photo | 5 ms median, 9 ms worst | MacBook Pro, M5 Pro |
| Open a library of 412 photos | 0.3 to 0.5 s | MacBook Pro, M5 Pro |
| Import, with every copy read back | 1.9 GB/s, internal drive | MacBook Pro, M5 Pro |

## One night, five threads
![23 pull requests merged between 02:55 and 09:30](img/clickstop/night.png)
*Each bar is a merged pull request. From 04:24 on, the threads worked without me.*

I run a project like this as a lead with a small team of agents. Each thread owned one part of the app and its files, wrote down what it learned
in a shared memory, and worked on its own branch. Main accepts only pull requests that build and pass every test on a Mac. A
separate thread reviewed screenshots of the running app against the design system and Apple's guidelines and sent back fixes. The
decisions stayed with me: the name and brand, the ring, the folder rule, which features came first, and what felt wrong with the camera in hand.

## Architecture
```mermaid
flowchart LR
  R5[Canon camera] <-->|USB| ICC[Apple ImageCaptureCore]
  ICC <--> PTP[CanonPTP: commands and events]
  SIM[CameraSimulator: loose cable, low battery] <--> PTP
  PTP <--> CAM[Cameras: what the app asks of any camera, series, focus, checked copies]
  CAM <--> APP[Clickstop: SwiftUI app, rings, live view, culling]
  LT[LiveTools: peaking, false color, guides] --> APP
  ING[Ingest: groups a card into shoots] --> APP
  LIB[Library: search, bursts, photo facts] --> APP
  APP --> SH[Shoots: folders, names, marks]
  SH --> DISK[(Dated folders on the Mac)]
  SH --> LR[Lightroom Classic plug-in]
  APP --> CP[ClientPage: hearts and notes on a phone]
```
Canon's codes live in one module. The screens only know "a camera", so a second brand means a second module and not a second app. The app is
21,000 lines of Swift in nine modules, with no third-party packages.

## What is tested, and what isn't
| How | What |
|---|---|
| **On a real EOS R5** | Connecting, live view, exposure settings, tap to focus, taking photos, copying them, shutter count |
| **With the simulated camera only** | Series, focus stacks, Bulb, movies, setups, reconnecting, battery and drive warnings |
| **With sample files only** | Import from cards, culling, the library, hints for closed eyes and missed focus |
| **Not yet** | EOS R5 C and 5DS R, a real Lightroom catalog (tested against a stand-in), a paid shoot |

The hints for closed eyes and missed focus are words next to a photo. They never mark one.

---
Screenshots show the real app with a simulated camera and my own published photos. Their dates, lenses and exposure values are samples, and the bursts are copies of single photos. Clickstop is an independent app, not affiliated with
Canon or Adobe. © 2026 Charles Bingaman. All rights reserved.
