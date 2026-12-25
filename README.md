# Starlight Leap｜星光跳躍

**Starlight Leap** is a browser-first 2D action platformer with Metroidvania-style exploration. The game is published as a single self-contained HTML page for GitHub Pages.

## Play

Once GitHub Pages is enabled for this repository, play here:

**https://kyle20130422-hash.github.io/Starlight-Leap/**

The game entry point is `index.html` at the repository root.

## Run locally

1. Download `index.html`.
2. Open it with a modern browser such as Chrome or Edge.
3. No installation, external libraries, or separate asset downloads are required.

## Controls

The default controls can be changed from the in-game **Settings** menu. The default keyboard controls include:

| Action | Default input |
|---|---|
| Move | A / D or arrow keys |
| Jump | Space / W |
| Attack | J / X |
| Weapon skill | V |
| Star Arc | C |
| Dash | K / L |
| Switch weapon | Q |
| Interact | E |
| World map | M |
| Pause | P / Esc |

Gamepad input is also supported in compatible browsers. Connect the controller before playing, then use the in-game settings to configure available controls.

## Save data

- Progress and preferences are stored in the current browser's local storage.
- Browser storage is scoped to the site origin and browser profile.
- Use the in-game **Save Management** options to export a JSON backup or import a backup.
- Keep an exported backup before clearing browser data or moving to another browser/device.

## Project notes

- Browser version only. This repository does not maintain a Windows/EXE build.
- The game is currently distributed as one HTML file with embedded CSS, JavaScript, Canvas rendering, and embedded resources.
- There are no external runtime dependencies.
- GitHub Pages serves the same `index.html` used for local browser testing.

## Enable GitHub Pages

For the first deployment:

1. Open this repository's **Settings**.
2. Select **Pages** under **Code and automation**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch **main** and folder **/(root)**, then save.
5. Wait for GitHub Pages to finish its first deployment; the Play URL above will then become available.

## Current version

**v1.6 — Browser Release Preparation**

See [CHANGELOG.md](CHANGELOG.md) for the version history.
