# Reporting a problem

When something goes wrong (a crash, a glitch, a confusing message), please tell us. A problem report helps us find out
why.

## Where the button is

There are two **Report a problem** buttons. They make the same report.

- **In the game:** open **Options** (PC Settings opens), go to the **Updates** page and choose **Report a problem**. In a
  level, open it from the pause menu, so the game stays paused.
- **In the setup window**, if the game won't start: the **Report a problem** link is at the bottom of every setup
  screen (the screens that set up the game, before it starts).

<!-- SCREENSHOT: images/report-link.png | Bottom of the setup window: the 'Report a problem' and 'Quit' links, with the 'Saved ... on your Desktop' message under them -->
*The Report a problem link, at the bottom of the setup window.*

## Making a report

### In the game

1. Open **Options**, then the **Updates** page, and choose **Report a problem**.
2. Under **What kind of problem?**, pick one, such as **Crash**, **Graphics glitch** or **Sound problem**. Use left and
   right, or **A**, so a controller needs no typing.
3. **What happened?** is optional. With a keyboard, select the box and type. Press **Tab** or **Esc** when you're done.
   With a controller, you can leave it empty.
4. Choose **Save report**.
5. It says where it saved the file. **Open folder** shows it to you. **Close** goes back to the menu.

**B** or **Esc** leaves the report at any time. While you are typing, the first **Esc** only finishes typing (your text
is kept), and a second **Esc** leaves. What you chose and typed is kept for next time, until you save a
report.

### If the game won't start

1. Click **Report a problem** at the bottom of the setup window.
2. A message says **Saved "EatLead-problem-report-....zip" on your Desktop.**

If the setup window doesn't open by itself, you can still send the logs: see
[If the game won't start at all](#if-the-game-wont-start-at-all).

### Where the file goes

The report is saved on your **Desktop** as `EatLead-problem-report-<date>-<time>.zip`. If the Desktop can't be used, it
goes in a **reports** folder next to the game's logs, and the game tells you where.

Make the report **soon after** the problem. The report includes the game's three newest logs, and each start of the
game makes a new one.

## What's in the report

The zip file holds:
- what you typed in **What happened?** (from the game's report only), exactly as you typed it,
- a description of your PC: the Windows version, processor, memory, graphics card, graphics driver and free disk space,
- the port's version number, and whether the game is installed properly,
- your PC Settings,
- where your game files are (the install record),
- the update history,
- the three newest game logs, including the one from this session.

Your Windows user name and your PC's name are taken out of every file before the zip is saved, except what you typed. It does not include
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

If the game closes before you can reach PC Settings, and the setup window doesn't open, you can send the log files
yourself:

1. Press the **Windows key** and **R** together.
2. Type `%LOCALAPPDATA%\EatLeadRecomp\logs` and press **Enter**.
3. Send the newest `.log` files.

If you use the portable `.zip` copy, the logs are in the **logs** folder inside the game's folder.

These logs are not cleaned the way a report is. They may show your Windows user name in folder names.

## Extra tools

We may ask you to use an extra key, for example **F10** to mark the moment something went wrong. See
[Keys and tools](Keys-and-tools).
