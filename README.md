# Augustus (Caesar III) WebAssembly port optimized for iPad & Safari ![](res/julius_48.png)

This is a private, non-commercial fork of **[Augustus](https://github.com/Keriew/augustus)** by [Keriew](https://github.com/Keriew) (the open-source engine for *Caesar III*), adapted to run as a **WebAssembly app directly in the browser** and optimized for use on iPad and Safari. The web wrapper, iPad-specific adjustments, and GitHub Pages deployment workflow were created with the assistance of AI.

## What This Version Offers
* **Browser & iPad Optimization:** Hosted via GitHub Pages with an adjusted fullscreen layout (`safe-area-inset-*`) so the iPad status bar does not cover the game's menu bar.
* **Local Storage (`IndexedDB`):** Game files and savegames are stored persistently inside the browser and remain available after restarts.
* **Virtual Keyboard (`⌨`):** A discreet button in the bottom-left corner opens the iPad on-screen keyboard and forwards inputs (e.g., when naming savegames) directly to the game.
* **Audio Reactivation:** Paused audio automatically resumes on iPadOS after switching back from another app.
* **Custom Home Screen Icon:** Supports `apple-touch-icon` and `manifest.json` (`icon.png`).

## Setup on iPad
1. Open (https://pfannekuchen123.github.io/augustus/) in **Safari**.
2. Tap the **Share icon** → **Add to Home Screen**.
3. Launch the app using the new icon on your Home Screen.
4. Select and import your own zipped *Caesar III* installation (`.zip`). Afterward, the ZIP file is no longer needed on the iPad and can be deleted.

> **Tip:** Even though the importer automatically skips `.smk` video files during extraction, remove the video folder (e.g., `smk`) before zipping your installation. Otherwise, the `.zip` file may be too large for the browser's memory on iPad.

## Important Notice
This repository does **not contain any copyrighted *Caesar III* game files**. All data is processed exclusively locally in the device's browser and is never uploaded. For desktop and console builds (Windows, Linux, macOS, Switch, PS Vita, Android), please visit the [original Augustus repository](https://github.com/Keriew/augustus).

---

# About Augustus (Original Project)

**💬 Join the Augustus Community - players, mapmakers, and developers**  
[![Discord](https://img.shields.io/badge/Discord-TheZakhcolytes-5865F2?logo=discord&logoColor=white)](https://discord.gg/GamerZakh)  
kindly hosted by GamerZakh.

**📜 Share Maps, Campaigns and Scenarios**  
[![AugustusScernarios](https://augustus.josecadete.net/badge/c3-heaven.svg)](https://caesar3.heavengames.com/downloads/lister.php?&category=augustus_scen&start=0&s=dls&o=d)  
Download Julius and Augustus scenarios, create your own and share with others!

Augustus is a fork of the Julius project that intends to incorporate gameplay changes.

The aim of this project is to provide enhanced, customizable gameplay to Caesar 3 using project Julius UI enhancements.

Augustus is able to load Caesar 3 and Julius saves, however saves made with Augustus **will not work** outside Augustus.

Gameplay enhancements include:
- Roadblocks
- Market special orders
- Global labour pool
- Partial warehouse storage
- Increased game limits
- Zoom controls
- And more!

Because of gameplay changes and additions, save files from Augustus are NOT compatible with Caesar 3 or Julius. Augustus is able to load Caesar 3 save files, but not the other way around. If you want vanilla experience with visual and UI improvements, or want to use save files in base Caesar 3, check [Julius](https://github.com/bvschaik/julius).

Augustus, like Julius, requires the original assets (graphics, sounds, etc) from Caesar 3 to run. Augustus optionally [supports the high-quality MP3 files](https://github.com/bvschaik/julius/wiki/MP3-Support) once provided on the Sierra website.

Your Caesar 3 installation must be patched to 1.0.1.0 to use Augustus. If Augustus tells you that you are missing it, you can [download the update here](https://github.com/bvschaik/julius/wiki/Patches).

[![](doc/main-image.png)](https://github.com/user-attachments/assets/5027579d-4277-4b1f-9eca-297a04cb1c79)

## Manual

Augustus changes are explained in detail in the comprehensive manual. Below you can find the links to the manual in a few language versions.

| Language | Manual |
|----------|--------|
|English   |[Download](https://github.com/Keriew/augustus/raw/master/res/manual/augustus_manual_en_4_0.pdf)|
|Chinese   |[Download](https://github.com/Keriew/augustus/raw/master/res/translated_manuals/augustus_manual_chinese_3.0.pdf)|
|French   |[Download](https://github.com/Keriew/augustus/raw/master/res/translated_manuals/augustus_manual_fr_4_0.pdf)|
|Polish   |[Download](https://github.com/Keriew/augustus/raw/master/res/translated_manuals/augustus_manual_polish_3.0.pdf)|
|Russian   |[Download](https://github.com/Keriew/augustus/raw/master/res/translated_manuals/augustus_manual_russian_3.0.pdf)|

## Bugs

See the list of [Bugs & idiosyncrasies](https://github.com/bvschaik/julius/wiki/Caesar-3-bugs) to find out more about some known bugs.
