# Xery Launcher

Ein Launcher für Windows, der alle deine Spiele an einem Ort sammelt. Spiele aus Steam, GOG, Epic, Ubisoft, EA und Xbox kommen in eine Bibliothek, dazu Freunde, verschlüsselter Chat, Musik und Angebote.

**Website:** https://xerydev.github.io/xery-launcher-releases/
**Download:** [Neueste Version](https://github.com/XeryDEV/xery-launcher-releases/releases/latest)

---

## Was der Launcher kann

### Bibliothek
- Import aus Steam, Epic, GOG, Ubisoft, EA und Xbox. Dazu eigene `.exe`-Dateien und ein GOG-Scan.
- Cover, Beschreibung, Entwickler und Genres werden automatisch gefunden.
- Suche, Favoriten, Tags, Sammlungen, Zufallsspiel und „Was soll ich spielen?“.
- Spielzeit, Sitzungen, Backlog mit HowLongToBeat-Zeiten und Jahresrückblick.
- Spiele verschieben, Speicherplatz-Übersicht, Desktop-Verknüpfungen.

### Pro Spiel
- Startoptionen wie bei Steam mit `%command%`, mehrere Startvarianten.
- Eigenschaften: Admin-Start, Kompatibilitätsmodus, DPI, Priorität, Befehle vor und nach dem Spiel.
- Controller-Belegung auf Tastatur und Maus, mit Vorlagen.
- Mod-Profile, Cheat-Engine-Tables und Nexus Mods (Trending, Neu, Aktualisiert).
- Savegame-Backups mit Wiederherstellung und Zeitmaschine. Optional Backup auf GitHub.
- Achievements über Steam und RetroAchievements, mit Seltenheit der Erfolge.
- Spiel-Röntgen, Frametime-Forensik, Config-Git mit Verlauf und Benchmark-Duell.
- Screenshots mit F12, Clips mit Strg+Umschalt+F10.

### Oberfläche
- Standard ist das Mitternacht-Design. Dazu Schwarz-Weiß, Neon, Glas, Terminal, Papier, AMOLED, Sonnenuntergang, Cyber und weitere Themes.
- Eigene Akzentfarben, Schriften, Kachelgröße, Animationen, Hintergründe und Startanimationen.
- Einstellungen in acht Kategorien mit Seitenleiste.
- Big Picture für Fernseher und Controller, Mini-Modus und Tray.
- Widgets, Benachrichtigungs-Center, Hotkey-Leiste im Spiel.
- Deutsch und Englisch.

### Musik
- Eigene MP3s mit Playlists.
- Spotify (mit Premium-Konto) und Windows-Medien-Steuerung.

### Angebote
- Steam- und GOG-Deals, Epic-Gratisspiele, Tiefstpreise und Keyshops.
- Wunschliste mit Preisalarm.

### KI
- Anbieter frei wählbar: Claude, ChatGPT, DeepSeek, Ollama oder jeder kompatible Dienst.
- Eigener Schlüssel nötig. Ohne Schlüssel ist eine Web-KI nutzbar.
- Wissensbasis mit deiner Bibliothek, KI-Tipps bei Problemen, Auto-Fix für Visual C++, DirectX und .NET.

### Freunde und Community (mit Konto)
- Freundesliste mit Live-Status und dem laufenden Spiel. Unsichtbar-Modus möglich.
- Ende-zu-Ende verschlüsselter Chat. Gruppen bis 20 Personen mit eigenem Sprachkanal.
- Listen-Along (eigene Musik gemeinsam hören) und Watch-Party (Videos synchron schauen).
- Mini-Spiele im Chat: Zeichnen & Raten, Quiz, Tic-Tac-Toe, Vier gewinnt.
- Stories (24 Stunden), Umfragen, Wichteln mit Wunschliste, Freizeit-Kalender, Kudos.
- Gruppen-Fotoalbum mit Jahresrückblick.
- Dateien direkt von PC zu PC senden, ohne Größenlimit, solange beide online sind.
- Turniere, Challenges, Screenshot der Woche, Feed mit Likes.
- Cloud-Sync der Bibliothek und Einstellungen zwischen deinen PCs.

### Handy-App
- Xery Mobile für Android: Freunde, Chat, Feed, Angebote, Wunschliste.
- Spiele am PC vom Handy aus starten. Verknüpfung per Code, Installation per QR-Code.

### Stream
- OBS-Overlay mit Spiel, Spielzeit, Musik, Achievements und Sprachkanal.

---

## Installation

1. [Neueste Version](https://github.com/XeryDEV/xery-launcher-releases/releases/latest) öffnen.
2. `Xery-Launcher-Setup-x.y.z.exe` herunterladen. Alternativ die ZIP-Datei nehmen, falls der Download hängt.
3. Installer starten. Er richtet Startmenü, optional Autostart und die Deinstallation ein.
4. Beim ersten Start stellt der Launcher das Design und die Sprache ein. Alles lässt sich später ändern.

**Windows-Warnung:** Die Installer sind aktuell **nicht signiert**. Windows zeigt deshalb beim Start „Windows hat den PC geschützt“. Klick auf „Weitere Informationen“ und dann „Trotzdem ausführen“. Prüfe vorher die SHA-256-Prüfsumme aus dem Release.

## Voraussetzungen

- Windows 10 oder 11, 64 Bit.
- Für Konto und Freunde eine Internetverbindung.
- Für manche Funktionen zusätzlich: Steam-Web-API-Key (Achievement-Quoten), eigener KI-Schlüssel, Spotify-Premium für Wiedergabesteuerung.

## Updates

Der Launcher prüft beim Start auf neue Versionen und zeigt sie an. Die Installation läuft über das Setup. Jede Version wird mit einer SHA-256-Prüfsumme geprüft, bevor sie installiert wird.

## Konto und Datenschutz

- Ohne Konto funktioniert die Bibliothek mit allen lokalen Funktionen.
- Mit Konto liegen Freundesliste, Profil und Nachrichten auf dem Server. Nachrichten sind Ende-zu-Ende verschlüsselt, der Betreiber kann sie nicht lesen.
- Bibliothek, Spielzeiten, Einstellungen und Savegame-Backups bleiben auf deinem PC unter `%APPDATA%\xery-launcher`.
- API-Schlüssel werden verschlüsselt mit Windows-DPAPI gespeichert.
- Daten exportieren und Konto löschen geht unter Einstellungen → Daten & Sicherheit.
- Ausführliche Datenschutzerklärung: https://xerydev.github.io/xery-launcher-releases/datenschutz.html

## Bekannte Grenzen

- Achievements gibt es nur für Steam und RetroAchievements. GOG Galaxy, Switch, Xbox 360 und PS3 haben keine offene Schnittstelle.
- Spotify-Wiedergabe braucht Premium. Web-Dienste wie Spotify im Browser lassen sich nicht einbetten.
- Listen-Along teilt nur eigene Musik.
- Umfragen und Stories sind nicht Ende-zu-Ende verschlüsselt, der Server zählt die Stimmen.
- YouTube-Videos in der Watch-Party lassen sich manchmal nicht einbetten. Dann hilft „Ganze Seite laden“.
- Die Installer sind aktuell nicht signiert.

## Fragen und Probleme

- Fehler oder Wünsche: über die Issues dieses Repos.
- Häufige Fragen: https://xerydev.github.io/xery-launcher-releases/faq.html

## Impressum

[Name, Anschrift und Kontakt fehlen noch.]
