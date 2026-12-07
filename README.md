<p align="center">
  <img src="docs/images/banner.png" alt="Stillframe" width="100%">
</p>

<p align="center">
  <a href="https://stillframeengine.pages.dev">Website</a> &nbsp;|&nbsp;
  <a href="../../releases">Download</a> &nbsp;|&nbsp;
  <a href="GUIDE.txt">Guide</a> &nbsp;|&nbsp;
  <a href="../../issues">Report a bug</a>
</p>

<p align="center">
  <a href="../../releases"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fstillframeengine.pages.dev%2Fapi%2Frelease&query=%24.tag&label=version&color=000000&labelColor=1b1b1b&style=flat-square" alt="Latest version"></a>
  <img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-000000?labelColor=1b1b1b&style=flat-square" alt="Windows 10 | 11">
</p>

Stillframe is a 2D game engine and editor for story-driven games: exploration, dialogue, horror, mystery, visual novels and small RPGs. You build maps, place events and write dialogue in the editor, then export a standalone Windows game or a single HTML file.

Logic can be built three ways, and they can be mixed in one project: event commands picked from lists, Stillscript (a plain-text story language), or JavaScript.

![The map editor](docs/images/map-editor.png)

> [!NOTE]
> **Use your own art.** The screenshots show the starter demo, built with the default tiles, characters and portraits that come with Stillframe so you have something to learn with. Your game doesn't have to look like this: import your own tilesets (any tile size from 8 to 256 px), character sheets, portraits, backgrounds, UI images, music and sound effects.

## Status

Stillframe is in **beta** (beta-1.0.1). The current version is shown in the badge at the top and on the [Releases](../../releases) page. The project format and the scripting API are settled: updates during the beta fix bugs and add things, but don't change what your scripts and project files mean. Projects from older alpha versions are upgraded automatically when you open them. Back up your projects before updating, and please [report bugs](../../issues): finding them is what the beta is for.

When a newer version is out, the editor asks whether to install it, then downloads it, checks it, installs it and reopens by itself (from beta-1.0.1 on; Help > Check for Updates checks by hand).

## Download

The installer for the newest version is at the top of the [Releases](../../releases) page, and you can also get it from the [website](https://stillframeengine.pages.dev).

The installer is not code-signed yet, so Windows SmartScreen may warn you the first time you run it. Choose *More info*, then *Run anyway*.

**Requirements:** Windows 10 or 11 (64-bit), about 400 MB of disk space.

## Features

**Editor**
- Your own art and audio: tilesets with any tile size, character sheets, portraits, backgrounds, UI images, music and sounds. The bundled tiles and characters are only defaults for the demo.
- Tile map editor with user-defined layers. Each layer has a Z order, visibility, opacity and blend mode.
- Several tilesets per map, plus single-image tiles: import one texture and paint with it next to your tilesets.
- Sprite sheet slicer: cut a sheet of UI elements, icons or tiles into separate images, automatically or on a grid, then adjust each slice by hand.
- Collision painting, parallax backgrounds, map lighting, weather and screen filters.
- Events with multiple pages, conditions and triggers (action button, touch, autorun, parallel).
- Scene editor for title screens, cutscenes, menus and HUDs, built from images, text, buttons, panels, bars, sliders, toggles and text fields. Multi-select, smart snapping with guides, align and distribute.
- Detailed UI styling: hover and press transitions, gradients, per-state colours and images, icons, 9-slice panels, per-corner radius, tooltips and custom cursors.
- Custom fonts: import TTF, OTF, WOFF or WOFF2 files and pick them from a font list. Exported games include them.
- Scene hierarchy: objects with children, frames with clipping, and list, grid, padding and aspect-ratio layouts.
- Prefabs for events and scene objects: place copies, apply changes to all of them, or revert one.
- Particle effects with a live preview, audio channels with pitch, pan and crossfades, autotiles and animated tiles.
- Translations: add languages, translate every visible text in one table, import and export CSV.
- Toolbox of opt-in ready-made pieces (player movement, pause menu, save screens, gamepad and touch controls, title screen, starter art). Save your own pieces as Toolbox assets and reuse them.
- Find in Project (Ctrl+Shift+F) and Find Usages.
- Database for characters, portraits, items, switches, variables and data tables.
- Code editors with autocomplete, signatures and inline documentation.
- Playtesting inside the editor, with pause, frame step, speed control and a live variable inspector.
- Safe saving with automatic backups and unsaved-change recovery. Projects are folders, with assets stored as normal files.

**Runtime**
- Message windows with speaker names, portrait expressions, text codes, choices and text input, each with its own look settings.
- No hidden built-in behaviour: player movement, the camera, the pause menu and the save screens are scripts in your project, added from the Toolbox, that you can change or replace.
- Grid or free movement, 4 or 8 directions, click-to-move, and input actions that scripts can press, so any controller or touch scheme can be added.
- All system text can be replaced, for translations or a different tone.
- A JavaScript API (`sf`) with hooks, signals, an immediate-mode UI and access to game state.

**Export**
- A Windows game folder with its own `.exe`, icon and `config.ini`. Players don't have to install anything.
- A single self-contained `.html` file, suitable for itch.io and other web hosts.

<table>
  <tr>
    <td><img src="docs/images/event-editor.png" alt="Event editor"></td>
    <td><img src="docs/images/game.png" alt="Playtest"></td>
  </tr>
  <tr>
    <td align="center"><sub>Event editor</sub></td>
    <td align="center"><sub>Playtesting inside the editor</sub></td>
  </tr>
  <tr>
    <td><img src="docs/images/scene-editor.png" alt="Scene editor"></td>
    <td><img src="docs/images/autocomplete.png" alt="Script editor"></td>
  </tr>
  <tr>
    <td align="center"><sub>Scene editor</sub></td>
    <td align="center"><sub>Script editor with autocomplete</sub></td>
  </tr>
</table>

## Getting started

1. Install Stillframe and open it.
2. Create a project with **File > New Project** and choose the *Starter Demo* template.
3. Press **F5** to play it.
4. Open **Help > Tutorials** for guided lessons at three levels (Beginner, Intermediate, Advanced).

The complete manual is in [GUIDE.txt](GUIDE.txt). It is also installed next to Stillframe and available under **Help > Full Guide**. It covers every command, Stillscript and JavaScript from the beginning, assuming no prior experience.

## Examples

Stillscript:

```
# The kitchen
fade in 1s
Mia (sad, right): I don't like this house.
sanity -= random(1, 3)
if sanity < 3 and not has("Old Key")
  Theo (angry): Pull yourself together.
else
  choice
    - Open the door
      give "Old Key"
      transfer Basement 5 3 up
    - Leave
      exit
```

JavaScript:

```js
await sf.say("Hero:sad", "I don't like this house.");
const pick = await sf.choice(["Open the door", "Leave"]);
if (pick === 0) {
  sf.switch("doorOpened", true);
  await sf.transfer("Basement", 5, 3, "down");
}

// A health bar drawn every frame
sf.on("drawUI", () => {
  sf.ui.bar(16, 16, 160, 12, sf.var("hp"), 100);
});
```

## Exported games

```
MyGame/
  MyGame.exe
  config.ini              resolution, fullscreen, volume, text speed
  MadeWithStillframe.txt
  MyGame_Data/
    game.json             maps, events, scenes and settings
    Assets/               images and audio
    Scripts/
    Runtime/
  Saves/
  Logs/
```

Every exported game opens with a short *Made with Stillframe* screen. You can add your own studio or publisher screens after it in Game Settings.

## Reporting bugs

Open an [issue](../../issues). Include the Stillframe version (in **Help > About Stillframe**), the steps to reproduce the bug, and any error shown in the **Output** panel.

## License

Stillframe is free to use, including for commercial games, and you own the games you make with it. The engine and editor are proprietary software: you may not redistribute, modify or reverse engineer them, or remove the *Made with Stillframe* screen from exported games. The full terms are in [LICENSE.txt](LICENSE.txt).

Copyright © 2026 Stillframe. All rights reserved.
