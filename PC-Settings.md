# PC Settings

**PC Settings** is a menu the port adds to the game. It holds every PC option, so you never need to edit a file.

The game's own options (volumes, brightness, aim speed, invert) are here too, the same in every save slot. The first
time you play this version, your old values are copied over from your save, so nothing changes.

## Opening it

From the main menu or the pause menu, choose **Options**. PC Settings opens.

<!-- SCREENSHOT: images/pc-settings-from-main-menu.png | PC Settings opened from the main menu with Options -->
*PC Settings, opened with Options.*

If you would rather have the game's original Options screen, turn on **Use the game's own Options screen** on the
**Game** page. **Options** then opens the game's screen, with **PC Settings** at its bottom.

## Moving around

The bottom of the menu always shows which buttons or keys to press.

| | Controller | Keyboard (to start with) | Mouse |
|-|-|-|-|
| Move up and down | D-pad or left stick | Arrow keys | Click a row |
| Change a value | Left and right | Left and right arrows | Click the row again, on its left or right half |
| Select | **A** | **Enter** or **Space** | Click the row again |
| Back | **B** | **Esc** | |
| Put this row back to its default | **Y** | **Q** | Click the row, then right-click it |
| Previous / next page | **LB** / **RB** | **Shift** / **R** | |

The keyboard keys above work while **Keyboard and mouse** (on the **Controls** page) is **Auto** or **Always**. With it
set to **Off**, use the arrow keys, **Enter** or **Space**, **Esc**, **Delete** for the default, and **Page Up** /
**Page Down** for pages.

The highlighted row's explanation shows at the bottom of the menu.

<!-- SCREENSHOT: images/pc-settings-display.png | PC Settings open on the Display page, footer prompts visible -->
*The PC Settings menu, Display page.*

### When changes happen

Most changes happen straight away. Some rows have a tag:
- **Restart**: the change needs the game to restart. A line at the bottom counts these changes. Press **X** on a
  controller, **F** on a keyboard, or click **Restart now** to restart. (On the **Key bindings** page, click
  **Restart now** instead. With **Keyboard and mouse** set to **Off**, F does nothing: use a controller or the mouse.) In a level, the game asks first, because progress since the last checkpoint is lost.
- **Next start**: the change is used the next time you start the game.
- **Locked**: this was set when the game was started (for example by a shortcut), so it can't be changed here.

## Display

| Setting | What it does | Starts as |
|-|-|-|
| **Frame rate** | 60 uses the engine's own 60 Hz mode. 30 is the original console speed. Needs a restart. | 60 |
| **Window mode** | **Windowed**, **Borderless fullscreen** or **Exclusive fullscreen**. Borderless switches instantly. Exclusive changes the display mode. | Borderless fullscreen |
| **Display** | Which screen the game opens on, counted from 1. | 1 |
| **Frame limit** | Caps how often the window is redrawn: Off, 30 or 60. The game's own speed doesn't change. | Off |
| **Allow tearing (VRR)** | For screens with variable refresh rate (VRR), such as G-Sync and FreeSync screens, which change their refresh speed to match the game. Lets them show frames as soon as they are ready. Needs a restart. | On |
| **Keep aspect ratio** | On: black bars instead of stretching the picture to fit the window. | On |
| **Brightness** | The game's gamma: higher is brighter. Changes straight away. | 40% |
| **Display type** | **TV (like the console)** or **PC monitor**. If dark areas look too dark on your monitor, try **PC monitor**, or raise **Brightness**. Changes straight away. | TV (like the console) |
| **Hide the mouse cursor** | Hides the cursor over the window after it has been still for 3 or 10 seconds. | Off |
| **Game icon from your disc** | Your shortcuts and the game window use the icon on your Eat Lead disc. The taskbar button changes at the next start. Off: the port's own icon. | On |

The mouse cursor also hides by itself when you use the controller or the keyboard, and comes back when you move the
mouse, click or turn the wheel. **Hide the mouse cursor** is separate: it hides the cursor when the mouse has been left
still, even if you haven't touched anything else.

## Graphics

| Setting | What it does | Starts as |
|-|-|-|
| **Resolution scale** | Draws the game at 1x (720p), 2x (1440p) or 3x (2160p), then scales it to your window. Higher is sharper and slower. Needs a restart. | 2x |
| **Texture filtering** | Keeps floors and walls sharp at an angle. Game's choice, Off, 2x, 4x, 8x or 16x. | 16x |
| **Upscaling** | How the picture is scaled to the window: **Bilinear** (plain), **FSR** or **CAS**. FSR and CAS are ways to sharpen the picture. | Bilinear |
| **Sharpness** | How strongly FSR or CAS sharpens. Only shown when one of them is chosen. | |
| **Anti-aliasing (FXAA)** | FXAA smooths jagged edges: Off, FXAA or FXAA Extreme. Not needed at 2x and above. Needs a restart. | Off |
| **Field of view** | How wide the gameplay camera sees, from 50 to 110 degrees. 60 is the original. Zoom, cutscenes and menus keep their own. | 60 |

**Advanced** shows a few more rows for testing and troubleshooting. Leave them alone unless we ask:
- **FSR passes** (only with FSR): fewer passes are faster.
- **Dithering**: hides colour banding on 8-bit displays. Starts Off.
- **Render path**: RTV (the default), Auto or ROV. RTV is fast and correct. ROV is slower and only for testing. Needs a restart.
- **Decal flicker fix**: stops labels and decals flickering. Leave it on. Needs a restart.

## Audio

| Setting | What it does | Starts as |
|-|-|-|
| **Effects volume** | Gunfire, explosions and the world's sounds. | 75% |
| **Music volume** | The soundtrack. | 75% |
| **Voice volume** | Dialogue and Matt's lines. | 75% |
| **Interface volume** | Menu sounds. | 75% |
| **Mute in the background** | No sound while another window is in front. | On |

A volume change applies at once. From the pause menu, it applies when you go back to the game.

## Controls

| Setting | What it does | Starts as |
|-|-|-|
| **Keyboard and mouse** | **Auto** follows the device you used last. **Always** keeps keyboard and mouse on. **Off** leaves them unused in game. | Auto |
| **Mouse aim** | **Direct** turns the camera like a PC shooter. **Through the stick** uses the game's own stick feel. | Direct |
| **Mouse sensitivity** | How far the view turns when you move the mouse. | |
| **Zoom sensitivity** | Sensitivity while zoomed (Direct aim only). | 0.5x |
| **Stick turn speed** | The mouse speed that equals a fully pushed stick (Through the stick only). | 55 |
| **Invert vertical aim** | Up looks down, with the controller and the mouse alike. | Off |
| **Aim assist with mouse** | Keeps the game's aim assist while aiming with the mouse. | Off |
| **Walk speed** | How far the Walk key pushes the stick. Running is 100%. | 45% |
| **Shift key** | The action Shift does. | Sprint |
| **Ctrl key** | The action Ctrl does. | Crouch in cover |
| **Alt key** | The action Alt does. | Walk (hold) |
| **Keys in button prompts** | Shows your keys in the game's button prompts while you use keyboard and mouse. | On |
| **Controller aim speed** | How fast the right stick turns the camera. The mouse has its own sensitivity. | 0.75x |
| **Vibration** | Controller rumble. | On |
| **Left stick dead zone** / **Right stick dead zone** | The dead zone is how far a stick can move before the game notices. Movement below this is ignored. Raise it if a stick drifts. | 0% |

## Key bindings

One row for each action, with the keys and mouse buttons that do it. See [Controls](Controls#changing-keys).

## Game

| Setting | What it does | Starts as |
|-|-|-|
| **Language** | The language of the game's text: Follow the system, English, Français, Deutsch, Italiano or Español. Needs a restart. | English |
| **Skip intro movies** | Starts straight at the title screen, without the logo movies. Needs a restart. | On |
| **Skippable cutscenes** | In a cutscene, press START, then Y to skip it. Off keeps the original rules. | On |
| **Skip cutscenes automatically** | Every cutscene skips by itself, with the ones that follow it. Fights with button prompts still play. | Off |
| **Faster level loads** | Drops the 2-second minimum the game holds every loading screen. Needs a restart. | On |
| **Faster saves** | Drops the 1 second the saving message stays after the save is done. | On |
| **Pause in the background** | Opens the pause menu when you switch to another window during play. | On |
| **Controller in the background** | The controller keeps working while another window is in front. This row may not show on every PC. | Off |
| **Resume on launch** | When the game starts, it carries on from your last checkpoint. Hold **Shift** or **BACK** while the game starts to go to the menu instead. Next start. | Off |
| **Switch save** | Choose another save slot, or make a new one, when the game starts again. Each slot is a separate playthrough. Needs a restart: choose **Restart now**, or it happens the next time you start the game. See [Saves](Saves#save-slots). | |
| **Quit items in menus** | **Quit Game** in the main menu and **Quit to Desktop** in the pause menu. | On |
| **Use the game's own Options screen** | **Options** opens the game's original screen again, with PC Settings at its bottom. Volume, brightness, aim speed and invert then come from that screen, are kept in each save slot, and leave PC Settings. | Off |
| **Reset all PC settings** | Puts every setting in this menu back to its default, the game's own options (volumes, brightness, aim) included. Your saves are not changed. | |

## Updates

| Setting | What it does | Starts as |
|-|-|-|
| **Check for updates** | Checks GitHub for a new version when the game starts. Only GitHub is contacted. Next start. | On |
| **Update channel** | **Stable** releases only, or **Beta** test versions too. A playtest version is always offered the next playtest version, whichever you choose. | Stable |
| **Time between checks** | Hours to wait before checking again: 1, 3, 6, 12, 24, 72 or 168. | 6 hours |
| **Keep the previous version** | Keeps the version before an update, so you can go back to it. | On |
| **Roll back to the previous version** | Goes back to the version before the last update, at the next start. It asks first. | |
| **Verify game files** | Checks every game file at the next start. On a hard disk this can take a few minutes. | |
| **Open the install wizard** | Opens the setup screens at the next start: to change where the game files are, or to reinstall or repair. | |
| **Report a problem** | Saves a report file (logs, settings, PC description) for you to send us. See [Reporting a problem](Reporting-a-problem). | |

**Roll back to the previous version** only shows when there is a previous version to go back to.

If you started the game from **Recomp Launcher**, the update rows are hidden. A row says **Updates come from Recomp
Launcher**: update or change version there. **Verify game files**, **Open the install wizard** and **Report a problem**
still work.

Every page also has **Reset this page**, which puts that page's settings back to their defaults.

## Sensible settings

The defaults are a good start on most PCs. If the game runs slowly, try these, one at a time:
1. **Resolution scale** to **1x**.
2. **Upscaling** to **FSR**, to keep the picture sharp at 1x.
3. **Frame rate** to **30**.

Resolution scale and Frame rate need a restart: choose **Restart now** at the bottom of the menu.

See also [Troubleshooting](Troubleshooting#the-game-runs-slowly).
