## Problems

### Windows says "Windows protected your PC"

The exe is not code-signed, so Windows does not know it yet. Click **More info**, then **Run anyway**. You can check your download first, see [[Getting Started]].

### I started PinSnip and nothing happened

That is normal. PinSnip has no main window. Look for its icon in the system tray next to the clock, or behind the small arrow that shows hidden icons.

Starting it a second time does nothing either: only one PinSnip runs at a time.

### The hotkey does nothing

Another program probably took the shortcut before PinSnip could. When that happens at startup, PinSnip tells you the hotkey "is already used by another app".

Right-click the tray icon, choose **Change hotkey** and pick a different one. See [[Changing the Hotkey]].

You can always left-click the tray icon to snip without a hotkey.

### "Save as" stopped working in another app

PinSnip owns its hotkey everywhere while it runs, and the default <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>S</kbd> is "Save as" in many programs. Change PinSnip's hotkey to something else.

### A snip does not show on top of my game

Run the game in windowed or borderless mode. A game in exclusive fullscreen can cover every other window, pinned ones included.

### My snips are gone

Snips live only in memory. Closing one, quitting PinSnip or restarting the PC removes them. Copy a snip and paste it somewhere if you want to keep it.

### The buttons are missing

They only show while the pointer is over the snip, in its top-right corner. On a very small snip they shrink to fit.

## Questions

### Can I save a snip as a file?

Not directly. Click Copy on the snip, then paste it into Paint or any app that saves pictures.

### Does PinSnip send anything anywhere?

No. It never connects to the internet and writes nothing to disk. The only thing it stores is your hotkey, in the registry.

### How much memory does it use?

About 0.1 MB while idle. While you are selecting, it holds one picture of your whole screen, and lets go of it as soon as the snip is made. Each open snip then costs about as much as its own picture.

### Does it work on Windows 10?

It is built and tested for Windows 11 only.

### Is there a settings screen?

No. The hotkey is the only setting.

## Still stuck?

[Open an issue](https://github.com/M41G/PinSnip/issues/new/choose) and say what you did, what happened, and which PinSnip and Windows versions you use.
