The default hotkey is <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>S</kbd>.

## Change it

1. Right-click the tray icon and choose **Change hotkey**.
2. A small window asks you to press a new shortcut.
3. Hold the modifier keys you want and press a key. The new hotkey works right away.

Press <kbd>Esc</kbd> on its own to close the window without changing anything.

## Which shortcuts are allowed

- A key together with <kbd>Ctrl</kbd>, <kbd>Alt</kbd> or <kbd>Win</kbd>. You can add <kbd>Shift</kbd> to any of these.
- <kbd>F1</kbd> to <kbd>F24</kbd>, <kbd>Print Screen</kbd> or <kbd>Pause</kbd> on their own.

<kbd>Shift</kbd> with a letter is not enough, because you need that for typing.

| Message in the window | What it means |
| --- | --- |
| Hold Ctrl, Alt or Win with that key. | That key cannot be a hotkey on its own |
| Already used by another app. Try another. | Windows or another program owns that shortcut. PinSnip keeps your old one |

## Good to know

- While PinSnip runs, it owns its hotkey in every app. With the default, <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>S</kbd> will no longer reach other programs, where it is often "Save as". Pick another shortcut if you need that one.
- The tray icon shows the current hotkey when you hover it.

## Where it is saved

In the registry, under `HKEY_CURRENT_USER\Software\PinSnip`, as the value `Hotkey`. Nothing else is stored.

### Back to the default

Quit PinSnip, then run this in PowerShell and start PinSnip again:

```powershell
reg delete HKCU\Software\PinSnip /f
```
