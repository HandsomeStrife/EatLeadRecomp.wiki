# Saves

## How the game saves

The game saves by itself at checkpoints, as it did on the Xbox 360. There is no "save now" button.

The game keeps **one** save. Each new checkpoint replaces the last one.

## Continue, or a new game

The first row of the main menu says:
- **New** if you have never played, or
- **Continue** once you have.

There is no separate **New Game** row. That is how the original game works.

**To start a new game when you already have a save:**

1. First, make a copy of your save if you want to keep it. See [Backing up your save](#backing-up-your-save).
2. In the main menu, choose **Select Map**.
3. Choose the first chapter, **Hide and Sake**.
4. The game warns that this **will overwrite your saved data**. Choose **Yes**.
5. Choose a difficulty.

Your old save is replaced when the new game reaches its first checkpoint.

<!-- SCREENSHOT: images/main-menu.png | The game's main menu: Continue, Options, Select Map, Credits, Quit Game -->
*The main menu, with Continue and Select Map.*

## Carry on straight away

In [PC Settings](PC-Settings) (**Game** page), **Resume on launch** makes the game carry on from your last checkpoint as
soon as it starts, without the menus. It is off to start with.

To go to the menu instead for one start, hold **Shift** (or **BACK** on a controller) while the game starts.

## Where your saves are

1. Press the **Windows key** and **R** together. A small **Run** box opens.
2. Type `%APPDATA%\EatLeadRecomp` and press **Enter**.
3. File Explorer opens. Your saves are in the **user** folder.

That folder also has `eatlead.toml`, which holds your PC Settings.

If you use the portable `.zip` copy instead of Setup, everything is kept in the folder you unzipped it to.

## Backing up your save

1. Quit the game.
2. Open the save folder (see above).
3. Copy the **user** folder somewhere safe, such as your Documents folder.

**To put it back:**
1. Quit the game.
2. Copy your saved **user** folder back into `%APPDATA%\EatLeadRecomp`, and replace the files that are there.

## Updates and uninstalling

- Updating keeps your saves and settings.
- Uninstalling asks whether to delete your saves and settings. **No** is already selected. Click **Yes** only if you
  want them deleted. See
  [Uninstalling](Uninstalling).

## Coming in the next playtest: save slots

> **Not in the current playtest yet.** These are finished and waiting for the next playtest version.

- **Save slots.** Keep several playthroughs side by side, so you can start a new game without losing your current one.
  When you have more than one save, a **Choose a save** screen opens when the game starts. Your current save becomes
  **Save 1**, and it stays where it is now.
- **Automatic backups.** Each time the game starts, it keeps a copy of the save, if it changed. It keeps the last three.

This page will explain how to use them when that playtest is out.
