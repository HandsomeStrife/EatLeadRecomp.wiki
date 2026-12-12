# Saves

## How the game saves

The game saves by itself at checkpoints, as it did on the Xbox 360. There is no "save now" button.

Each save slot keeps **one** save. Each new checkpoint replaces the last one in that slot. You can have several
slots, each a separate playthrough: see [Save slots](#save-slots).

## Continue, or a new game

The first row of the main menu says:
- **New** if you have never played, or
- **Continue** once you have.

There is no separate **New Game** row. That is how the original game works.

**To start a new game without losing your current one,** use a new save slot. See [Save slots](#save-slots).

**To start again in the same slot:**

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

With more than one save slot, it carries on with the slot you pick.

## Save slots

The original game keeps one save. On PC you can keep several, each one a separate playthrough with its own progress and
achievements. Your first save is **Save 1**, and it stays exactly where it always was.

**To start a new game without losing your current one:**
1. Open **Options** (PC Settings opens), go to the **Game** page, choose **Switch save** and press **A**. It now says
   **Scheduled**.
2. Choose **Restart now**, or just play on: it happens the next time you start the game. In a level, restarting loses
   what you did since your last checkpoint, so the game asks first.
3. The game opens on **Choose a save**. Pick **+ New save slot**, press **A** to make it, then **A** again to play it. A
   new slot is empty, so the main menu says **New** instead of **Continue**.

**Once you have more than one slot**, **Choose a save** shows every time the game starts, with the one you played last
already selected. Press **A** (or **Enter**, or click **Play**) to carry on. Each slot shows its chapter and when you
last played it.

| | Controller | Keyboard | Mouse |
|-|-|-|-|
| Play the selected save | **A** | **Enter** | **Play**, or double-click |
| Rename it | **Y** | **F2** | **Rename** |
| Delete it | **X** | **Delete** | **Delete** |
| Quit | **BACK** | **Esc** | **Quit** |

- **Renaming with a controller:** up and down change a letter, left and right move along the name, **X** removes a
  letter, **A** saves it and **B** cancels. On a keyboard, just type.
- **Deleting always asks first, with No selected.** A deleted slot goes to the **Recycle Bin**, so you can still get it
  back. Deleting **Save 1** empties it instead: it stays in the list, ready for a new game.
- If Windows asks whether to delete the slot permanently (for example when it is too big for the Recycle Bin) and you
  say No, nothing is deleted. For **Save 1**, part of it may already be in the Recycle Bin by then, and the game says
  so.
- You can't switch slots while you're playing: switching always restarts the game.

The game's own options (volumes, brightness, aim speed, invert) are in PC Settings, so they are the same in every slot.

## Automatic backups

Each time the game starts, it keeps a copy of that slot's save, if it changed since the last copy. It keeps the last
three, in the slot's `save-backups` folder (`1` is the newest). See [Where your saves are](#where-your-saves-are).

To go back to one, quit the game and copy the `B13EBABEBABEBABE` folder from inside a numbered backup over the one next
to `save-backups`. These copies only last three changes: once the game saves again, the next start copies that.

## If a save looks damaged

A crash while saving can leave a save damaged (the wrong size, or not laid out the way the game writes saves). If the
game finds one, it doesn't back it up, so it doesn't push out a good copy. If the game has a good backup of that slot:
- it puts a copy of that last good save in `save-backups\before-damage\<date and time>`. The game never replaces or
  removes that copy, even after you start over and save many times,
- before the game starts, a message says so, with a button that opens that folder. It shows until you press **OK**, and
  comes back only if a different save goes bad later.

To go back to that copy, quit the game and copy everything in its folder into the slot's folder (`user` for Save 1),
replacing the files there.

Deleting a slot (or emptying Save 1) sends its backups to the Recycle Bin with the rest of it.

## Where your saves are

1. Press the **Windows key** and **R** together. A small **Run** box opens.
2. Type `%APPDATA%\EatLeadRecomp` and press **Enter**.
3. File Explorer opens. **Save 1** is in the **user** folder. Other slots are in **user-slots**, one numbered folder
   each.

That folder also has `eatlead.toml`, which holds your PC Settings.

If you use the portable `.zip` copy instead of Setup, everything is kept in the folder you unzipped it to.

## Backing up your save

1. Quit the game.
2. Open the save folder (see above).
3. Copy the **user** folder (and **user-slots**, if you have more than one slot) somewhere safe, such as your
   Documents folder.

**To put it back:**
1. Quit the game.
2. Copy your saved folders back into `%APPDATA%\EatLeadRecomp`, and replace the files that are there.

## Updates and uninstalling

- Updating keeps your saves and settings.
- Going back to the previous version plays **Save 1**: older versions don't have save slots. If you are on another slot,
  the game says so first. Your other slots are kept and come back when you update again.
- Uninstalling asks whether to delete your saves and settings. **No** is already selected. Click **Yes** only if you
  want them deleted. See
  [Uninstalling](Uninstalling).
