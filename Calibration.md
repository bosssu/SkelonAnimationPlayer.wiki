# Calibration

Calibration tells the tools "this source bone corresponds to that VaM bone". It is the most important step — skip it and poses will not line up.

## ModelViewerTool side

1. Park the model in a **T-pose or A-pose** (never calibrate mid-animation).
2. Click **CalibratePanel**. Left = your model bones, right = the matching VaM bones, one row per bone.
3. Click a row to focus it: other bone lines dim and a dashed line links the pair. Click again / press **Esc** / close the panel to restore.
4. Fill the right side by any of:
   - **Click a joint in the 3D view** (with a row selected, one plain click assigns it);
   - pick from the dropdown;
   - type in the **search box** to narrow the list, **Enter** fills the best match.
5. Click **Save Mapping**. Unsaved edits are lost on close. Switching the **File** dropdown takes effect immediately for the live sync; **Import** merges an external mapping file.

## VaM side

1. Put the Person in the **same T-pose / A-pose**. The closer the two sides, the better.
2. Click **Calibrate** and wait until the status shows `calibrated=yes`.
3. Click **Save Calibration** — next time just click **Load Calibration** instead of re-calibrating.
4. Any change to bindings, scale or pose invalidates the calibration: re-calibrate afterwards.

## Reminders

- Change models → re-calibrate both sides. Never reuse an old calibration with a new model.
- Keep **Mirror L/R** off during calibration.
