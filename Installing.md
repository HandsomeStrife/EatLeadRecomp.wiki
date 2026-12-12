# Installing

This takes about 15 minutes. Most of that is waiting while the game copies. It can take longer if your game file is on
an older hard disk.

Before you start, have your game file ready. See [Getting your game file](Getting-your-game-file).

## 1. Download Setup

1. Go to the [Releases page](https://github.com/HandsomeStrife/EatLeadRecomp/releases).
2. Find the newest release called **Eat Lead PC port ... (playtest)**. It is near the top of the page.
   (Ignore the one called **Playtest update feed**. It is for the game's automatic updates.)
3. Under **Assets**, click **EatLeadSetup.exe** to download it.

   <!-- SCREENSHOT: images/release-assets.png | GitHub release page, Assets list expanded, EatLeadSetup.exe visible -->
   *The Assets list on the Releases page.*

You don't need a GitHub account to download.

The same release also has a `.zip` file. That is a portable copy for people who don't want to install anything.
Most people should use **EatLeadSetup.exe**.

## 2. Run Setup

1. Double-click **EatLeadSetup.exe**. It is usually in your **Downloads** folder.
2. Windows may show a blue box that says **"Windows protected your PC"**. This is normal for small free projects that
   haven't paid for a signing certificate.
   1. Click **More info**.
   2. Click **Run anyway**.

   <!-- SCREENSHOT: images/smartscreen.png | Windows SmartScreen box after clicking More info, Run anyway button visible -->
   *Windows SmartScreen: click More info, then Run anyway.*

3. Click **Next** until Setup finishes.
   - It installs just for you, so it doesn't ask for an administrator password.
   - It can put an **Eat Lead** shortcut on your desktop. This box is ticked to start with.
   - It also adds **Eat Lead** to the Start menu.

   <!-- SCREENSHOT: images/setup-shortcut.png | EatLeadSetup.exe page with the 'Put a shortcut on my desktop' tick box -->
   *Setup: the desktop shortcut tick box.*

4. On the last page, leave **Start Eat Lead and set up the game** ticked, and click **Finish**.

   <!-- SCREENSHOT: images/setup-finish.png | EatLeadSetup.exe last page with 'Start Eat Lead and set up the game' ticked -->
   *Setup: the last page.*

## 3. Set up the game

The first time the game starts, it shows its own setup screens. These open in a normal window, not full screen, so you
can see File Explorer next to it.

At the bottom of every setup screen there is a **Report a problem** link. See [Reporting a problem](Reporting-a-problem).

### "Before we start" (only if your PC needs attention)

The setup checks your PC first. If it finds a problem, it tells you before anything else:
- **Your graphics driver is out of date.** It gives you a link to get the latest one. You can still carry on.
- **Your graphics card can't run this game**, or **your graphics driver isn't installed.**
- **This version of Windows is too old.**

For any of these except the old driver, the game probably won't start until they are fixed. You can still click **Try anyway**.

<!-- SCREENSHOT: images/wizard-before-we-start.png | Wizard 'Before we start' page with an out-of-date driver warning -->
*The setup warning about an old graphics driver.*

### "Let's set up Eat Lead": choose your game file

The setup looks for your game file in your **Downloads**, **Desktop** and **Documents** folders.

**If it finds your game,** it says **We found your game** and shows the file name. Click **Use this file**.

<!-- SCREENSHOT: images/wizard-welcome-found.png | Wizard 'Let's set up Eat Lead' page with 'We found your game' and Use this file -->
*The setup has found the game file.*

**If it doesn't find it,** do one of these:
- Click **Find my game file...** and choose your `.iso` file.
- Or open the folder with your `.iso` file in File Explorer. Drag the file onto the setup window and let go.
- Or click **More options**. Paste where the file is into the box, and click **Use**.

<!-- SCREENSHOT: images/wizard-welcome-find.png | Wizard 'Let's set up Eat Lead' page with no file found: Find my game file... button and the drag-and-drop line, More options opened -->
*The setup screen with Find my game file... and More options.*

If your game is a folder of files instead of one `.iso` file, click **More options**, then
**My game is a folder of files...**.

If you don't have a game file yet, click **How do I get my game file?**.

### "Checking your game file"

The setup checks that the file is the right game. If something is wrong, it tells you in plain words. See
[Troubleshooting](Troubleshooting#the-setup-doesnt-accept-my-game-file).

### "Ready to install"

1. It says **Your game file is good**.
2. It shows where the game will go, how much space it needs, and how much space the drive has.
   - To put it on another drive, click **Change where it goes...**.
   - If there isn't enough space, free some up and click **Check again**.
3. Click **Install**.

<!-- SCREENSHOT: images/wizard-ready.png | Wizard 'Ready to install' page with space figures and the Install button -->
*Ready to install.*

Under **More options** you can choose **Play straight from the .iso file** instead. That uses no extra space, but the
`.iso` file must stay where it is. **Install** is the recommended choice.

### "Installing..."

The setup copies the game and checks every file against the original disc. The screen shows how much is done and
roughly how long is left.

- You can leave it running.
- Large files on a hard disk can take a few minutes.
- To stop, click **Cancel**, then **Stop**. What's been copied so far is kept. Next time, click **Carry on**.

<!-- SCREENSHOT: images/wizard-installing.png | Wizard 'Installing...' page with progress bar and time left -->
*Installing, with the time left.*

### "Preparing the graphics"

The setup gets the game's shaders ready, so nothing pops in later. Shaders are the small programs that draw the
graphics. This is usually quick.
If it takes longer than it should, a **Skip** button appears. The game then prepares the graphics while you play.

<!-- SCREENSHOT: images/wizard-preparing-graphics.png | Wizard 'Preparing the graphics' page with progress bar -->
*Preparing the graphics.*

### "All set!"

1. It says **The game is installed and every file checked out.**
2. **Check for updates when the game starts (recommended)** is ticked. Leave it ticked to get new playtest versions.
3. **Delete my game file to free up space** is not ticked. You can tick it if you want the disk space back.
   - Your `.iso` file goes to the **Recycle Bin** when you click **Play**.
   - You need the `.iso` again only if you ever reinstall or repair the game.
   - If the file is too big for the Recycle Bin, or is on a USB or network drive, it asks first. Choose **Keep it** or
     **Delete it for good**.
4. Click **Play**.

<!-- SCREENSHOT: images/wizard-all-set.png | Wizard 'All set!' page with the update tick box, the 'Delete my game file' tick box and Play -->
*All set! Click Play.*

## 4. The first start

The first time the game starts, you may see **Optimising shaders for your graphics card**. Your graphics driver is
getting the game's shaders ready. It only takes this long the first time, and after an update or a driver change.

You can skip it with **Skip (some objects may appear late)**, or by pressing **Enter**, **Esc** or **A** on a controller.

<!-- SCREENSHOT: images/optimising-shaders.png | 'Optimising shaders for your graphics card' screen with progress bar and Skip button -->
*Optimising shaders on the first start.*

After that, the game starts full screen.

Once the game has started, your shortcuts and the game window change to the icon on your Eat Lead disc. The taskbar
button follows from the next start. To keep the port's own icon, turn off **Game icon from your disc** on the
**Display** page of [PC Settings](PC-Settings).

From now on, use the **Eat Lead** shortcut on your desktop or in the Start menu.
