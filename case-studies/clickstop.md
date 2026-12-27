# Clickstop: the whole photo studio on one Mac

**Code:** [charlesbingaman/clickstop](https://github.com/charlesbingaman/clickstop) (public to read) · Role: product, design and build (solo, AI-assisted) ·
Swift · SwiftUI · USB and Wi-Fi camera protocols · Vision and Apple's on-device models · Noise encryption

![Clickstop's shooting screen above a machined aluminum lens ring](img/clickstop/hero.jpg)
*The shooting screen over the object it is drawn from. The ring is a 3D render; the app is a real screenshot with a simulated camera and my own photos.*

Clickstop runs the camera from the Mac, by cable or over Wi-Fi. It shows the shoot to everyone in the room, watches the set for mistakes, and
files and sorts every photo before the lights are off. All of it happens in the studio: no account, no server, no upload.

## TL;DR
- **What it is:** a native Mac app for shooting with the camera connected: live view and full exposure control, a command bar that takes plain sentences, a remote for any phone or tablet,
  a page for the client, voice commands, assistants that check each photo, culling, import and a photo library, with a direct line into Lightroom Classic.
- **Cameras:** Canon EOS R5, R5 C and 5DS R, and the first Sony, an A5100. I have tried the R5 and the A5100 with a real camera; the other two are waiting for one. More models are coming.
- **What is under it:** the camera's own protocol spoken directly over USB and over Wi-Fi, without the maker's developer kit. A 45 megapixel photo on screen 5 ms after
  the key. End-to-end encryption that works in a browser without a certificate. More than 780 tests, no package dependencies.
- **Why it runs on the device:** a client's unreleased product or a portrait session has no business on somebody else's computer. Speech, picture analysis, captions and
  search all run on the Mac. The app has no code that calls a web server.
- **Where it stands:** early. It runs my own EOS R5 by cable and over Wi-Fi, and an A5100 by cable. Some parts have only met a simulated camera, and
  [the last table says which](#proof-what-is-measured-and-what-is-tested).

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/clickstop/page/1-idea-dark.svg"><img src="img/clickstop/page/1-idea-light.svg" width="100%" alt="Idea, on the ring of sections"></picture>

## Idea: powerful tools, joined up, that stay in the room

A studio shoot usually runs on a chain of separate tools: one program holds the camera, another chooses photos, a cloud gallery shows them to the client, another
app is the remote control. Each link is good, but the chain is slow, and photos leave the room on the way.

I wanted to see what happens when one app takes in all of it, adapts to what is already on the table (any phone, any second screen, Lightroom, Apple's Shortcuts) and does the thinking
locally. That is how I think good software will be built: join powerful tools together, bend them to the job, and keep processing and privacy on the device,
even when the code is there for anyone to read.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="img/clickstop/page/map-dark.svg"><img src="img/clickstop/page/map-light.svg" width="640" alt="Clickstop on the Mac, with the camera, voice, screens, phones, drive, Lightroom and Shortcuts around it, all on the studio's own network"></picture></p>

*Solid lines are cables or the Mac itself. Dotted lines cross the studio's own network.*

A click stop is the small catch that tells your fingers a lens ring has reached its next value. Every exposure value in Clickstop is such a ring: scroll it, drag it with a finger, turn it with
the arrow keys, or type. This page is one too. Each heading below turns it by a click.

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/clickstop/page/2-cable-dark.svg"><img src="img/clickstop/page/2-cable-light.svg" width="100%" alt="Cable, on the ring of sections"></picture>

## Cable: speaking the camera's own language

Canon hands out its developer kit on application. Clickstop doesn't wait for it. It sends the camera's own commands through Apple's ImageCaptureCore, and learns from the camera which values it
accepts right now, so a dial can never offer an aperture that the lens doesn't have.

![The shutter dial turning click by click while the live view and the histogram follow](img/clickstop/dial.webp)
*The shutter dial, one click at a time. The picture and the histogram follow.*

- **Everything the shoot needs:** exposure in M, Av, Tv, P and Fv, tap to focus, fine focus steps, focus stacks, brackets, intervals, Bulb, movies, and several cameras fired by one press.
- **Light you can measure:** histogram, waveform, RGB parade, vectorscope and zones, on the live view and on photos, with measuring points that stay put between shots.
- **Protocol work:** the command codes come from reading [libgphoto2](https://github.com/gphoto/libgphoto2), whose authors worked them out over years; no code is copied. The rest showed up on the wire.
  Apple's header and documentation disagree on the order of two values in one callback, so the app recognizes the camera's answer by its byte layout. The R5 announces each photo once per memory card,
  so my first try with the real camera saved everything twice. Asking for one particular property can hang a camera, so the app never does.
- **A second brand:** Sony cameras speak a dialect of the same protocol, so they got [a module of their own](https://github.com/charlesbingaman/clickstop/tree/main/Sources/SonyPTP) and the same screens. An A5100 on PC Remote writes nothing to its memory card,
  so the only copy of each photo is the one Clickstop fetches. It fetches it at once and says so on the screen.

<table>
<tr>
<td width="50%"><img src="img/clickstop/assistants.jpg" alt="Live view with focus peaking and a histogram"><br><sub><b>See before you shoot.</b> Focus peaking, false color, highlights and a histogram on the live view.</sub></td>
<td width="50%"><img src="img/clickstop/focus-stack.jpg" alt="Focus stack panel over the live view"><br><sub><b>Stack focus.</b> Set the near and far points and let the camera walk between them.</sub></td>
</tr>
<tr>
<td width="50%"><img src="img/clickstop/few-controls.jpg" alt="The shooting screen with three large dials and only a few settings"><br><sub><b>Start with little.</b> A first shoot shows three dials and three settings. One button brings the rest.</sub></td>
<td width="50%"><img src="img/clickstop/controls-below.jpg" alt="The shooting screen with the filmstrip on the left and the controls below the picture"><br><sub><b>Arrange the desk.</b> Six layouts put photos and controls on the side you want. Here the photos are left and the controls below.</sub></td>
</tr>
</table>

Read the code: [PTP.swift](https://github.com/charlesbingaman/clickstop/blob/main/Sources/PTP/PTP.swift), [CameraSession.swift](https://github.com/charlesbingaman/clickstop/blob/main/Sources/CanonPTP/CameraSession.swift), [Scopes.swift](https://github.com/charlesbingaman/clickstop/blob/main/Sources/LiveTools/Scopes.swift)

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/clickstop/page/3-wireless-dark.svg"><img src="img/clickstop/page/3-wireless-light.svg" width="100%" alt="Wireless, on the ring of sections"></picture>

## Wireless: the same session without the cable

Over Wi-Fi the camera speaks the same commands in different envelopes. So Wi-Fi is one new transport, and everything above it stayed as it was: live view, dials, series and copying don't know
which one they are on.

- **Finding it:** the Mac searches the network (SSDP), then opens two TCP connections (PTP/IP). The first time, someone presses OK on the camera. After that it knows the Mac.
- **Leaving and coming back:** out of reach, photos stay on the card and are copied when the camera returns. Half a file is never accepted, and no command is ever sent twice.
- **Cable first:** if both are there, the cable takes over by itself, because it is faster.

My own R5 works over Wi-Fi. Weak, cut and silent links are tested with a simulated camera behind real network connections.

Read the code: [WirelessTransport.swift](https://github.com/charlesbingaman/clickstop/blob/main/Sources/Wireless/WirelessTransport.swift), [PTPIP.swift](https://github.com/charlesbingaman/clickstop/blob/main/Sources/Wireless/PTPIP.swift), and
[the tests that cut the link in the middle of a photo](https://github.com/charlesbingaman/clickstop/blob/main/Tests/WirelessTests/WirelessTests.swift)

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/clickstop/page/4-screens-dark.svg"><img src="img/clickstop/page/4-screens-light.svg" width="100%" alt="Screens, on the ring of sections"></picture>

## Screens: everyone sees it, nobody uploads it

![The remote control on a phone and a tablet](img/clickstop/remote.jpg)
*The remote on a phone and a tablet. Scan a code on the Mac and it opens in the browser: nothing to install, on any brand of phone.*

- **Control from any phone or tablet:** live view with tap to focus, the dials, the shutter with a timer, and the last photos with stars. One page of about 80 KB.
- **A page for the client:** hearts, and notes pinned to a spot in the photo, which arrive in the app at once.
- **A second display:** the newest photo or the live view, full size, without controls.

![The client's page on a tablet and a phone](img/clickstop/client.jpg)
*The client's page. Tapping the picture leaves a numbered note exactly there.*

**The hard part was the lock.** Browsers offer their own encryption only to sites with a certificate, and a Mac on a studio network can't have one without installing something on every guest's phone.
So the page brings its own: the [Noise protocol](https://noiseprotocol.org) (IK, Curve25519, ChaCha20-Poly1305, SHA-512), in the browser on one side and Apple's CryptoKit on the other, tested against
published values. For the remote, the code in the QR link lets in one device and is then used up, ten wrong numbers turn typing off, and a recorded message is refused when it is sent again. The photographer sees who is in and can remove
them. Neither page can delete a photo.

What remains: the page itself first arrives over plain HTTP, so someone who controls the network could swap it. The app's documentation says so, and says what to do about it.

Read the code: [NoiseReply.swift](https://github.com/charlesbingaman/clickstop/blob/main/Sources/ClientPage/NoiseReply.swift), [LockedPage.swift](https://github.com/charlesbingaman/clickstop/blob/main/Sources/ClientPage/LockedPage.swift), and
[the tests that try to break in](https://github.com/charlesbingaman/clickstop/blob/main/Tests/ClientPageTests/LockedPageTests.swift)

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/clickstop/page/5-assistant-dark.svg"><img src="img/clickstop/page/5-assistant-light.svg" width="100%" alt="Assistant, on the ring of sections"></picture>

## Assistant: a second pair of eyes that never leaves the Mac

Shooting is a two-person job that is often done by one. The assistants take the second person's part: they watch, and they say something. They never mark, move or delete a photo.

![Typing "f8, ISO 200 and a bit warmer" turns the dials, and "a stop brighter, crop to 4:5" changes the open photo](img/clickstop/command.webp)
*The command bar. One sentence sets the camera, the next brightens and crops the open photo, and a question gets its answer from the manual.*

**Or just type it.** Press ⌘K and write what you want: `f8, ISO 200 and a bit warmer`, `focus stack, front to back, 20 photos`, `4 stars and next photo`. The first line shows what Clickstop understood and how the camera is set now, and nothing happens
until you press Return. If a part makes no sense to it, it names that part. If the missing part could change the picture, it takes no photo.

I built this [on fixed rules](https://github.com/charlesbingaman/clickstop/tree/main/Sources/CommandBox) and not on a language model, because the same words must always do the same thing to a camera. Questions work too: "why is my live view black" shows the passage of the manual that answers it. I kept
68 questions aside until the matching was done. The right page came first for 58 of them; with the old search it was 19.

The assistants themselves:

- **Watch the set.** Each new photo is compared with the approved one. A bumped tripod, a flash that didn't fire, a color shift or a moved prop shows up as a few words under the photo.
- **Find dust and hair.** A tour from speck to speck at full size. On ten product photos with planted flaws it found all 28 hairs and 74% of the specks. Apple's language model couldn't see them at all, so this is
  [a search of my own](https://github.com/charlesbingaman/clickstop/blob/main/Sources/Assist/SpotFinder.swift).
- **Follow a group.** It keeps track of every face through a series and says who has no good photo yet.
- **Listen.** "Camera, next set, two stops down, mark that one" is recognized on the Mac and [turned into commands](https://github.com/charlesbingaman/clickstop/blob/main/Sources/Assist/SpokenCommand.swift). Of 36 recorded sentences it understood 32 and got none wrong.
  My first live try went less well: it obeyed its own spoken answers. That is fixed, and the live test is still to be repeated.
- **Describe.** Captions, keywords and plain-word search (`red dress, laughing, looking left`) from Apple's on-device model.
- **Learn my taste.** After 25 groups of similar photos it starts to suggest by what I pick, but only once that beats the standard rules on my own past choices. It gives its reasons.

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/clickstop/page/6-choose-dark.svg"><img src="img/clickstop/page/6-choose-light.svg" width="100%" alt="Choose, on the ring of sections"></picture>

## Choose: 5 ms from key to photo

![Going through a burst on the photo page, keeping one photo, picking the next and giving it five stars](img/clickstop/cull.webp)
*The new photo page. Arrows to move, K to keep one photo of a burst and reject the rest, P to pick, 5 for five stars. For an upright photo the filmstrip moves to the side.*

There used to be a different view for a photo during a shoot, in the library and on a card. Now it is one page with the same keys everywhere. Exposure, color temperature, crop, histogram and the camera's data sit in a column beside the photo, so
they never cover it, and the filmstrip and the column can be dragged to any size. The adjustments are a first look: the file stays as the camera wrote it, and Lightroom Classic is given them as normal settings.

Choosing photos is a rhythm, and a spinner breaks it. Apple's usual path took 71 ms to open a 45 megapixel JPEG and then blocked the window for another 57 ms to show it. Clickstop
[opens photos on the Mac's video hardware](https://github.com/charlesbingaman/clickstop/blob/main/Sources/Clickstop/PhotoDecoder.swift), hands them to the screen
[as shared memory](https://github.com/charlesbingaman/clickstop/blob/main/Sources/Clickstop/Picture.swift) and prepares the next ones before you get there. RAW files are as quick, because Canon stores a full-size JPEG inside each one.

<table>
<tr>
<td width="50%"><img src="img/clickstop/compare.jpg" alt="Four photos of a burst side by side, the last one marked as softer than its group"><br><sub><b>Compare a burst.</b> Up to four side by side with one shared zoom. The app has already noticed that the last one is softer than its group.</sub></td>
<td width="50%"><img src="img/clickstop/marking.jpg" alt="Marking zones on the filmstrip"><br><sub><b>Mark by touch or key.</b> Zones of any size for stars, flags and colors, with your own steps behind them.</sub></td>
</tr>
</table>

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/clickstop/page/7-keep-dark.svg"><img src="img/clickstop/page/7-keep-light.svg" width="100%" alt="Keep, on the ring of sections"></picture>

## Keep: a photo is safe before it has a name

<table>
<tr>
<td width="50%"><img src="img/clickstop/import.jpg" alt="Import screen grouping a card into shoots"><br><sub><b>Import a card.</b> Photos are grouped by day and by pauses, so a morning and an afternoon become two shoots to name.</sub></td>
<td width="50%"><img src="img/clickstop/library.jpg" alt="Photo library"><br><sub><b>Find a photo.</b> Every shoot in one library, with searches such as <code>iso&gt;800 lens:50 is:pick</code>.</sub></td>
</tr>
</table>

Speed had to fit inside three rules: no command that deletes a photo from the card, no file ever overwritten, and "reject" only marks.

- **Every copy is proven.** It is written [under a temporary name](https://github.com/charlesbingaman/clickstop/blob/main/Sources/Cameras/PhotoStore.swift), pushed all the way to the drive, read back and compared. Only then does it get its real name, and only if that name is free.
- **A loose cable costs nothing.** The app reconnects, finishes the copy and collects what was shot in the meantime. With six cable drops in the middle of a series, 16 of 16 photos arrived.
- **It hands over cleanly.** Dated folders, a second copy on another drive, and photos placed in Lightroom Classic with their marks, captions and a develop preset. 17 Shortcuts actions and an AppleScript dictionary open the rest:

```applescript
tell application "Clickstop"
    set aperture to "8"
    set newPhoto to take photo
    set stars of newPhoto to 5
end tell
```

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/clickstop/page/8-proof-dark.svg"><img src="img/clickstop/page/8-proof-light.svg" width="100%" alt="Proof, on the ring of sections"></picture>

## Proof: what is measured and what is tested

| Measured on real hardware | Result | On |
|---|---|---|
| Live view | 28 frames a second | EOS R5 |
| Change a setting | 9 ms median | EOS R5 |
| Copy a photo over the cable | 28 MB/s, the limit of my USB 2 cable | EOS R5 |
| Arrow key to a sharp 45 MP photo | 5 ms median, 9 ms worst of 64 | MacBook Pro, M5 Pro |
| Open a library of 412 photos | 0.3 to 0.5 s | MacBook Pro, M5 Pro |
| Import, with every copy read back | 1.9 GB/s | MacBook Pro, M5 Pro |

| Tested how | What |
|---|---|
| **On my EOS R5** | Control by cable and over Wi-Fi, live view that turns with vertical photos, exposure, tap to focus, taking and copying photos, shutter count, photos arriving in Lightroom |
| **On a Sony A5100** | Live view, settings and photos, by cable |
| **On my iPhone** | The remote control |
| **In Chromium, Firefox and WebKit** | The encryption of the remote and the client page |
| **Simulated camera only** | Wi-Fi with a poor connection, series, focus stacks, Bulb, movies, several cameras, reconnecting, battery and drive warnings, all other Sony models |
| **Sample photos or recordings only** | Import, culling, library, all assistants, voice commands, the command bar |
| **Not yet** | The R5 C and 5DS R with a camera in hand, adjustments arriving in Lightroom, a paid shoot |

### Architecture
```mermaid
flowchart LR
  subgraph camera[Reaching the camera]
    USB[USB through ImageCaptureCore] --> PTP
    WIFI[Wireless: PTP/IP over TCP] --> PTP
    SIM[CameraSimulator] -.-> PTP
    PTP[CanonPTP and SonyPTP: commands, events, values] --> CAM[Cameras: any camera, series, checked copies]
  end
  CAM --> APP[Clickstop: the SwiftUI app]
  LIVE[LiveTools: scopes, peaking, guides] --> APP
  ASSIST[Assist: set, dust, groups, speech, taste] --> APP
  LIB[Library and Ingest: facts, bursts, search, import] --> APP
  BOX[CommandBox and Manual: typed sentences, questions] --> APP
  LOOKS[Looks: exposure, color, crop] --> APP
  APP --> SHOOTS[Shoots: folders, names, marks] --> LR[Lightroom Classic]
  APP --> PAGE[ClientPage: encrypted remote and client pages]
  APP --> AUTO[Automation: Shortcuts and AppleScript]
```
- **Each brand lives in one module.** The screens only know "a camera". Sony tested that idea: it came as one more module and not as another app.
- **The camera is replaceable.** The simulator answers at the lowest level, as a cable or a network would, so the whole app runs on it unchanged. Tests can fail any command, slow the link or pull it out.
- **The logic needs no window.** All but the app itself are modules without screens, so most of the tests run without opening the app.

### How I built it
I wrote the brief, made the product decisions and tested with the camera in my hands. I worked with Claude Code, and held it to a standard: nothing reaches the main branch until the app
builds and every test passes on a Mac, and the running app is reviewed on screen, not only in code.

**Decisions that shaped it**
- **A photo is never at risk.** This came first, and speed had to fit inside it.
- **The thinking stays on the Mac.** I chose Apple's on-device models and my own algorithms over a cloud service.
- **A ring only where a ring is right.** With the camera in hand, I kept rings for values you ride during a shoot, and moved settings you choose once into plain grids.
- **Good enough gets sent back.** I turned down a look-alike of Apple's glass switch, because it wasn't the real thing.

**Built on Apple's guidelines and its current tools**
- **Structure follows the [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/):** a standard toolbar, menus, sheets, settings window and shortcuts, SF Symbols, and the system font for text.
  Liquid Glass sits only on controls that float over the picture. The rings, with their large numerals and headings in the app's own typeface, are the deliberate exception, and VoiceOver can turn them like any slider.
- **It respects the person's settings:** light and dark, Increase Contrast, Reduce Transparency and Reduce Motion.
- **Modern Swift:** SwiftUI, with AppKit where the Mac needs it. 16 of the 18 modules compile in Swift 6 mode, where the compiler itself checks for data races.
- **Apple's frameworks instead of packages:** ImageCaptureCore for the camera, Network for the pages on phones, VideoToolbox and IOSurface for the picture, CryptoKit for encryption, Vision, SpeechAnalyzer and Foundation Models
  for what the Mac understands, and App Intents for Shortcuts.

---
Screenshots show the real app and its real pages with a simulated camera and my own photos. The burst in the culling pictures is one photo, copied and in one frame blurred for the demo. Dates, lenses, exposure values and client marks are samples. Clickstop is an independent app, not affiliated with
Canon, Adobe or Apple. © 2026 Charles Bingaman. All rights reserved.
