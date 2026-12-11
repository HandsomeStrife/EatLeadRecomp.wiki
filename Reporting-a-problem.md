# Reporting a problem

When something goes wrong (a crash, a glitch, a confusing message), please tell us. A problem report helps us find out
why.

## Where the button is

The **Report a problem** link is at the **bottom of the setup window**: the screens that set up the game, before it
starts. It is on every setup screen.

There isn't one inside the game yet. We're working on it.

<!-- SCREENSHOT: images/report-link.png | Bottom of the setup window: the 'Report a problem' and 'Quit' links, with the 'Saved ... on your Desktop' message under them -->
*The Report a problem link, at the bottom of the setup window.*

## Making a report

### If the problem happened while setting up

1. Click **Report a problem** at the bottom of the setup window.
2. A message says **Saved "EatLead-problem-report-....zip" on your Desktop.**

### If the problem happened in the game

The setup window doesn't show by itself once the game is installed, so open it like this:

1. In the game, open **Options**, then **PC Settings**, then the **Updates** page.
2. Choose **Open the install wizard**.
3. Quit the game, then start it again. The setup window opens.
4. Click **Report a problem** at the bottom.
5. Click **Quit** next to it. Nothing is changed. Next time, the game starts as normal.

Make the report **soon after** the problem. The report includes the game's three newest logs, and each start of the
game makes a new one.

## What's in the report

The zip file holds:
- a description of your PC: the Windows version, processor, memory, graphics card, graphics driver and free disk space,
- the port's version number, and whether the game is installed properly,
- your PC Settings,
- where your game files are (the install record),
- the update history,
- the three newest game logs.

Your Windows user name and your PC's name are taken out of every file before the zip is saved. It does not include
your saves. Folder names are left in, such as where your game file is. You can open the zip and read every file to
check.

The report doesn't send anything. It only saves the zip on your Desktop.

## Sending it to us

Send the zip file, with a few words about what happened, to the person who invited you to the playtest.

If you have a GitHub account, you can instead open an issue on the
[Issues page](https://github.com/HandsomeStrife/EatLeadRecomp/issues) and attach the zip.

**What to write:**
- what you were doing,
- what you expected,
- what happened instead,
- whether it happens every time.

## If the game won't start at all

If the game closes before you can reach PC Settings, you can send the log files yourself:

1. Press the **Windows key** and **R** together.
2. Type `%LOCALAPPDATA%\EatLeadRecomp\logs` and press **Enter**.
3. Send the newest `.log` files.

If you use the portable `.zip` copy, the logs are in the **logs** folder inside the game's folder.

These logs are not cleaned the way a report is. They may show your Windows user name in folder names.

## Extra tools

We may ask you to use an extra key, for example **F10** to mark the moment something went wrong. See
[Keys and tools](Keys-and-tools).
