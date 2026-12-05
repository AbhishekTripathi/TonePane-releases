# TonePane releases

Downloads and the automatic-update feed for **TonePane**, the Now Playing widget for your Mac
desktop. This repository only publishes releases; it contains no source code.

**[Download TonePane for Mac](https://github.com/AbhishekTripathi/TonePane-releases/releases/latest/download/TonePane.dmg)**
· requires macOS 26 or later · [all releases](https://github.com/AbhishekTripathi/TonePane-releases/releases)

## Installing

1. Open `TonePane.dmg` and drag TonePane onto **Applications**.
2. TonePane is not notarized by Apple, so macOS blocks the first launch. Open TonePane once,
   then choose **System Settings → Privacy & Security → Open Anyway**.

You only need to do this once. TonePane updates itself (**TonePane → Check for Updates…**),
and macOS doesn't block the updated app.

## How updates are verified

Installed copies read
`https://github.com/AbhishekTripathi/TonePane-releases/releases/latest/download/appcast.xml`.
The feed and every update archive are signed with TonePane's EdDSA key, and the app refuses
anything that doesn't carry a valid signature, wherever it was downloaded from.
