M-Helper 1.0.25.2 - test build for MSI Alpha 15 B5EE / B5EEK
=============================================================

What is new since 1.0.25.1: keyboard lighting for your keyboard (MS-1562).

- Your keyboard understands a different, simpler command format than the MSI
  keyboards M-Helper was written for. The old commands turned it off. This
  build sends it its own format: one command per change, nothing else.
- Your keyboard has Off, Static, Breathing and Cycle, brightness and 3 speeds.
  It has no Wave, so the Wave button is greyed out.
- The format comes from people who recorded MSI's own software on a Delta 15.
  It has never been tried on an Alpha 15. If the light goes dark again, a
  restart brings it back, the same as before.
- Everything from 1.0.25.1 (charge limit, Cooler Boost, Fn/Win, webcam, mic
  light) is unchanged. Please don't let M-Helper update itself until you've
  told us how it went.

Before you start
----------------
1. Exit any M-Helper that is running (tray icon -> Exit) and close MSI Center.
2. Unzip this folder anywhere and run the M-Helper.exe inside it.

What to check (about 10 minutes)
--------------------------------
Open the lighting page: tray icon -> "Keyboard RGB...".

A. Pick red, then click Static. Does the keyboard turn red?
   If it goes dark instead, stop here, restart the laptop, and do step F.
B. Move the brightness slider down and up. Does the keyboard follow?
C. Click Off, then Static again. Does it go off and come back?
D. Breathing, then Cycle. For each, try Slow and Fast: which one is actually
   faster on the keyboard? (We don't know which way round the speeds are.)
E. In Cycle, pick 2 or 3 effect colours. Does it cycle through only those?
F. Tray icon -> "Save Hardware Report..." while M-Helper is still running,
   and paste it on https://pastebin.com. The "[Keyboard RGB device]" part
   shows the last command sent to the keyboard.

Tell us what worked and what didn't, and send the report link.

Going back
----------
Set the colour you like (or restart the laptop for MSI's default green),
then delete this folder, or let M-Helper update to the normal version.
