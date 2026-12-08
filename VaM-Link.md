# VaM Link & Tweaks

## Standard flow

1. Plugin attached to the **Person**, **Live Link** on, status shows it is listening.
2. ModelViewerTool: open the model, calibrate and save (see [Calibration](Calibration)).
3. VaM: click **Activate Required Controls**.
4. VaM: click **Calibrate**, then turn on **Sync**.
5. Play in ModelViewerTool — the Person follows.

## Main switches

| Switch / button | Meaning |
|---|---|
| **Show Skeleton** | Show/hide the virtual skeleton preview |
| **Follow Root** | Virtual skeleton follows `mainController` or `hipControl` (default is usually fine) |
| **Sync** | Start writing poses to the Person; **do not turn this on before calibrating** |
| **Include Root Motion** | On = the Person travels with the animation; off = performs in place |
| **Bone Scale** | Overall size ratio (re-calibrate after changing) |
| **Unmatched Source Bone / Free Control / Mapped** | Three dropdowns: unbound source bones, free Person controls, and existing pairs |
| **Bind Selected / Unbind Selected** | Manually bind / unbind one pair |
| **Re-match Current Type** | Re-run automatic matching by name |
| **Save / Load / Reset Calibration** | Persist or clear calibration |

Unbound bones are marked in the view: orange spheres = unbound source bones, cyan boxes = free Person controls. Bind the leftovers via the three dropdowns.

## Fingers

If fingers open/bend wrongly, tune: thumb base bend + sensitivity, four-finger base bend + sensitivity, and spread base angle + offset + sensitivity. Re-tune (then re-calibrate) whenever the model or skeleton changes.

## High heels

Turn on **High Heel**, then tune heel offset distance, heel rotation and toe rotation offset.

## Notes

- The live link and playback controls are linked: **Play** in VaM asks ModelViewerTool to loop the current clip.
- Connection settings (ports) must agree on both sides if you ever change them; defaults are 29100 (VaM listens) and 29101 (ModelViewerTool listens).
- The legacy plugins (`SkelonAnimationPlayer` / `SkelonAnimationPlayerG2F`) share most of this page, except: enabling Live Link auto-enables Sync and required controls; they also have **Choose Bundle / Animations / Record All / Reset to Origin / Update Begin Point** for batch recording and origin management; and they need `resources\pk2.assetbundle` next to the plugin.
