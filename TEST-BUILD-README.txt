M-Helper 1.0.25.1 - test build for MSI Alpha 15 B5EE / B5EEK
=============================================================

What is new since 1.0.25: the battery charge limit, Cooler Boost, Fn/Win key
swap, webcam switch and mic-key light.

- Webcam and mic light go through the same MSI firmware interface as the
  modes and fans in 1.0.25.
- Charge limit, Cooler Boost and Fn/Win aren't reachable through that
  interface on this laptop, so M-Helper writes them straight to the laptop's
  controller through PawnIO (the driver the EC dump tool used). Every write is
  read back; if it doesn't stick, M-Helper says it failed.
- Without PawnIO those three stay hidden and the rest works as in 1.0.25.
- These have never been tried on an Alpha 15. Please don't let M-Helper update
  itself until you've told us how it went.

Before you start
----------------
1. Exit any M-Helper that is running (tray icon -> Exit) and close MSI Center.
2. Unzip this folder anywhere and run the M-Helper.exe inside it.

What to check (about 20 minutes)
--------------------------------
A. Tray icon -> "Save Hardware Report...". Paste it on https://pastebin.com.
   The "EC Channel" line should end with "direct EC (...): PawnIO OK".
B. Modes (Eco / Balanced / Extreme), fans Auto / Silent, one custom fan
   curve, then "Switch Back to Auto". (These came in 1.0.25.)
C. Cooler Boost: turn it on. Fans should go to full within a few seconds.
   Turn it off: they should come back down. Then try your laptop's own
   Cooler Boost key: does M-Helper's button follow within a few seconds?
D. Charge limit: set 60 %, plug in the charger. Does it stop charging at
   60 % (or hold if you are already above)? Then set it back to 100 %.
E. Tray icon -> "Extra Settings...". Before touching anything, write down:
   - is "Swap Fn <-> Windows Key" ticked, and which key opens the Start menu?
   - is "Webcam Hardware Power" ticked, and does the Camera app see the camera?
   Then click each box once, check again (Start key, Camera app), and click
   it once more to put it back. We are not sure which way round these two
   are on your laptop, so what you see before and after is what we need.
F. Mic light: press the mic key. Does the light follow?
G. One more report after all this (step A again).

Tell us what worked and what didn't, and send both report links.

Going back
----------
Turn Cooler Boost off, set the charge limit to 100 %, set Fn/Win back the
way you like it. Then delete this folder, or let M-Helper update to the
normal version.
