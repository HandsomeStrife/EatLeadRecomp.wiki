# Troubleshooting

If your problem isn't here, please [report it](Reporting-a-problem).

## Installing

### Windows says "Windows protected your PC"

This is Windows SmartScreen. It shows for small free projects that haven't paid for a signing certificate.
Click **More info**, then **Run anyway**.

### Installing is very slow

Copying about 6 GB takes a while, especially from or to an older **hard disk**. That's normal.

- The screen shows how much is done and roughly how long is left.
- You can leave it running.
- To finish another time, click **Cancel**, then **Stop**. What's been copied is kept. Next time you start the game,
  click **Carry on**.

### The progress bar stops for a while

Your antivirus program may be checking each file as it is copied, or a hard disk may be waking up. The setup waits
for it. Give it a few minutes before you worry.

### The setup doesn't accept my game file

The setup explains the problem in plain words. The common ones:

| What it says | What to do |
|-|-|
| **This is the PlayStation 3 version of Eat Lead.** | Only the Xbox 360 disc works. |
| **This copy only has the "play this disc on Xbox 360" message** | The disc was copied in a normal PC drive. See [Getting your game file](Getting-your-game-file). |
| **This is an Xbox 360 download, not the disc.** | It has to be a copy of the disc. |
| **This is a different Xbox 360 game.** | Choose your Eat Lead file. |
| **This is Eat Lead, but a different version of it.** | It may be from another country, or the copy was changed. Only the USA/Europe disc works. Please [send us a report](Reporting-a-problem). |
| **This game file is incomplete.** | The copy didn't finish. Copy the file again. |
| **This is a compressed (zipped) file.** | Right-click it, choose **Extract All**, then use the `.iso` file that comes out. |
| **This is just one file from the game.** | Choose the `.iso` file of the whole disc, or the whole folder. |
| **There isn't enough free space on this drive.** | Free up some space and click **Check again**, or click **Change where it goes...** and pick another drive. |

<!-- SCREENSHOT: images/wizard-wrong-disc.png | Wizard after choosing a wrong file, e.g. 'This is the PlayStation 3 version of Eat Lead.' -->
*An example: the setup explains why it can't use a file.*

### "Some of the game files are damaged"

A few files in your copy don't match the original disc.
1. If you can, make a new copy of your disc and click **Try again**.
2. Or click **Install anyway**. The game may still work, but it might misbehave where those files are used.

### "The game files can't be found"

The game was installed, but its files have moved or been deleted, or the `.iso` file it plays from is gone. Choose the
files again, or install from your `.iso` again.

## Starting the game

### "Preparing the graphics" or "Optimising shaders" takes a long time

The game gets its shaders (the small programs that draw the graphics) ready, so nothing pops in while you play. It happens:
- during setup,
- the first time the game starts,
- after an update, a new graphics card, a graphics driver update, or a change to some graphics settings.

**Preparing the graphics**: if it takes longer than it should, a **Skip** button appears. The game then prepares the
graphics while you play, and tries again next time.

**Optimising shaders for your graphics card**: you can skip it with **Skip (some objects may appear late)**, or with
**Enter**, **Esc** or **A**.

### The game warns about my PC before setup

- **Your graphics driver is out of date.** Click **Get the latest driver**, install it, restart your PC, then try again.
- **Your graphics driver isn't installed.** Windows is using its basic display driver. Install the driver from your
  graphics card maker's website, restart, then try again.
- **Your graphics card can't run this game.** The game needs a graphics card that supports DirectX 12.
- **This version of Windows is too old.** The game needs Windows 10 (version 1909 or newer) or Windows 11, 64-bit.
  Run Windows Update, then try again.

### The game won't start after an update

If it fails to start more than once, the game offers to go back to the version you had before. See
[Updating](Updating#going-back-to-the-previous-version).

If it won't start at all, download **EatLeadSetup.exe** again and run it. It repairs the program and keeps your saves,
settings and game files.

## Playing

### How do I switch between full screen and a window?

Open **Options** (PC Settings opens), **Display**, **Window mode**. Choose **Windowed**, **Borderless fullscreen** (the
default) or **Exclusive fullscreen**.

The setup screens always open in a window. The game goes back to your choice when you click **Play**.

### The picture is stretched, or has black bars

**Keep aspect ratio** (on the **Display** page) is on to start with: it adds black bars instead of stretching the
picture. Turn it off to fill the screen.

### Dark areas look too dark

On the **Display** page of PC Settings, set **Display type** to **PC monitor**, or raise **Brightness**. Both change
straight away.

### The game runs slowly

Try these in [PC Settings](PC-Settings), one at a time:
1. **Graphics**, **Resolution scale**: **1x**. This makes the biggest difference.
2. **Graphics**, **Upscaling**: **FSR**, to keep the picture sharp at 1x.
3. **Display**, **Frame rate**: **30**.

Resolution scale and Frame rate need a restart: choose **Restart now** at the bottom of the menu.

Also make sure your graphics driver is up to date.

To see the frame rate, press **F3**. See [Keys and tools](Keys-and-tools).

### The game pauses when I click another window

That's on purpose. **Pause in the background** and **Mute in the background** are on to start with. You can turn
them off in PC Settings: **Pause in the background** is on the **Game** page, **Mute in the background** on the
**Audio** page.

To use the controller while another window is in front, turn on **Controller in the background**.

### The mouse pointer disappears

That's on purpose: it hides when you use the controller or the keyboard. Move the mouse, click or turn the wheel and it
comes back.

### The mouse doesn't aim, or the keyboard does nothing

Check **Controls**, **Keyboard and mouse** in PC Settings. It should be **Auto** or **Always**, not **Off**.

### A cutscene can't be skipped, or the skip prompt shows while I'm playing

Fights with button prompts can't be skipped: that is on purpose. Anything else, please
[report it](Reporting-a-problem), and say which level you were in and what was happening.

### Where did the game's Options screen go?

**Options** now opens PC Settings, with the game's own options in it: the volumes on the **Audio** page,
**Brightness** on **Display**, and **Invert vertical aim** and **Controller aim speed** on **Controls**. To have the
original screen back, turn on **Use the game's own Options screen** on the **Game** page.

### How do I start a new game?

Use a new save slot, so your current game is kept. See [Saves](Saves#save-slots).

### The game says a save looks damaged

The game kept a copy of your last good save. See [Saves](Saves#if-a-save-looks-damaged).

### How do I quit?

Choose **Quit Game** in the main menu, or **Quit to Desktop** in the pause menu.
