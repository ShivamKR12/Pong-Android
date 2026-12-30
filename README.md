<p align="center">
  <img src="store_assets/banners/github_banner_1280x480.png" alt="Pong Banner" width="100%"/>
</p>

<h1 align="center">Pong</h1>
<p align="center"><b>Classic Arcade Rallies. Modern Touch Control.</b></p>

<p align="center">
  <a href="https://shivamkr12.itch.io/pong"><img src="https://img.shields.io/badge/Download_on-itch.io-FA5C5C?style=for-the-badge&logo=itchdotio&logoColor=white" alt="itch.io"/></a>
  <a href="https://shivamkr12.itch.io/"><img src="https://img.shields.io/badge/More_Games-shivamkr12.itch.io-222222?style=for-the-badge&logo=itchdotio&logoColor=FA5C5C" alt="More Games"/></a>
  <a href="https://github.com/ShivamKR12/Pong-Android/releases"><img src="https://img.shields.io/github/v/release/ShivamKR12/Pong-Android?style=for-the-badge&label=APK" alt="Latest Release"/></a>
  <img src="https://img.shields.io/badge/Built_with-pygame--ce_2.5.7-4B8BBE?style=for-the-badge&logo=python&logoColor=white" alt="pygame-ce"/>
</p>

**Available Platforms:** Android, Desktop (Windows / Linux / macOS) & Web (HTML5)

> **Unsigned Desktop Build Notice:** Desktop builds are unsigned — Windows/macOS/Linux may warn before launching. Choose **More info → Run anyway**, or inspect the source code on GitHub.

## Gameplay Preview

<p align="center">
  <img src="store_assets/gifs/gameplay.gif" alt="Pong Gameplay GIF" width="520"/>
</p>

## Screenshots

<table><tr><td align="center"><img src="store_assets/screenshots/01_menu.png" width="220" alt="Menu"/><br/><sub>Menu</sub></td><td align="center"><img src="store_assets/screenshots/02_settings.png" width="220" alt="Settings"/><br/><sub>Settings</sub></td><td align="center"><img src="store_assets/screenshots/03_gameplay_1.png" width="220" alt="Gameplay 1"/><br/><sub>Gameplay 1</sub></td><td align="center"><img src="store_assets/screenshots/04_gameplay_2.png" width="220" alt="Gameplay 2"/><br/><sub>Gameplay 2</sub></td></tr></table>

## Features

- Locked landscape **VS AI** (Easy/Normal/Hard) & local 2-player **PVP** multi-touch controls
- Gold-standard 3D elevated tactile buttons with glossy top sheen (`v2.1.0`) and click SFX
- Looping retro synth `bgm.ogg` (`v2.1.0`) synced to Android AudioManager ducking + cached pause overlay
- Customizable Win Score & Game Scale saved persistently

## Controls

Drag your paddle vertically on your side of the screen. Press **Back** to pause or return cleanly through menus.

## Build from Source

Built automatically via GitHub Actions with **Buildozer + custom `pygame-ce 2.5.7` recipe + 2-tier caching** (~2–3 min per cached push).

```bash
pip install buildozer
buildozer -v android debug
```

## Version Control & Contributing

- [`VERSIONING.md`](VERSIONING.md) — complete SemVer, branching, commit, secret hygiene, and release rules
- [`CONTRIBUTING.md`](CONTRIBUTING.md) — pull request & local verification workflow
- [`CHANGELOG.md`](CHANGELOG.md) — release history (`v2.1.0`, `v2.0.0`, `v1.0.0`)

## More Games & Source

- Play all games: [shivamkr12.itch.io](https://shivamkr12.itch.io/)
- This game on itch.io: [https://shivamkr12.itch.io/pong](https://shivamkr12.itch.io/pong)
- GitHub repository: [https://github.com/ShivamKR12/Pong-Android](https://github.com/ShivamKR12/Pong-Android)
