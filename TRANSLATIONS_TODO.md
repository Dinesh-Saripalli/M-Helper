# Translations to do

New UI strings added in English that are not yet in `lang/*.json`. Until a key is added, that string shows in
English in every language (missing keys fall back to English). The key is the English text, exactly as written.

To finish one: add `"<English>": "<translation>"` to each of the 13 files in `lang/`, then run
`tools/validate.py` (in `D:\AI Cloud Drive\Claude\Random\m-helper-i18n\tools`) and delete the row here.

## Open (not released yet: undervolt message detail)

| Key (English) | Where | Context |
|---|---|---|
| `Undervolt not applied: {0} is running and uses the same CPU setting. Exit it completely (in ThrottleStop also choose "Do not save voltages"), restart Windows, then try again.` | `IntelMsr.cs`, `UvOtherToolHint` | Fans + Power status line after Apply. {0} = "ThrottleStop" or "Intel XTU" (names, not translated). Keep "Do not save voltages" in English: it is ThrottleStop's own option text. |
| `the core offset did not stick` | `IntelMsr.cs` | In brackets after the "Undervolting is blocked..." sentence. Lower case, no full stop. |
| `the core offset stuck, the cache offset did not (core put back)` | `IntelMsr.cs` | Same place. |
| `the CPU did not answer the voltage query` | `IntelMsr.cs` | Same place. |

## Open (added in v1.0.25, Alpha 15 support)

| Key (English) | Where | Context |
|---|---|---|
| `EC sanity check failed (mode 0x{0:X2}, fan mode 0x{1:X2}); writes locked to protect hardware.` | `MsiAcpi.cs`, `WriteDisabledReason` | Status line on older MSI laptops (WMI data blocks) when the performance mode or fan mode byte reads an unexpected value. `{0}` / `{1}` are hex bytes, keep `0x{0:X2}` as is. |

## Open (added in v1.0.24, OLED care)

| Key (English) | Where | Context |
|---|---|---|
| `OLED CARE` | `ExtraForm.cs`, card title | Extra Settings card title, capitals like the other card titles. "OLED" stays as is. |
| `Pixel shift after` | `ExtraForm.cs`, OLED card | Checkbox text, followed by a minutes drop-down and "minutes idle": the three read as one sentence ("Pixel shift after [3] minutes idle"). |
| `minutes idle` | `ExtraForm.cs`, OLED card | Label after the minutes drop-down (see "Pixel shift after"). |
| `While you are away, every window moves by 1 pixel every few seconds and goes back when you return.` | `ExtraForm.cs`, OLED card | Small grey note under the checkbox. Two lines at most. |
| `Move the whole screen, taskbar too (experimental)` | `ExtraForm.cs`, OLED card | Checkbox. One line. |
| `Uses the Windows magnifier at about 0.2 % zoom, so the picture can look slightly softer while it is shifted.` | `ExtraForm.cs`, OLED card | Small grey note under the whole-screen checkbox. Two lines at most. |
| `Test now (20 seconds)` | `ExtraForm.cs`, OLED card | Button. |
| `Pixel shift ON.` | `ExtraForm.cs` | Status line after the checkbox is ticked. |
| `Pixel shift OFF.` | `ExtraForm.cs` | Status line after the checkbox is cleared. |
| `Pixel shift starts after {0} minutes idle.` | `ExtraForm.cs` | Status line after the minutes change. {0} = number. |
| `Pixel shift moves the whole screen.` | `ExtraForm.cs` | Status line after the whole-screen checkbox is ticked. |
| `Pixel shift moves the windows.` | `ExtraForm.cs` | Status line after the whole-screen checkbox is cleared. |
| `Could not save the setting.` | `ExtraForm.cs` | Status line when the settings file could not be written. |
| `Testing: watch the windows move for 20 seconds...` | `ExtraForm.cs` | Status line while the test runs. |
| `Testing: watch the whole screen move for 20 seconds...` | `ExtraForm.cs` | Status line while the test runs (whole-screen mode). |
| `Test done: {0} windows moved and all are back in place.` | `OledCare.cs` | Status line after the test. {0} = number. |
| `Test done: {0} windows moved, {1} did not go back.` | `OledCare.cs` | Status line after the test. {0}, {1} = numbers. |
| `Test done. Did the whole screen move, taskbar too?` | `OledCare.cs` | Status line after the whole-screen test: a question to the user. |
| `Test done: Windows refused to move the screen.` | `OledCare.cs` | Status line when Windows did not accept the whole-screen shift. |

## Open (added in v1.0.23)

| Key (English) | Where | Context |
|---|---|---|
| `Your saved curve, not in use now. Click Apply Custom Curves to use it.` | `FansPowerForm.cs`, `SetFanTab` | Hint under the fan curve editor (Fans + Power, curve tab) when a curve is saved but fans are on Auto / Silent. "Apply Custom Curves" is the button's text: use the same translation as that button. Keep it about this length (one line). |

## Open (added 2026-12-12, msi-ec layouts, v1.0.22 update)

| Key (English) | Where | Context |
|---|---|---|
| `This EC keeps its settings at other addresses (msi-ec layout {0}); writes locked until M-Helper supports it.` | `MsiAcpi.cs`, `WriteDisabledReason` | Why EC writes are locked, shown where the other lock reasons show. {0} = a layout name such as `G1_2`: keep as is. "msi-ec" is a Linux driver's name: do not translate. |

## Open (added in v1.0.12)

| Key (English) | Where | Context |
|---|---|---|
| `The download link is not secure (not HTTPS).` | `Updater.cs`, `DownloadAndInstall` | Reason shown inside "Download failed ({0})" in the main window's status line, when the GitHub download redirects to a non-HTTPS address. Very rare. One sentence, ends with a full stop. Keep "HTTPS" as is. |

## Open (added in v1.0.14)

| Key (English) | Where | Context |
|---|---|---|
| `Add Ctrl or Alt (only F-keys work alone or with Shift).` | `OverlayForm.cs`, hotkey recorder | Status line in the Overlay window when the recorded hotkey has no Ctrl/Alt and is not an F-key. Replaces `Add Ctrl, Alt or Shift (only F-keys work alone).`, which is no longer used (its rows can be removed from `lang/*.json`). |

## Open (added 2026-12-10, GPU Curve Lab check, not released)

| Key (English) | Where | Context |
|---|---|---|
| `GPU Curve Lab is running a scan.` | `GpuTuning.cs`, `CurveLabInUse` | Second sentence of the notice in the GPU tuning window. "GPU Curve Lab" is a separate app's name: do not translate it. |
| `GPU Curve Lab has a curve applied ({0} MHz at {1} mV). Press "Reset to stock" there to use M-Helper's GPU tuning again.` | `GpuTuning.cs`, `CurveLabInUse` | Same place. {0} = clock, {1} = voltage. "Reset to stock" is a button in GPU Curve Lab (English-only app): keep it in English, in quotes. |
| `M-Helper's GPU tuning is off while GPU Curve Lab controls the GPU.` | `GpuTuning.cs`, `CurveLabNotice` | First sentence of that notice; also the error returned by Apply / clock limit. |
| `GPU Curve Lab is controlling this GPU` | `GpuTuningForm.cs`, `LabBanner` | Amber title of the box at the top of the GPU tuning window. Short. |
| `M-Helper's GPU offsets, clock limit and "Apply on startup" are paused here, so they can't wipe the lab's undervolt curve. Your saved values are kept.` | `GpuTuningForm.cs`, `LabBanner` | Body of that box. "Apply on startup" = the checkbox below it: use the same words as that checkbox's translation. |
| `Locked while GPU Curve Lab controls the GPU (see above).` | `GpuTuningForm.cs` | Status line under the buttons while the box is shown. |

## Open (added 2026-12-10, fan reset fix, v1.0.16)

| Key (English) | Where | Context |
|---|---|---|
| `Fans are on automatic. Restart the laptop to get its own fan curve back.` | `FansPowerForm.cs` (Switch Back to Auto), `MainForm.cs` (`ApplyFanMode`) | Amber status line after switching the fans back to automatic, only when M-Helper does not know the laptop's original fan curve. |

## Open (added 2026-12-12, MUX mode from the EC)

| Key (English) | Where | Context |
|---|---|---|
| `Active: {0} (switch it in MSI Center)` | `MainForm.cs`, GPU card status line | Older MSI laptops (Alpha 17) where M-Helper can read the GPU mode but not switch it. `{0}` = "MSHybrid" or "Discrete" (already translated). Keep "MSI Center" as is. |
