# Changelog

## v0.4.10-beta - 2027-01-01

This update brings Track Menu directly into the GTA VI vehicle radio system, delivering a more immersive and seamless experience when listening to your own music.

### 🌴 Track Menu FM

- Dedicated Track Menu FM station in the game's native radio selector.
- Exclusive Vice City-inspired station artwork.
- Real-time song title and artist information in the radio HUD.
- Full synchronization between Track Menu FM, Multimedia and Track Menu.
- Support for custom artist metadata.
- New default artwork for tracks without album covers.
- Natural passenger reactions to music through the game's radio system.

### 🎵 Smart Radio Synchronization

- Automatic tuning to Track Menu FM on the first drive when the radio is enabled.
- Automatic playback of a random UserTracks song when selecting Track Menu FM with an idle player.
- Selecting another station or turning off the vehicle radio automatically pauses Track Menu playback.
- Returning to Track Menu FM resumes playback without unnecessarily restarting the active song.

### 🎮 Native Multimedia Integration

- Dedicated Square prompt below the radio power control.
- Press Square to open Multimedia and dismiss the radio HUD.
- Added radio tab tracking.
- Redesigned button icons with smoother edges.
- Improved typography, text outlines and alignment to match the original game interface.
- Removed the previous simultaneous button shortcut.

### 🕹️ Updated Controls

Hold D-Pad Left to open the vehicle radio interface, navigate to the Radio tab and press Square.

| Button | Action |
| --- | --- |
| □ Square | Open / Close Multimedia |
| ← Left | Previous Track |
| → Right | Next Track |
| ↑ Up | Increase Volume |
| ↓ Down | Decrease Volume |

Closing Multimedia keeps your music playing.

### ⚙️ Improvements

- Improved synchronization between playback interfaces.
- Improved controller input handling and radio activation/deactivation.
- Improved HUD integration and visual consistency.
- Reduced unnecessary playback interruptions.

### 📦 Updating from Beta 0.4.2

Close GTA VI, back up your files and extract **Track-Menu-0.4.10-Update.zip**. Merge the contents of its GTAVI-MODS directory into `/data/GTAVI-MODS/`. Replace **Track.asi** and copy the **complete Track/fm/** directory. The update includes all seven FM assets, including the station artwork and native Multimedia button graphics. Existing UserTracks, Radio, track.ini and custom artwork are preserved. Updating only Track.asi is no longer sufficient when upgrading from Beta 0.4.2.

For a fresh installation use **Track-Menu-Beta-0.4.10.zip** instead. The complete package also includes the new default cover (default.png); if updating, optionally replace your current default cover with it after backing it up. Refresh the loader catalogue with the game closed. Do not install both ASI copies.

### 📋 Requirements

- Grand Theft Auto VI — offline Story Mode
- PlayStation 5
- VIModLoader Beta 0.36.2

### 🎶 Your Music. Your Radio. Your Vice City.

Experience your personal music library as part of the GTA VI radio system.

---

Created by **PedroModz (yDarkJS)**. Compiled mod only; source code remains private.


## v0.4.2-beta - 2026-12-31

- Interactive digital car radio with real-time track details, cover art, playback controls and customizable minimization.
- Independent music from nearby NPC vehicles, spatial audio, varied sources and random playback positions.
- Dedicated Radio library, manual scanning, and independent navigation.
- Session-based vehicle music memory for up to eight vehicles; local track takeover and smooth volume transitions.
- Updated translations, contextual settings and dedicated panel inputs.
- Added eight panel textures and updated UserTracks and Radio guides.
- See the [full release notes](https://github.com/yDarkJS/Track-Menu/releases/tag/v0.4.2-beta) for update instructions and limitations.

## v0.3.2-beta - 2026-12-31

- Added English, Spanish and Brazilian Portuguese, automatic language detection, manual override, saved preferences and English fallback.
- Added per-track artist editing using Triangle and a virtual keyboard with accents, numbers and symbols; saved names and restore-original option leave audio files untouched.
- Blocked Triangle in game while the menu is open; Square protection preserved.
- Added contextual Edit footer and translated labels/notifications; updated version indicator.
- Updating from Beta 0.3.1: replace only Track.asi to preserve existing settings and music.
- Known limitations: some regional language codes may need manual selection; renaming or moving music may require reapplying artist information.

## v0.3.1-beta — 2026-12-31

- First public binary-only pre-release.
- Reserves Square for play/pause while the Track menu is open.
- Includes the music player, immersive and external audio, subwoofer presets, experimental NPC reactions, mixer, visual customization and separate shortcuts from preceding development builds.
- Includes GUIDE.txt and LEIA-ME.txt.

No source code is distributed. PedroModz tested every feature of Beta 0.3.1 end to end on real PS5 hardware in the reference environment. Compatibility with other environments is not guaranteed.
