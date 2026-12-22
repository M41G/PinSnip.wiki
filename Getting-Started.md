PinSnip needs Windows 11, 64-bit. There is nothing to install.

## Download

Get `PinSnip.exe` from the [latest release](https://github.com/M41G/PinSnip/releases/latest). Put it anywhere you like, for example a `PinSnip` folder in your Documents.

### Check your download (optional)

Every release lists the SHA-256 of `PinSnip.exe`. To compare, open PowerShell in the folder with the exe and run:

```powershell
Get-FileHash .\PinSnip.exe -Algorithm SHA256
```

The hash it prints should match the one in the release notes.

## First run

Double-click `PinSnip.exe`.

The exe is not code-signed, so Windows may show **Windows protected your PC** the first time. Click **More info**, then **Run anyway**.

No window opens. PinSnip sits in the system tray, next to the clock. If you do not see its icon, click the small arrow that shows hidden icons. You can drag the icon out of there to keep it visible.

Press <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>S</kbd> to take your first snip. See [[Using PinSnip]] for everything you can do with it.

## Start with Windows

1. Press <kbd>Win</kbd> + <kbd>R</kbd>, type `shell:startup` and press <kbd>Enter</kbd>. A folder opens.
2. Right-click `PinSnip.exe`, choose **Show more options**, then **Create shortcut**.
3. Move that shortcut into the folder from step 1.

PinSnip now starts every time you sign in.

## Update

1. Right-click the tray icon and choose **Quit**.
2. Replace `PinSnip.exe` with the new one from the releases page.
3. Start it again.

Your hotkey is kept.

## Uninstall

1. Right-click the tray icon and choose **Quit**.
2. Delete `PinSnip.exe`.
3. If you made a startup shortcut, delete it from the `shell:startup` folder.

The only thing PinSnip leaves behind is your saved hotkey in the registry. To remove that too, run this in PowerShell:

```powershell
reg delete HKCU\Software\PinSnip /f
```
