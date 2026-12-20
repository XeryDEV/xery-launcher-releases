# Xery Launcher

A Windows launcher that brings all your games into one library. Games from Steam, GOG, Epic, Ubisoft, EA and Xbox end up in one place, along with friends, an end-to-end encrypted chat, music and deals.

**Website:** https://xerydev.github.io/xery-launcher-releases/
**Download:** [Latest release](https://github.com/XeryDEV/xery-launcher-releases/releases/latest)

German version: [README.de.md](README.de.md)

---

## Features

### Library
- Import from Steam, Epic, GOG, Ubisoft, EA and Xbox, plus your own `.exe` files and a GOG scan.
- Covers, descriptions, developers and genres are found automatically.
- Search, favorites, tags, collections, random game and "What should I play?".
- Playtime, sessions, a backlog with HowLongToBeat times and a year-end recap.
- Move games, storage overview, desktop shortcuts.

### Per game
- Launch options like Steam with `%command%`, several launch variants.
- Properties: run as admin, compatibility mode, DPI, priority, commands before and after the game.
- Controller mapping to keyboard and mouse, with presets.
- Mod profiles, Cheat Engine tables and Nexus Mods (trending, new, updated).
- Savegame backups with restore and a time machine. Optional backup to GitHub.
- Achievements via Steam and RetroAchievements, with rarity.
- Game X-ray, frametime forensics, config git with history and a benchmark duel.
- Screenshots with F12, clips with Ctrl+Shift+F10.

### Interface
- The default theme is Midnight. Also available: black and white, neon, glass, terminal, paper, AMOLED, sunset, cyber and more.
- Custom accent colors, fonts, tile size, animations, backgrounds and start animations.
- Settings sorted into eight categories with a side menu.
- Big Picture mode for TV and controller, mini mode and tray.
- Widgets, notification center, hotkey bar in games.
- German and English.

### Music
- Your own MP3s with playlists.
- Spotify (Premium needed for playback control) and Windows media control.

### Deals
- Steam and GOG sales, Epic free games, lowest prices and key shops.
- Wishlist with price alerts.

### AI
- Choose your provider: Claude, ChatGPT, DeepSeek, Ollama or any compatible service.
- Needs your own key. A web AI is available without a key.
- Knowledge base built from your library, AI tips for problems, auto-fix for Visual C++, DirectX and .NET.

### Friends and community (account needed)
- Friends list with live status and the game you are playing. Invisible mode available.
- End-to-end encrypted chat. Groups up to 20 people with their own voice channel.
- Listen-along (listen to your own music together) and watch party (watch videos in sync).
- Mini-games in chat: Draw & Guess, quiz, tic-tac-toe, connect four.
- Stories (24 hours), polls, secret santa with wish lists, free-time calendar, kudos.
- Group photo album with a year-end recap.
- Send files directly from PC to PC, no size limit, as long as both are online.
- Tournaments, challenges, screenshot of the week, feed with likes.
- Cloud sync of library and settings between your PCs.

### Mobile app
- Xery Mobile for Android: friends, chat, feed, deals, wish list.
- Start games on your PC from your phone. Link with a code, install with a QR code.

### Streaming
- OBS overlay with game, playtime, music, achievements and voice channel.

---

## Installation

1. Open the [latest release](https://github.com/XeryDEV/xery-launcher-releases/releases/latest).
2. Download `Xery-Launcher-Setup-x.y.z.exe`. If the download stalls, use the ZIP file instead.
3. Run the installer. It sets up the Start menu, optional autostart and uninstall.
4. On first start the launcher is in English with the Midnight theme. You can switch to German and change everything later.

**Windows warning:** the installers are currently **not code-signed**. Windows shows "Windows protected your PC" on first start. Click "More info" and then "Run anyway". Check the SHA-256 checksum from the release before you run the file.

## Requirements

- Windows 10 or 11, 64-bit.
- An internet connection for accounts and friends.
- Some features need more: a Steam Web API key (achievement rarity), your own AI key, Spotify Premium for playback control.

## Updates

The launcher checks for new versions on start and shows them. Updates are installed through the setup. Each version is verified with a SHA-256 checksum before it is installed.

## Account and privacy

- Without an account, the library and all local features work.
- With an account, the friends list, profile and messages are stored on the server. Messages are end-to-end encrypted, the operator cannot read them.
- Library, playtime, settings and savegame backups stay on your PC in `%APPDATA%\xery-launcher`.
- API keys are stored encrypted with Windows DPAPI.
- Export your data or delete your account under Settings → Data & security.
- Full privacy policy: https://xerydev.github.io/xery-launcher-releases/privacy.html

## Known limits

- Achievements work only for Steam and RetroAchievements. GOG Galaxy, Switch, Xbox 360 and PS3 do not offer an open interface.
- Spotify playback needs Premium. Browser-based services such as Spotify web cannot be embedded.
- Listen-along shares only your own music.
- Polls and stories are not end-to-end encrypted, the server counts the votes.
- Some YouTube videos cannot be embedded in the watch party. "Load full page" helps then.
- The installers are currently not code-signed.

## Questions and problems

- Bugs and feature requests: use the Issues of this repository.
- Frequently asked questions: https://xerydev.github.io/xery-launcher-releases/faq.html

## Imprint

[Name, address and contact are still missing.]
