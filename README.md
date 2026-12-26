# Grippy (Rust preview)

A test build of Grippy, rewritten in Rust. Keep using the normal Grippy, which is on the [main branch](https://github.com/EeK9X/Grippy-builds/tree/main) and never updates to this one.

**[Download 3.15.1-rust.1](https://github.com/EeK9X/Grippy-builds/raw/rust-builds/Grippy-Rust-3.15.1-rust.1-portable.zip)** for Windows 10 and 11

It has passed its automated tests, but nobody has used it on a real PC yet.

## Try it

1. Unzip it into a folder of its own, for example in Documents.
2. Exit the normal Grippy from its tray icon. While that one runs, the preview leaves the shortcuts to it.
3. Start `Grippy-Rust.exe`. It offers to take over your shortcuts if it finds them. Otherwise choose Settings > "Import settings..." and pick your Grippy folder. Nothing in that folder changes.

The app isn't code-signed yet. If Windows shows "Windows protected your PC", click "More info", then "Run anyway". Smart App Control has no such button and blocks the app while it is on.

## Good to know

- It asks GitHub for a newer preview once a day when it starts. It never downloads one by itself, and you can turn the check off on the Updates tab.
- To go back, choose "Uninstall..." on the Settings tab and start your normal Grippy.
