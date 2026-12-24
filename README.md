<p align="center">
  <img src="assets/banner.svg" alt="AppSwap: any window of your PC, full screen on your CORSAIR XENEON EDGE, and back" width="100%">
</p>

# AppSwap

**AppSwap** puts any window of your PC full screen on your **CORSAIR XENEON EDGE**, and back exactly where it was. Tap it
in the list, or drag it there with the mouse; a swipe from the dock's edge brings Raidtech Edge back.

It is an **Edge** for [Raidtech Edge](https://github.com/raidoudou/raidtech-edge), the free touch hub for the Xeneon
Edge, installed in one tap from its **Store**.

<p align="center">
  <img src="assets/appswap-demo.gif" alt="AppSwap on the Xeneon Edge: a tap on Atlas in the list of open windows shows its map full screen, a swipe from the left edge brings Raidtech Edge back, Put it back returns the window to the PC; then the Wave Radio window is dragged with the mouse onto Drop here to fill the Xeneon, and fills it" width="100%">
</p>

<p align="center"><sub>Demo with made-up apps. <a href="assets/appswap-demo.mp4">Full-size video (2560 × 720)</a></sub></p>

## What it does

- **A list to tap**: the windows open on your PC, with their icons. One tap and the window fills the Xeneon, without its
  title bar or borders. A minimized window works too.
- **Drag and drop**: drag a window toward the Xeneon with the mouse and it says **Drop here to fill the Xeneon**. A switch
  turns this off.
- **The way back**: a small grip stays on the dock's side of the Xeneon (left, or at the bottom when the Xeneon stands
  upright). Swipe from that edge toward the middle and Raidtech Edge is back, with the window waiting under it: **Show
  it** or **Put it back**.
- **Exactly where it was**: place, size, borders, maximized or minimized. The window also goes back by itself when the hub
  stops, even if it crashes, and when the Xeneon is unplugged.

## Good to know

- **Apps that run as administrator** cannot be moved: Windows does not allow it. They are in the list, marked. Dragging
  one shows nothing, because Windows hides it from the hub.
- **Browsers keep their tab bar**: press F11 in the browser for the page alone.
- **An app that limits its own size** stays smaller than the screen, and AppSwap says so.
- **One window at a time**: sending another one puts the first one back.
- An app that locks the mouse to another screen also stops the drag; the list still works.

## Screens

| The open windows | One on the Xeneon |
|---|---|
| <img src="assets/list.png" alt="AppSwap's list: Atlas, Paper Notes, Wave Radio, Sprint Board, Terminal marked Minimized, and Fan Control, which runs as administrator and cannot be moved"> | <img src="assets/placed.png" alt="AppSwap with Atlas on the Xeneon under this screen, and the buttons Show it and Put it back"> |
| **Full screen** | **Drag and drop** |
| <img src="assets/full.png" alt="A made-up map app filling the Xeneon, with only the small grip on the left edge"> | <img src="assets/drop.png" alt="The Wave Radio window dragged over the Xeneon, which says Drop here to fill the Xeneon"> |

## Install

1. Install [Raidtech Edge](https://github.com/raidoudou/raidtech-edge) (Raidtech Edge Hub **0.16.34 or newer**), with the
   hub's own window on the Xeneon (the tray menu's **Show on the XENEON EDGE**, the default without iCUE). Inside iCUE,
   AppSwap cannot make room for another app.
2. On the Xeneon, open the **Store**, find **AppSwap**, tap **Install**, then open it from the Edges app or the dock.

## Logo

<p>
  <img src="assets/logo.svg" width="96" alt="AppSwap logo">
</p>

A window over the Xeneon's long screen, with two arrows: down to the Xeneon, and back. In color in the Edges app and the
Store; in one color (`logo-mono.svg`, `currentColor`) in the dock and on the home screen.

## Privacy

AppSwap runs on your PC only. It reads the titles, app names and icons of the open windows to list them, and keeps only
your drag and drop choice. While a window is on the Xeneon, the hub notes its place in a small file, to put it back even
after a crash. It sends nothing anywhere.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

[MIT](LICENSE). CORSAIR, XENEON EDGE and iCUE belong to their owners.
