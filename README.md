# LaZerLive

Windows-Anwendung für lokale IP-Kameras auf bis zu drei Bildschirmen mit frei belegbaren Rastern und Ansichten. Bisheriger Name: SpielfeldTV.

## Version 0.8.3

Gesammeltes Update mit neuer Verwaltung, App-Symbol und Wiedergabediagnose:

- Klare Navigation links, getrennte Bereiche für Kameras, Ansichten, Bildschirme sowie Übertragung und Updates.
- Rotes App-Symbol mit „LaZer“ oben und „Live“ darunter; automatische Anordnung der Kopfzeile.
- Unter **Bildschirme → Wiedergabe & Diagnose → Kamerazustand / Live-Diagnose**: FPS, Datenrate, Zeit seit dem letzten neuen Anzeigebild und Wiederverbindungszähler pro geöffnetem Kameraplatz.
- XM-Eingangs-FPS zählen empfangene Bilder; RTSP-Eingangs-FPS zählen decodierte Bilder. Anzeige-FPS werden getrennt gemessen.
- Nach fünf Sekunden ohne Fortschritt erscheint ein Verbindungshinweis, nach 15 Sekunden wird nur die betroffene Kamera neu verbunden. Das Starten ohne erstes Bild behält 45 Sekunden Toleranz.
- Leere, nicht zugewiesene Kameraplätze behalten ihre grüne Fläche mit dezentem Bunker-73-Logo. Zugewiesene Offline-Kameras erhalten kein Logo.

Die Stillstandserkennung prüft den Fortschritt der Wiedergabe, nicht den Bildinhalt. Wenn die Kamera neue Frames eines unveränderten Motivs liefert, wird das nicht als Transportstillstand gewertet. Diagnosezähler gelten seit Öffnen der jeweiligen Kachel und beginnen bei einem Tabwechsel neu.

## Installation und Updates

**Vorhandene Installation:** Im bisherigen Update-Center nach Updates suchen oder `SpielfeldTV-Update-0.8.3.exe` herunterladen. Ein einziges Update genügt; Zwischenversionen sind nicht erforderlich. Anwendung und ältere Updatefenster vor der Installation schließen.

**Neuer PC:** `SpielfeldTV-Setup-0.8.3.exe` enthält die VLC-Laufzeit. Kein ZIP-Entpacken erforderlich.

Kameraeinstellungen bleiben erhalten. Repository, technische Dateinamen und Konfigurationspfad bleiben für die Kompatibilität zum bisherigen Update-Center bestehen. Die Anwendung und neue Desktopverknüpfungen heißen LaZerLive.

## Kameras und Fernseher

- Kameras per ONVIF suchen; XM/DVR-IP- und RTSP-Wiedergabe.
- Raster bis 5 × 5 mit frei zugewiesenen Kameras, mehreren Ansichten und bis zu drei Bildschirmen.
- Große mittige Spielfeldüberschrift je Bildschirm, Kameranamen unter den Bildern.
- Windows-Monitornamen, Startansicht und optionaler Windows-Autostart.
- Verschlüsselter Konfigurationsexport/-import mit Kameranamen, Zugangsdaten, Ansichten und Bildschirmüberschriften.

Unter **Übertragen** lässt sich die Konfiguration exportieren und am Hallen-PC importieren. Dort die Monitore neu zuordnen. Das Exportpasswort wird separat benötigt; vor dem Import wird die bisherige lokale Konfiguration gesichert.

## TV-Bedienung

- Doppelklick: Einzelbild / Raster.
- Rechtsklick: Ansichten, Vollbild oder schließen.
- Bild auf / Bild ab oder Strg+Tab: Ansicht wechseln.
- F11: Vollbild / Fenster. Esc: zurück oder schließen.

## Bauen und Prüfen

`./Build.ps1` erstellt Anwendung und Update-Installer. `./Build.ps1 -FullSetup` verwendet die offizielle VLC-3.0.24-Laufzeit mit SHA-256-Prüfung. Der manuelle GitHub-Workflow liefert Build-Artefakte und hat keine Schreibrechte; Releases werden separat veröffentlicht.

Lokal geprüft: Konfigurationsexport/-import, Protokoll- und UI-Regressionen, Kopfzeile mit größerer Schrift, FPS-/Datenratenmessung und Wiederverbindung mit einem lokalen H.264-Teststream. Reale Leistung hängt von Kamera, Netzwerk und PC ab; Hallenbetrieb vor Ort prüfen.

## Datenschutz und Lizenzen

Keine echten Kameradaten, Passwörter, Konfigurationsexporte oder Aufnahmen in dieses öffentliche Repository laden. Konfigurationen bleiben unter `%LOCALAPPDATA%\SpielfeldTV\settings.dat` für das Windows-Konto geschützt gespeichert. Das Update-Center überträgt keine Kamerakonfiguration. Die Software zeichnet nicht auf.

Quellcode: MIT. Logo-Rechte: siehe BRANDING.txt. VLC unter seinen eigenen Lizenzbedingungen; Lizenztexte und Plugins sind im Komplett-Setup enthalten.
