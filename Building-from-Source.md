## What you need

- [Rust](https://rustup.rs) with the MSVC toolchain
- The Windows 10/11 SDK, which ships with the Visual Studio Build Tools

## Build

```powershell
git clone https://github.com/M41G/PinSnip.git
cd PinSnip
cargo build --release
.\target\release\pinsnip.exe
```

## Test

```powershell
cargo test
```

The tests cover the maths: selection, resizing, button layout, the shadow, hotkey names. They do not open windows, so also try a change by hand. The checklist is in [CONTRIBUTING.md](https://github.com/M41G/PinSnip/blob/main/CONTRIBUTING.md).

## Project layout

```
src/main.rs        the whole app
build.rs           embeds the app icon and trims the exe's headers
assets/            logo, icon sources (SVG) and pinsnip.ico
```

To rebuild the icon after editing the SVGs, run `assets\build-icon.ps1` (it uses Microsoft Edge to render), then `node assets/shrink-icon.js` to compress it.

## How it works

PinSnip is a single Rust file on raw Win32 and GDI through [`windows-sys`](https://crates.io/crates/windows-sys), with no UI framework.

- One `BitBlt` copies the whole desktop, all monitors, into memory when you press the hotkey.
- Your selection is cropped into its own bitmap, and the full-screen copy is freed right away.
- Each snip is a borderless window with rounded corners. Its soft shadow is four thin strips around it, so a large snip costs little more memory than its own picture.
- A few seconds after you stop using it, PinSnip hands its idle memory back to Windows.
- Closing a snip frees its bitmap. Nothing is written to disk at any point.

## Why the exe is so small

- The release build does not include Rust's standard library or a C runtime. It calls Windows directly.
- It is optimised for size, and the exe's headers are trimmed in `build.rs`.
- The icon is recompressed by `assets/shrink-icon.js`.

If you send a pull request, please say how the exe size changed.
