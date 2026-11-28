# Game Night – Desktop-App

Hier liegen nur die fertigen Installer der Game-Night-App (Jeopardy, Arena & Co.).

## Installieren

**Variante 1 – Link:** [GameNight-Setup.exe herunterladen](https://github.com/thomdown7/game-night-releases/releases/latest/download/GameNight-Setup.exe) und doppelklicken.
Windows zeigt evtl. „Der Computer wurde durch Windows geschützt“ → **Weitere Informationen** → **Trotzdem ausführen** (die App ist nicht kostenpflichtig signiert).

**Variante 2 – ein Befehl** (Windows-Taste → „PowerShell“ öffnen → einfügen → Enter):

```powershell
irm https://github.com/thomdown7/game-night-releases/releases/latest/download/GameNight-Setup.exe -OutFile $env:TEMP\GameNight-Setup.exe; & $env:TEMP\GameNight-Setup.exe
```

Die App installiert sich ohne Admin-Rechte, legt eine Verknüpfung auf dem Desktop an und startet.

## Updates

Kommen automatisch: Die App prüft beim Start (und alle 30 Minuten) hier auf neue Versionen, lädt sie herunter und fragt, ob sie neu starten soll.

## Bedienung

| Taste | Funktion |
|---|---|
| F10 | Einstellungen (Anzeige, Auflösung, Monitor, Grafik, Lautstärke, Server) |
| F11 / Alt+Enter | Vollbild an/aus |
| Strg + / − / 0 | UI größer / kleiner / Standard |
| F5 | Neu laden |
