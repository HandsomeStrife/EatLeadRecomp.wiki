# Keys and tools

These are extra keys for testing. You don't need any of them to play. We may ask you to use one when you report a
problem.

They are keyboard keys. They do nothing on a controller.

## Keys that work straight away

| Key | What it opens or closes |
|-|-|
| **F3** | **Debug overlay.** Shows the frame rate (FPS) and frame time, plus numbers about what the engine is doing. Useful when you tell us how well the game runs. |
| **F4** | **Settings overlay.** The engine's full list of settings, with a search box. It is meant for testing. Use the game's **PC Settings** menu instead unless we ask. |
| **F7** | **Achievements.** The game's achievements, and how many you have unlocked. |
| **`` ` ``** (the key under **Esc**, left of **1**) | **Console.** Shows the game's log as it happens. You can also type commands (see below). |

Press the same key again to close it.

To close the console, press **Esc**. (While you are typing in it, the key under Esc types a character instead.)

On some keyboards, such as French or German ones, the key under **Esc** has a different symbol on it. It is still the
key that opens the console.

<!-- SCREENSHOT: images/f3-debug-overlay.png | In game with the F3 debug overlay open (FPS / frame time window) -->
*The F3 debug overlay, showing the frame rate.*

### Using the console

Type a line and press **Enter**:
- `help` lists every setting and its current value.
- A setting's name on its own shows its value, for example `eatlead.fps`.
- A setting's name, a space and a value changes it, for example `eatlead.fps 30`.
- `clear` empties the console.

Only change settings in the console if we ask you to. Everything a player needs is in [PC Settings](PC-Settings).

### Settings overlay: a known limit

In the **F4** settings overlay, **Reset** puts a setting back to the engine's own default. For a few graphics settings
that is not the port's default (for example, resolution scale 1x instead of 2x). The port's defaults come back the next
time you start the game. To reset properly, use **Reset this page** in **PC Settings** instead.

## Keys that only work when a setting is on

These are for tracking down specific problems. They are **off** to start with. Only switch them on if we ask.

| Key | What it does | Setting that switches it on |
|-|-|-|
| **F10** | Writes a marker into the game's log, with the last few moments of mouse-aim data. Press it right after something goes wrong with aiming. | `eatlead_kbm.debug_log` |
| **F8** | Turns the camera sideways by 5 degrees, once. | `eatlead_kbm.debug_keys` |
| **F9** | Turns the camera up or down by 5 degrees, once. | `eatlead_kbm.debug_keys` |

**To switch one on:**
1. Press the key under **Esc** to open the console.
2. Type the setting name, a space and `true`, for example `eatlead_kbm.debug_log true`, and press **Enter**.
3. Press **Esc** to close the console.

To switch it off again, type the same with `false`.

`eatlead_kbm.debug_log` also writes mouse and camera details into the log about once a second while it is on. Turn it
off when you're done.

Another setting we may ask for: `eatlead.log_frame_stats true` writes the frame rate into the log about once a second.

## Other useful keys and buttons

| Key or button | What it does |
|-|-|
| **Shift** or **BACK**, held while the game starts | Goes to the menus instead of carrying on, when **Resume on launch** is on. |
| **START**, then **Y** (keyboard: **Esc**, then **Q**) | Skips a cutscene, and the ones that follow it. Where START opens no pause menu, press **START** (or **Esc**) again. |
| **Enter**, **Esc** or **A** on the **Optimising shaders** screen | Skips the wait. Some objects may then appear late. |

## Choose a save

The **Choose a save** screen (see [Saves](Saves#save-slots)) has its own keys: **Enter** to play, **F2** to rename,
**Delete** to delete and **Esc** to quit. On a controller: **A**, **Y**, **X** and **BACK**.

## Starting the game with a setting (advanced)

Any setting can also be given when the game starts, as `--name=value`. For example, a shortcut whose target ends in
`--eatlead.fps=30` starts the game at 30 frames per second. A setting given this way shows as **Locked** in PC Settings.
You won't normally need this.
