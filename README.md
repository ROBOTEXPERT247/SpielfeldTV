# LaZerLive

Windows-Anwendung für lokale IP-Kameras auf bis zu drei Bildschirmen mit frei belegbaren Rastern und Ansichten. Bisheriger Name: SpielfeldTV.

## Version 0.8.7 – Modernisierte Oberfläche und randfüllende Kamerabilder

Bestehende Bedienung mit moderneren Farben, Schrift und abgerundeten Elementen. TV-Bilder füllen ihre Kacheln proportional durch mittigen Beschnitt; in den Wiedergabeeinstellungen abschaltbar. Vorhandene Kamera-, Bildschirm- und Sektorzuordnungen bleiben erhalten.

## Version 0.8.6 – Dauerhafte Kamera-Sektor-Auswahl

Jede Kamera besitzt jetzt ein eigenständiges Auswahlfeld. Zuordnungen bleiben beim Wechsel zu anderen Kameras und Tabs erhalten. 20 Kameras wurden nacheinander zugeordnet, gespeichert und erneut geöffnet; auch das Zurücksetzen nur einer Kamera auf Keine Zuordnung ist geprüft. LAS bleibt kompatibel ab 1.20.0.

LaZerLive und **LAS ab PC-Version 1.20.0** arbeiten auf demselben Windows-PC zusammen. Die Kameraansicht reagiert automatisch auf laufende Airstrikes.

### Einrichtung

1. Beide PC-Programme aktualisieren und starten. Für diese Kopplung ist kein ESP-Firmwareupdate nötig.
2. In LaZerLive unter **LAS** die Kopplung aktivieren. Standardadresse: `http://127.0.0.1:8787`.
3. Unter **Sektoren pro TV** die Anzeigen zuordnen: Spielfeld 1 → Sektor 1+2, Spielfeld 2 → Sektor 3+4. Die Zuordnung lässt sich ändern.
4. Jede gewünschte Kamera optional einem Sektor zuweisen. Bei anderen Kameras **Keine Zuordnung** lassen.
5. Speichern und die Liveansicht starten. **Verbinden & Sektoren laden** prüft die Verbindung zum laufenden LAS.

### Anzeige

- Zugeordnete Kameras tragen oben ihre Sektorbezeichnung, unten den Kameranamen.
- Bei Airstrike wachsen die zugehörigen Kameras auf dem zuständigen TV mit einem weichen Übergang in ein passendes Raster. Sie erhalten rote Rahmen und die Kopfzeile zeigt AIRSTRIKE.
- Andere Kameras, auch Kameras ohne Sektor, bleiben als kleine Vorschauen sichtbar.
- Mehrere gleichzeitige Strikes werden je TV zusammengefasst. Alle betroffenen Kameras passen gemeinsam auf die Anzeige.
- Nach einem einzelnen Ende/Abbruch passt sich das Raster den verbleibenden Strikes an. Nach dem letzten Ende kehrt es zur vorherigen Ansicht zurück.
- Laufende Player werden beim Umordnen wiederverwendet; normale Ansicht und Startansicht bleiben erhalten.
- Bei Verlust des LAS-Status endet die Hervorhebung nach kurzer Verbindungstoleranz. Reine Patrouillenüberflüge aktivieren keine Airstrike-Kameraansicht.

LaZerLive liest ausschließlich `GET /api/integration/airstrikes` auf dem eigenen PC. Kein LAS-Steuerschlüssel, keine neue Firewallfreigabe und keine Angriffs-/IR-/LED-Befehle aus LaZerLive. Beide Programme müssen auf demselben PC laufen.

## Installation und Updates

Vorhandene Installation: Update-Center oder `SpielfeldTV-Update-0.8.6.exe`. Ein einziges Update genügt; Anwendung und ältere Updatefenster vor der Installation schließen. Kameraeinstellungen bleiben erhalten.

Neuer PC: `SpielfeldTV-Setup-0.8.6.exe` enthält VLC. Kein ZIP-Entpacken erforderlich.

Repository, technische Dateinamen und Konfigurationspfad bleiben für die Kompatibilität zum bisherigen Update-Center erhalten. Anwendung und Desktopverknüpfungen heißen LaZerLive.

## Weitere Funktionen

- ONVIF-Netzwerksuche, native XM/DVR-IP- und RTSP-Wiedergabe.
- Frei belegbare Raster bis 5 × 5, mehrere Ansichten, Bildschirmnamen und Startansichten.
- Live-Diagnose mit FPS, Datenrate, Standbild-Fortschritt und Wiederverbindungszähler.
- Große Spielfeldüberschriften, Kameranamen, dezentes Bunker-73-Logo ausschließlich auf nicht belegten Plätzen.
- Verschlüsselter Konfigurationsexport/-import mit Kamerazugängen, Rastern, Bildschirmüberschriften und LAS-Zuordnung.

Unter **Übertragen** lässt sich die Konfiguration exportieren und auf dem Hallen-PC importieren. Dort Monitore zuordnen. Das Exportpasswort wird separat benötigt; vor dem Import wird die bisherige lokale Konfiguration gesichert.

## TV-Bedienung

Doppelklick: Einzelbild/Raster außerhalb eines Airstrikes. Rechtsklick: Ansichten, Vollbild oder schließen. Bild auf/ab oder Strg+Tab: Ansicht wechseln. F11: Vollbild/Fenster. Esc: zurück oder schließen.

## Bauen und Prüfen

`./Build.ps1` erstellt Anwendung und Update-Installer. `./Build.ps1 -FullSetup` verwendet die offizielle VLC-3.0.24-Laufzeit mit SHA-256-Prüfung. Der manuelle GitHub-Workflow liefert Build-Artefakte und hat keine Schreibrechte; Releases werden separat veröffentlicht.

Lokal geprüft: echtes LAS-1.20.0-HTTP-Statusinterface mit synthetischen Stationen → LaZerLive-Poller → Zuschauerfenster; mehrere Strikes, TV-Sektoren, Abbruch, Verbindungsverlust, optionale Zuordnung und Rückkehr. Sechs lokale H.264-Streams liefen während der animierten Übergänge mit ca. 20 angezeigten FPS und unveränderten Player-/Fensterhandles weiter. Diese lokalen Testwerte sind keine Leistungszusage für andere Hardware. Reale Kameras und beide Fernseher vor Ort prüfen.

## Datenschutz und Lizenzen

Keine echten Kameradaten, Passwörter, Konfigurationsexporte oder Aufnahmen in dieses öffentliche Repository laden. Konfigurationen bleiben unter `%LOCALAPPDATA%\SpielfeldTV\settings.dat` für das Windows-Konto geschützt gespeichert. Das Update-Center überträgt keine Kamerakonfiguration. Die Software zeichnet nicht auf.

Quellcode: MIT. Logo-Rechte: siehe BRANDING.txt. VLC unter seinen eigenen Lizenzbedingungen; Lizenztexte und Plugins sind im Komplett-Setup enthalten.
