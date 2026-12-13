# Translations to do

New UI strings added in English that are not yet in `lang/*.json`. Until a key is added, that string shows in
English in every language (missing keys fall back to English). The key is the English text, exactly as written.

To finish one: add `"<English>": "<translation>"` to each of the 13 files in `lang/`, then run
`tools/validate.py` (in `D:\AI Cloud Drive\Claude\Random\m-helper-i18n\tools`) and delete the row here.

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

## Open (added 2026-12-10, fan reset fix, v1.0.16)

| Key (English) | Where | Context |
|---|---|---|
| `Fans are on automatic. Restart the laptop to get its own fan curve back.` | `FansPowerForm.cs` (Switch Back to Auto), `MainForm.cs` (`ApplyFanMode`) | Amber status line after switching the fans back to automatic, only when M-Helper does not know the laptop's original fan curve. |

## Open (added 2026-12-12, MUX mode from the EC)

| Key (English) | Where | Context |
|---|---|---|
| `Active: {0} (switch it in MSI Center)` | `MainForm.cs`, GPU card status line | Older MSI laptops (Alpha 17) where M-Helper can read the GPU mode but not switch it. `{0}` = "MSHybrid" or "Discrete" (already translated). Keep "MSI Center" as is. |
