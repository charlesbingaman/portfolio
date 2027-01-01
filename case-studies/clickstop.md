# Clickstop: the whole photo studio on one Mac

**Website:** [charlesbingaman.github.io/clickstop](https://charlesbingaman.github.io/clickstop/) · **Code:** [charlesbingaman/clickstop](https://github.com/charlesbingaman/clickstop) (public to read) · Role: product, design and build (solo, AI-assisted) ·
Swift · SwiftUI · USB and Wi-Fi camera protocols · Vision and Apple's on-device models · Noise encryption

![Clickstop's shooting screen above a machined aluminum lens ring](img/clickstop/hero.jpg)
*The shooting screen over the object it is drawn from. The ring is a 3D render; the app is a real screenshot with a simulated camera and my own photos.*

Clickstop runs the camera from the Mac, by cable or over Wi-Fi. It shows the shoot to everyone in the room, watches the set for mistakes, and
files and sorts every photo before the lights are off. All of it happens in the studio: no account, no server, no upload.

## TL;DR
- **What it is:** a native Mac app for shooting with the camera connected: live view and full exposure control, a bar that takes typed commands, a remote for any phone or tablet, a page for the client,
  voice commands, assistants that check each photo, culling, first adjustments, import, export and a photo library, with a direct line into Lightroom Classic.
- **Cameras:** Canon EOS R5, R5 C and 5DS R are currently supported, and all three have been tried with the real camera. Most other EOS cameras can be connected too, but so far only simulated ones have been. More brands are coming soon.
- **What is under it:** the camera's own protocol spoken directly over USB and over Wi-Fi, without the maker's developer kit. End-to-end encryption that works in a browser without a certificate.
  RAW files developed on the graphics chip, 5 to 18 ms per step of a slider. 65,000 lines of Swift in 19 modules, more than 830 tests, no package dependencies.
- **Why it runs on the device:** a client's unreleased product or a portrait session has no business on somebody else's computer. Speech, picture analysis, captions and
  search all run on the Mac. Clickstop has no server that a photo could go to.
- **Where it stands:** version 1.0 is on its way to the Mac App Store, but not there yet. Everything is open for 14 days. After that, live view and the camera's controls stay free, and one payment keeps the rest. It runs my own EOS R5 by cable and over Wi-Fi.
  The newest screens have only met a simulated camera, and [the last table says which](#proof-what-is-measured-and-what-is-tested).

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
*The shutter dial, a third of a stop per click. The picture and the histogram follow.*

- **Everything the shoot needs:** exposure in M, Av, Tv, P and Fv, tap to focus, fine focus steps, focus stacks, brackets, intervals, Bulb, movies, and several cameras fired by one press.
- **As much as you need:** a new user starts with three dials and three buttons, chosen by what they shoot. One button brings everything else, and takes it away again.
- **Light you can measure:** histogram, waveform, RGB parade, vectorscope and zones, on the live view and on photos, with measuring points that stay put between shots.
- **Protocol work:** the command codes come from reading [libgphoto2](https://github.com/gphoto/libgphoto2), whose authors worked them out over years; no code is copied. The rest showed up on the wire.
  Apple's header and documentation disagree on the order of two values in one callback, so the app recognizes the camera's answer by its byte layout. The R5 announces each photo once per memory card,
  so my first try with the real camera saved everything twice. Asking for one particular property can hang a camera, so the app never does.

<table>
<tr>
<td width="50%"><img src="img/clickstop/assistants.jpg" alt="Live view in false color with its legend and a histogram"><br><sub><b>See before you shoot.</b> False color shows exposure as zones. Focus peaking, highlight warnings and a histogram work on the live view too.</sub></td>
<td width="50%"><img src="img/clickstop/focus-stack.jpg" alt="Focus stack panel over the live view"><br><sub><b>Stack focus.</b> Set the near and far points and let the camera walk between them.</sub></td>
</tr>
</table>

Read the code: [PTP.swift](https://github.com/charlesbingaman/clickstop/blob/main/Sources/PTP/PTP.swift), [CameraSession.swift](https://github.com/charlesbingaman/clickstop/blob/main/Sources/CanonPTP/CameraSession.swift), [Scopes.swift](https://github.com/charlesbingaman/clickstop/blob/main/Sources/LiveTools/Scopes.swift)

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/clickstop/page/3-wireless-dark.svg"><img src="img/clickstop/page/3-wireless-light.svg" width="100%" alt="Wireless, on the ring of sections"></picture>

## Wireless: the same session without the cable

Over Wi-Fi the camera speaks the same commands in different envelopes. So Wi-Fi is one new transport, about 800 lines, and everything above it stayed as it was: live view, dials, series and copying don't know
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

## Assistant: say it, type it, or let it watch

![Typing f8, ISO 200 into the bar at the top of the window](img/clickstop/ask.webp)
*The bar shows what it understood before anything happens. Return does it.*

**Type what you want.** The bar in the title bar takes a sentence the way a photographer would say it: `f8, iso 200`, `focus stack, front to back, 20 photos`, `turn on focus peaking`.
Questions are answered from the app's own manual, and never set anything off. If only half of a sentence makes sense, the bar does that half and says what it left out. But it never takes a photo on a guess.

I tried Apple's on-device language model for spoken commands. It got 26 of 51 test sentences right and 9 wrong, and once it took a photo that nobody had asked for.
[Plain rules](https://github.com/charlesbingaman/clickstop/blob/main/Sources/Assist/SpokenGrammar.swift) read 47 of the same 51, at once. So the model writes captions, and rules move the camera, [in the bar](https://github.com/charlesbingaman/clickstop/blob/main/Sources/CommandBox/WishReader.swift) as well.

**A second pair of eyes.** Shooting is a two-person job that is often done by one. The assistants take the second person's part: they watch, and they say something. They never mark, move or delete a photo.

- **Watch the set.** Each new photo is compared with the approved one. A bumped tripod, a flash that didn't fire, a color shift or a moved prop shows up as a few words under the photo.
- **Find dust and hair.** A tour from speck to speck at full size. On ten product photos with planted flaws it found all 28 hairs and 74% of the specks. Apple's language model couldn't see them at all, so this is
  [a search of my own](https://github.com/charlesbingaman/clickstop/blob/main/Sources/Assist/SpotFinder.swift).
- **Follow a group.** It keeps track of every face through a series and says who has no good photo yet.
- **Listen.** "Camera, f2.8, ISO 400, and take a photo" is recognized on the Mac and carried out in that order. In my first live try the app heard its own spoken answers and obeyed them,
  again and again. Now it [drops its own voice](https://github.com/charlesbingaman/clickstop/blob/main/Sources/Assist/Conversation.swift), judging by when a word was said and not by when it arrives. That version has been tested with recordings, not yet with a live voice.
- **Describe.** Captions, keywords and plain-word search (`red dress, laughing, looking left`) from Apple's on-device model.
- **Learn my taste.** After 25 groups of similar photos it starts to suggest by what I pick, but only once that beats the standard rules on my own past choices. It gives its reasons.

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/clickstop/page/6-choose-dark.svg"><img src="img/clickstop/page/6-choose-light.svg" width="100%" alt="Choose, on the ring of sections"></picture>

## Choose: pick, adjust and move on

![Culling with the arrow keys and star ratings](img/clickstop/cull.webp)
*Culling with the keyboard: arrows to move, stars and flags by key. K keeps one photo of a burst and rejects the rest.*

Choosing photos is a rhythm, and a spinner breaks it. Apple's usual path took 71 ms to open a 45 megapixel JPEG and then blocked the window for another 57 ms to show it. Clickstop
[opens photos on the Mac's video hardware](https://github.com/charlesbingaman/clickstop/blob/main/Sources/Clickstop/PhotoDecoder.swift), hands them to the screen
[as shared memory](https://github.com/charlesbingaman/clickstop/blob/main/Sources/Clickstop/Picture.swift) and prepares the next ones before you get there. A step to the next full-size photo takes about 32 ms, with all the editing controls open.
RAW files take the same path, because Canon stores a full-size JPEG inside each one.

![Turning down the exposure and warming the picture](img/clickstop/adjust.webp)
*Exposure in stops, then color temperature. The original file is never changed.*

**Adjust while the set is still up.** A client judges what they see, so the first correction belongs in the shoot and not a day later. Exposure moves in stops, white balance in kelvin, and one look can go to the
whole group or to every new photo as it arrives.

- **A RAW doesn't jump.** Two programs rarely draw the same RAW alike. So Clickstop [learns the camera's look](https://github.com/charlesbingaman/clickstop/blob/main/Sources/Clickstop/RawPhoto.swift) from the JPEG inside each file and applies it on the graphics chip.
  In tests with R5 and 5DS R samples the result came within 1 to 2.5 of 255 levels of the camera's own picture.
- **Lightroom gets settings, not a flattened copy.** Exposure, temperature, tint and crop arrive as normal sliders that can still be moved.
- **One screen for a large photo.** From the live view, the library or a memory card, it is the same page with the same keys.

<table>
<tr>
<td width="50%" valign="top"><img src="img/clickstop/compare.jpg" alt="Two photos side by side with one shared zoom"><br><sub><b>Compare a burst.</b> Side by side with one shared zoom. The app has already noticed that the right one is softer than its group.</sub></td>
<td width="50%" valign="top"><img src="img/clickstop/marking.jpg" alt="Marking zones on the filmstrip"><br><sub><b>Mark by touch or key.</b> Zones of any size for stars, flags and colors, with your own steps behind them.</sub></td>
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
- **A loose cable costs nothing.** The app reconnects, finishes the copy and collects what was shot in the meantime. With a simulated camera, 200 pulled cables in the middle of a copy and a shoot of 10,000 photos did not lose one.
- **It hands over cleanly.** Copy and paste works between shoots, the Finder and other apps. Export goes to AirDrop, Mail, Messages, a folder or Lightroom, upright, in sRGB and with the copyright inside. There are dated folders, a second copy on another drive, and photos placed in Lightroom Classic with their marks, captions and a develop preset. 17 Shortcuts actions and an AppleScript dictionary open the rest:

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
| Copy a photo over a fast cable | 49 MB/s median, four RAW files of 21 to 22 MB | EOS R5 |
| Arrow key to the next full-size JPEG | 32 ms median, wide photos, next ones loaded ahead | MacBook Pro, M5 Pro |
| One step of an adjustment on a RAW | 5 to 18 ms, R5 and 5DS R sample files | GitHub's Mac |
| First arrow key in a library of 20,000 photos | 0.25 s | GitHub's Mac |
| Open a library of 412 photos | 0.3 to 0.5 s | MacBook Pro, M5 Pro |
| Import, with every copy read back | 1.9 GB/s | MacBook Pro, M5 Pro |

| Tested how | What |
|---|---|
| **On my EOS R5** | Control by cable and over Wi-Fi, live view that turns with vertical photos, exposure, tap to focus, taking and copying photos, shutter count, photos arriving in Lightroom |
| **On a real EOS R5 C and 5DS R** | Connecting, live view, saving photos |
| **On my iPhone** | The remote control |
| **In Chromium, Firefox and WebKit** | The encryption of the remote and the client page |
| **Simulated camera only** | All screens that are new in 1.0, Wi-Fi with a poor connection, series, focus stacks, Bulb, movies, several cameras, reconnecting, battery and drive warnings |
| **Sample photos or recordings only** | Import, culling, adjusting, export, library, all assistants, voice and typed commands |
| **Not yet** | Other EOS models with a camera in hand, adjustments arriving in a real Lightroom catalog, a paid shoot |

### Architecture
```mermaid
flowchart LR
  subgraph camera[Reaching the camera]
    USB[USB through ImageCaptureCore] --> PTP
    WIFI[Wireless: PTP/IP over TCP] --> PTP
    SIM[CameraSimulator] -.-> PTP
    PTP[CanonPTP: commands, events, values] --> CAM[Cameras: any camera, series, checked copies]
  end
  CAM --> APP[Clickstop: the SwiftUI app]
  LIVE[LiveTools: scopes, peaking, guides] --> APP
  ASSIST[Assist: set, dust, groups, speech, taste] --> APP
  ASK[CommandBox: typed commands, answers from the manual] --> APP
  LIB[Library and Ingest: facts, bursts, search, import] --> APP
  APP --> SHOOTS[Shoots: folders, names, marks] --> LR[Lightroom Classic]
  APP --> PAGE[ClientPage: encrypted remote and client pages]
  APP --> AUTO[Automation: Shortcuts and AppleScript]
```
- **Canon lives in one module.** The screens only know "a camera", so the next brand is one more module and not another app. A first one for Sony already runs my A5100 on the same screens. It is not part of version 1.0.
- **The camera is replaceable.** The simulator answers at the lowest level, as a cable or a network would, so the whole app runs on it unchanged. Tests can fail any command, slow the link or pull it out.
- **The logic needs no Mac.** 17 of the 19 modules don't depend on the app's screens, so most checks take seconds, and also run on Linux.
- **One code, two builds.** The App Store version runs in Apple's sandbox and sees only the folders you choose. A script checks its signature, its permissions and what it leaves out on every change. macOS asks Apple about the purchase, and the app only learns whether there was one.
- **It stays quick when it is full.** A test library of 20,000 photos found an arrow key that took 8.2 seconds. It now takes 0.25.

### How I built it
I wrote the brief, made the product decisions and tested with the camera in my hands. I worked with Claude Code, and held it to a standard: nothing reaches the main branch until the app
builds and every test passes on a Mac, and the running app is reviewed on screen, not only in code.

**Decisions that shaped it**
- **A photo is never at risk.** This came first, and speed had to fit inside it.
- **The thinking stays on the Mac.** I chose Apple's on-device models and my own algorithms over a cloud service.
- **A ring only where a ring is right.** With the camera in hand, I kept rings for values you ride during a shoot, and moved settings you choose once into plain grids.
- **Good enough gets sent back.** I turned down a look-alike of Apple's glass switch, because it wasn't the real thing. The first adjustment sliders went back too, until they counted in stops and kelvin.
- **A shoot support app, not a final editor.** That sentence decides what stays out.

**Built on Apple's guidelines and its current tools**
- **Structure follows the [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/):** a standard toolbar, menus, sheets, settings window and shortcuts, SF Symbols, and the system font for text.
  Liquid Glass sits only on controls that float over the picture. The rings, with their large numerals and headings in the app's own typeface, are the deliberate exception, and VoiceOver can turn them like any slider.
- **Every control works by keyboard.** A test opens about 30 windows and panels and compares what VoiceOver finds there with what the Tab key reaches.
- **It respects the person's settings:** light and dark, Increase Contrast, Reduce Transparency and Reduce Motion.
- **Modern Swift:** SwiftUI, with AppKit where the Mac needs it. 17 of the 19 modules compile in Swift 6 mode, where the compiler itself checks for data races.
- **Apple's frameworks instead of packages:** ImageCaptureCore for the camera, Network for the pages on phones, VideoToolbox, IOSurface, Core Image and Metal for the picture, CryptoKit for encryption, Vision, SpeechAnalyzer and Foundation Models
  for what the Mac understands, and App Intents for Shortcuts.

---
Screenshots show the real app and its real pages with a simulated camera and my own photos. The window says EOS R5 because the simulated camera answers as one. The burst in the comparison is one photo, copied and in one frame blurred for the demo. Dates, lenses, exposure values and client marks are samples. Clickstop is an independent app, not affiliated with
Canon, Adobe or Apple. © 2026 Charles Bingaman. All rights reserved.
