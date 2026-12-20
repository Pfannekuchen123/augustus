# Augustus (Caesar III) WebAssembly port optimized for iPad & Safari ![](res/julius_48.png)

This is a private, non-commercial fork of **[Augustus](https://github.com/Keriew/augustus)** by [Keriew](https://github.com/Keriew) (the open-source engine for *Caesar III*), adapted to run as a **WebAssembly app directly in the browser** and optimized for use on iPad and Safari. The web wrapper, iPad-specific adjustments, and GitHub Pages deployment workflow were created with the assistance of AI.

## Important Notice
This repository does **not contain any copyrighted *Caesar III* game files**. All data is processed exclusively locally in the device's browser and is never uploaded. For desktop and console builds (Windows, Linux, macOS, Switch, PS Vita, Android), please visit the [original Augustus repository](https://github.com/Keriew/augustus).

## What This Version Offers
- **Play Directly in the Browser:** Run the full game in Safari without having to download or install a native app from an app store.
- **Browser & iPad Optimization:** Hosted via GitHub Pages with an adjusted fullscreen layout (`safe-area-inset-*`) so the iPad status bar does not cover the game's menu bar.
- **Local Storage (`IndexedDB`):** Game files and savegames are stored persistently inside the browser and remain available after restarts.
- **Local ZIP Importer:** Extracts your *Caesar III* assets directly in the browser and automatically skips `.smk` video files during unpacking to save storage and memory.
- **Virtual Keyboard (`⌨`):** A discreet button in the bottom-left corner opens the iPad on-screen keyboard and forwards inputs (e.g., when naming savegames) directly to the game.
- **Full Augustus Gameplay:** Includes all core enhancements of the original Augustus engine, such as roadblocks, market special orders, a global labour pool, partial warehouse storage, and zoom controls.

## Setup on iPad
1. Open [the app] via this link (https://pfannekuchen123.github.io/augustus/) in **Safari**.
2. Tap the **Share icon** → **Add to Home Screen**.
3. Launch the app using the new icon on your Home Screen.
4. Select and import your own zipped *Caesar III* installation (`.zip`). Afterward, the ZIP file is no longer needed on the iPad and can be deleted.

> **Tip:** Even though the importer automatically skips `.smk` video files during extraction, remove the video folder (e.g., `smk`) before zipping your installation. Otherwise, the `.zip` file may be too large for the browser's memory on iPad.

