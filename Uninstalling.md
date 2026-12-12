# Uninstalling

## Removing the port

1. Open **Settings**, then **Apps**, then **Installed apps** (on Windows 10: **Apps & features**).
2. Find **Eat Lead PC port**.
3. Choose **Uninstall** (on Windows 11, it is under the **...** button next to it).

It asks up to two questions.

**1. "Also delete the Eat Lead game files (about 6 GB) in this folder?"**
- **Yes** deletes the game files the setup copied. Anything else you keep in that folder stays.
- If some files can't be deleted (another program is using them, say), it tells you which folder they are still in.
- It only asks this if the setup copied the game. If you play straight from your `.iso` file, or from your own folder,
  it doesn't ask, and never touches them.

**2. "Also delete your saves and settings?"**
- This means every save slot.
- **No** is already selected. Click **Yes** only if you want them deleted.
- **No** keeps them, so they are there if you install again.

The port's graphics cache is always removed. The game makes it again if you reinstall.

## The portable .zip copy

The portable copy isn't installed, so it isn't in **Installed apps**. Quit the game and delete its folder. Its saves and
settings are inside that folder, and normally its game files too, so copy anything you want to keep first.

## Quiet uninstall (advanced)

If you uninstall quietly, for example from a script with `/SILENT` or `/VERYSILENT`, it can't ask the questions. So it
**keeps**:
- the game files (about 6 GB, normally in `%LOCALAPPDATA%\Programs\EatLeadRecomp\game`), and
- your saves and settings (in `%APPDATA%\EatLeadRecomp`).

Delete those folders yourself if you don't want them.
