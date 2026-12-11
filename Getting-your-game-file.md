# Getting your game file

The port doesn't include the game. It uses the files from **your own** Xbox 360 disc. So you need a copy of that disc on
your PC, as one file ending in **.iso**. This kind of file is called a *disc image*.

## Which disc works

- *Eat Lead: The Return of Matt Hazard* for **Xbox 360**, **USA/Europe** version.
- **The PlayStation 3 version doesn't work.**
- The Xbox 360 **download** version (from the Xbox store) doesn't work. It has to be the disc.

## Why your PC's disc drive isn't enough

An Xbox 360 game disc has two parts:
- a small video part, which plays a "this disc must be played on Xbox 360" message, and
- the game itself.

An ordinary PC DVD drive can only read the video part. If you put the disc in your PC and copy it, you only get that
short video, not the game.

If the disc is in your PC's drive when the setup starts, the setup notices. It says something like:

> The disc in drive D: is an Xbox 360 game disc. A PC can't read it.

<!-- SCREENSHOT: images/wizard-disc-in-drive.png | Wizard 'Let's set up Eat Lead' page with the Xbox 360 disc in the PC drive warning -->
*The setup explains that a PC can't read the Xbox 360 disc.*

That's expected. You need an `.iso` file made in one of the ways below.

## How people make an .iso from their own disc

There are two common ways:

- **An Xbox 360 that can copy discs to its hard drive.** Consoles running homebrew software can do this. You then move
  the copy to your PC, for example with a USB stick or over your home network.
- **A PC DVD drive with special firmware.** Some older PC DVD drives can be set up to read Xbox 360 game discs. Game
  preservation groups such as Redump list which drives work and how to make a good copy.

If you know someone who already does this, ask them to make the image from **your** disc.

A copied folder of the disc's files also works, as long as it has a file called `default.xex` in it. In the setup, click
**More options**, then **My game is a folder of files...**.

**Please don't download the game from the internet.** Apart from the legal problem, downloaded copies are often changed,
and the setup may refuse copies that don't match the original disc.

## If you double-clicked the .iso file

In Windows, double-clicking an `.iso` file opens it as a new drive letter (this is called *mounting*). You don't need
to do that.

If the setup sees your game file open as a drive, it says:

> Your game file is open as drive E:. That's fine.

It then offers **Use this file**, which uses the `.iso` file itself. You can also choose the `.iso` file with
**Find my game file...**, or drag it onto the setup window.

## If your file is in a .zip

If your file ends in `.zip`, `.7z` or `.rar`, it is compressed. The setup says **This is a compressed (zipped) file.**

1. Right-click the file.
2. Choose **Extract All** (or use the program you normally use to unzip files).
3. Use the `.iso` file that comes out.

## If the setup still says no

See [Troubleshooting](Troubleshooting#the-setup-doesnt-accept-my-game-file) for each message and what to do.
