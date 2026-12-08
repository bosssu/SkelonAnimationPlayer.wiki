# SkelonAnimationPlayer Wiki

Sync animations from **ModelViewerTool** (on your PC) to a **VaM Person**, then record them as Timeline animations inside VaM.

> This wiki is an English user guide. The Chinese version is `用户使用说明.md` in the repository. The built-in **Help** panel (top-right of ModelViewerTool) is the same content in English.

## What you need

- **ModelViewerTool** — run `ModelViewerTool.exe` (no install). Keep the bundled `RigMaps` folder and FBX helper files next to it.
- **VaM + SkelonAnimationPlayerDirect plugin** attached to a **Person** atom.

## Prerequisites (first time only)

1. In VaM: **User Preferences → Security → Allow Plugins Network Access** (otherwise the two sides cannot connect).
2. In the plugin panel: turn on **Live Link** (UDP real-time sync) and confirm the status line shows it is listening.

## Pages

- [Quick Start](Quick-Start) — get a running sync in 5 steps.
- [ModelViewerTool](ModelViewerTool) — open models, camera, playback, skeleton, measuring, settings.
- [Calibration](Calibration) — align the two sides so poses match (the most important step).
- [VaM Link & Tweaks](VaM-Link) — sync switches, manual bone binding, fingers and high heels.
- [Recording](Recording) — turn an animation into a reusable Timeline clip.
- [FAQ](FAQ) — common problems and what to check first.

## Tips

- Always re-calibrate when you switch models. Do not reuse an old calibration.
- Stop the animation and settle into a T-pose / A-pose before calibrating or calibrating in VaM.
