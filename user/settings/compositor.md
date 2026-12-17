---
title: Compositor
description: Turn compositing on or off, choose when window thumbnails are kept, and let monitors run at their own refresh rates.
source_authors: [SonicDE contributors]
license: CC BY-SA 4.0
license_url: https://creativecommons.org/licenses/by-sa/4.0/
checked_against: "sonic-win 678164253e (src/kcms/compositing/compositing.ui, main.cpp, kwincompositing_setting.kcfg, src/compositor_x11.cpp, src/backends/x11/standalone/x11_standalone_backend.cpp); written from the code, not clicked through"
---

# Compositor

Compositing lets [SonicWin](../applications/sonicwin.md), the window manager, use your graphics hardware to draw windows. [Desktop effects](desktop-effects.md), translucent windows and blur all depend on it. This module sets whether compositing runs and how it behaves.

- **Compositing: Enable on startup:** Starts compositing when your session starts. This is on by default.
- **Allow applications to block compositing:** Lets an application ask for compositing to be turned off while its window is open, which improves performance in games, for example. This is on by default. A [window rule](window-rules.md) can overrule it for particular windows.
- **Keep window thumbnails:** When to keep live thumbnails of windows, which window switchers and window previews can show:
  - **Never**
  - **Only for Shown Windows**, the default
  - **Always**. This interferes with the minimized state of windows, so they may not suspend their work when minimized. The module warns you about this when you choose it.
- **Refresh rates: Let each monitor use its own refresh rate:** For monitors with different refresh rates, such as a 60 Hz laptop screen and a 144 Hz external monitor. Normally SonicWin draws at the rate of the slowest monitor, so the faster one shows fewer frames than it could. With this on, SonicWin draws at the rate of the fastest monitor and leaves it to the display server to keep each monitor in step with its own rate. The display server needs TearFree for that, which XLibre turns on by default; without it, the picture can tear. This is off by default.

The speed of animations is set in the [Animations](animations.md) module, as **Global animation speed:**. When System Settings runs outside a SonicDE or KDE session, this module shows its own **Animation speed:** slider instead, from **Very slow** to **Instant**.

To turn compositing off or back on for the current session, press Shift+Alt+F12, the **Suspend Compositing** shortcut. This doesn't change **Enable on startup**.

## If OpenGL compositing crashed

If OpenGL compositing has crashed SonicWin in the past, most likely because of a driver bug, the module shows a warning. If you've since moved to a stable driver, you can reset this protection with **Re-enable OpenGL detection**. This may cause an immediate crash if the driver still has the problem.
