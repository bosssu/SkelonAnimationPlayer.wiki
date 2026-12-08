# ModelViewerTool

Run `ModelViewerTool.exe`. No install needed. Keep the bundled `RigMaps` folder and FBX helper files (`Drag fbx to me.bat`, `FBX2glTF-windows-x64.exe`) next to the exe.

## Opening models

| Method | Notes |
|---|---|
| Click **Browse** | Opens a file picker |
| Drag a file into the window | Loads automatically |
| Supported formats | `.gltf`, `.glb`, `.obj`, `.fbx` (FBX is converted before loading) |

- An **animation-only** file is applied to the model already on screen when the bone names match; otherwise it replaces the scene as a skeleton.
- A file with **no mesh and no animation** is rejected; the status line explains why.
- **Unload** removes the current model.
- Batch conversion: drag FBX files onto `Drag fbx to me.bat` to produce same-name `.glb` files next to the originals.

## Camera

| Action | Effect |
|---|---|
| **Alt + left-drag**, or **right-drag** | Orbit |
| **Middle-drag** | Pan |
| **Scroll wheel** | Zoom (scrolling over a panel does not zoom the model) |
| **W A S D** | Move the view |
| **Q / E** | Down / up |
| **F** or **Focus** | Frame the model (angle unchanged) |

The bottom status line shows file name, triangle count, display mode, and animation name/time.

## Display (top toolbar)

| Button | Effect |
|---|---|
| **PBR / Unlit / Wire** | Lit / unlit / wireframe |
| **Flip Faces** | Fix inside-out meshes |
| **Mirror L/R** | Mirror (static inspection only — turn it off for playback and calibration) |
| **Ground / Grid Fill** | Show/hide floor grid; filled floor vs lines only |
| **Skeleton** | Show/hide joints, bone links, local axes |
| **Settings** | Side panel: light, ground, material, line widths |
| **CalibratePanel** | Open bone calibration (see [Calibration](Calibration)) |
| **Pick Submesh** | Click the model to select a part and frame it; hover highlights |
| **Measure** | Toggle measurements (off by default) |
| **Help** | Built-in help panel |

Hovering any button shows a short tooltip. Skeleton list, calibration panel and log panel can be dragged by their title bars.

## Animation playback

When the model has clips, a bar appears under the toolbar:

- **< / >** switch clips; **Play / Pause** toggles playback; **Stop** returns to the start.
- **Time slider** scrubs (dragging pauses playback); **speed slider** sets the rate.

## Skeleton & measuring

- With **Skeleton** on, a bone list appears on the left. Click a row to highlight that joint in orange on the model. Hovering a joint shows its full name.
- **Measure** shows sizes in centimeters: for humanoid skeletons — height (lowest foot/toe to head), shoulder width, hip width, torso length, average arm/leg length; for other models — one bounding box W/H/D. Values follow the pose during playback.

Settings (light, ground, material, line widths) are saved automatically and restored next time.
