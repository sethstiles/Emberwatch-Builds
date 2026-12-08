# Emberwatch builds

Game builds for **Emberwatch**, a 2D platformer with tower defense and endless waves. This repo only holds the downloads; the game's code lives elsewhere.

## Playing

Download `EmberwatchLauncher.exe` from the [latest release](../../releases/latest) and put it anywhere, like your desktop. Each time you open it, it checks this repo for a newer build, downloads it if there is one, and starts the game. With no internet it starts the last build it downloaded.

Windows may warn that the app is unrecognized the first time, because it isn't code-signed. Click **More info**, then **Run anyway**.

The launcher keeps its downloads in `%APPDATA%\Emberwatch\Launcher`. Your saves are separate and aren't touched by updates.

## How releases work

Each release is tagged `b<build number>` and holds:

- `manifest.json`: the build number, version, Godot engine version and a SHA-256 for each file.
- `Emberwatch-b<N>.pck`: the game itself. The launcher checks its SHA-256 before using it.
- `EmberwatchRuntime-<engine>.exe`: only when a build needs a different Godot version than the launcher has.
