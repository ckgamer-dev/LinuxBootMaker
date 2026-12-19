# LinuxBootMaker
Minimalistische Windows-App (.NET 8, WPF), um jede 64-Bit-UEFI-Linux-ISO ohne USB-Stick sicher als Dual-Boot neben Windows 10/11 einzurichten.
# LinuxBootMaker

> ⚠️ **BETA – Nutzung auf eigene Gefahr.**
> Dieses Tool ändert Festplatten-Partitionen und Boot-Einträge. Fehler können zu Datenverlust
> oder einem nicht mehr startenden Windows führen. Erstelle vor jeder Nutzung ein vollständiges Backup.

Ein Windows-Tool, das eine Linux-ISO (z. B. Ubuntu) ohne USB-Stick neben Windows installiert
und im Windows-Boot-Manager als Startoption anbietet.

## Funktionen (geplant)

- ISO-Auswahl oder Download einer Ubuntu-Version mit SHA256-Prüfung
- Prüfung von UEFI/Legacy, Secure Boot und BitLocker vor jeder Änderung
- Verkleinerung der Windows-Partition für Linux
- Installation von GRUB2 und Eintrag im Windows-Boot-Manager
- Rückgängig-Funktion zum Entfernen von Linux
- Dry-Run-Modus: zeigt alle geplanten Befehle, ohne sie auszuführen
- Log-Datei unter `%ProgramData%\LinuxBootMaker\log.txt`

## Voraussetzungen

- Windows 10 oder 11, 64 Bit, UEFI-Boot
- Administratorrechte
- Mindestens 25 GB freier Speicher
- Eine geprüfte Linux-ISO (oder Internetverbindung für den Download)

## Vor der Nutzung

1. **Backup** wichtiger Daten erstellen (extern oder Cloud).
2. **BitLocker-Recovery-Key** notieren, falls BitLocker aktiv ist.
3. **Systemwiederherstellungspunkt** erstellen.
4. Das Tool **zuerst in einer virtuellen Maschine** testen (Hyper-V oder VirtualBox, UEFI aktiviert, Windows 11 als Gast).
5. Auf dem echten PC erst nach erfolgreichem VM-Test und zunächst im **Dry-Run-Modus** starten.

## Haftungsausschluss

Die Software wird ohne jegliche Gewährleistung bereitgestellt. Die Nutzung erfolgt auf eigene Gefahr.
Die Autoren haften nicht für Datenverlust, Schäden an Hardware, Software oder Betriebssystem,
nicht startfähige Systeme oder sonstige Folgeschäden. Siehe auch die Lizenz.

## Installation (Entwicklung)

```bash
git clone https://github.com/DEIN-NAME/LinuxBootMaker.git
```

Projekt in Visual Studio 2022 oder Antigravity öffnen, Build mit .NET 8 SDK,
danach die erzeugte `.exe` per Rechtsklick → **Als Administrator ausführen** starten.

## Lizenz

MIT License, siehe [LICENSE](LICENSE).

## Status

🚧 Beta / in Entwicklung. Open-Source-Teile folgen.
