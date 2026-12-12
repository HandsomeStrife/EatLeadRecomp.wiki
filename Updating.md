# Updating

The game updates itself. You don't need to download Setup again.

## How it works

1. While you play, the game checks GitHub for a new version in the background. Only GitHub is contacted.
2. **The next time you start the game**, it says **Version ... is available**, with a list of what's new.
3. Choose one:
   - **Update**: downloads the new version, then restarts the game. Your saves, settings and game files are not touched.
   - **Later**: starts the game as it is. It asks again the next time you start the game.
   - **Skip this version**: doesn't offer this version again.

<!-- SCREENSHOT: images/update-offer.png | The 'Version ... is available' screen with What's new and Update / Later / Skip this version -->
*The update offer.*

After an update, you may see **Preparing the graphics** for a moment, and then **Optimising shaders for your graphics
card**. That is normal after an update.

If the download fails, the game says **The update didn't work**. Nothing is changed, and the game starts with your
current version.

If you play the portable `.zip` copy from a folder the game can't write to, it opens the download page instead.

## If you play from Recomp Launcher

When **Recomp Launcher** starts the game, the launcher keeps it up to date, so the game doesn't check for updates or
offer them itself. Update or change version in Recomp Launcher.

On the **Updates** page of PC Settings, the update rows are hidden, and a row says **Updates come from Recomp
Launcher**. **Verify game files**, **Open the install wizard** and **Report a problem** still work there.

## Playtest versions

Playtest versions are always offered the next playtest version. You don't need to change any setting for that.

## Changing how often it checks

In [PC Settings](PC-Settings), on the **Updates** page:
- **Check for updates**: turn checking on or off.
- **Time between checks**: 1, 3, 6, 12, 24, 72 or 168 hours (one week). It starts at 6 hours.
- **Update channel**: **Stable**, or **Beta** to get test versions too.

The setup's **All set!** screen also has a **Check for updates when the game starts** tick box.

## Going back to the previous version

**If a new version won't start**, the game notices. If it failed to start more than once, it says
**Version ... didn't start properly** and offers:
- **Go back to ...**: the version you had before.
- **Keep ...**: stay on the new version.

Saves and settings are kept either way.

**To go back yourself:**
1. Open **Options** (PC Settings opens), then the **Updates** page.
2. Choose **Roll back to the previous version**, and say yes.
   This row only shows when there is a previous version to go back to.
3. Quit and start the game again. It goes back at that start.

This only works if **Keep the previous version** is on. It is on to start with. Only one previous version is kept.

The previous version plays **Save 1**, because older versions don't have save slots. See
[Saves](Saves#updates-and-uninstalling).

## If an update was interrupted

If an update stops halfway, for example because your PC lost power, the game undoes it at the next start. It says
**The update to ... was interrupted** and **It was undone, so you're still on ...**. Your saves and settings are kept.

If the game still won't start at all:
1. Download **EatLeadSetup.exe** again from the
   [Releases page](https://github.com/HandsomeStrife/EatLeadRecomp/releases).
2. Run it.

It repairs the program. Your saves, settings and game files stay as they are.
