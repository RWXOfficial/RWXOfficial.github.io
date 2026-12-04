# RWX-Token · Qualitätsprüfung

Stand: 2. Dezember 2026

**Ergebnis: bestanden.**

## Inhalte und Struktur

- 15 vollständige HTML-Seiten, darunter sechs eigenständige Journalartikel.
- Artikeltexte: 1.154, 1.195, 1.198, 1.215, 1.206 und 1.215 deutsche Wörter, ohne Navigation und Fußbereich.
- 30 FAQ-Einträge mit jeweils 97–107 deutschen Wörtern in den Antworten.
- „RWX-Token“ ist in allen Artikeltiteln sowie allen FAQ-Fragen und Antworten enthalten.
- Sechs gemeinsame Navigationspunkte und eine einheitliche Gestaltung.
- Ausschließlich Tokenvisualisierungen; keine Unternehmens- oder Büromockups im Paket.

## Statische Prüfung

- Interne Dateiverweise und Sprungmarken geprüft; keine fehlenden Ziele.
- Genau eine Hauptüberschrift je Seite; eindeutige HTML-IDs.
- Deutsche Sprachkennzeichnung sowie individuelle Titel und Beschreibungen.
- Canonical-, Open-Graph- und strukturierte Daten verwenden die angegebene Domain.
- JSON-LD syntaktisch gültig.
- Sitemap mit 14 regulären Seiten; robots.txt verweist auf die richtige Sitemap.
- Favicon und Touch-Icons vorhanden.
- JavaScript-Syntaxprüfung bestanden.

## Rendering und Bedienung

Die 14 regulären Seiten wurden in einer lokalen Chromium-Testumgebung mit 1.366, 768, 390 und 320 Pixeln Breite gerendert. Keine horizontale Dokumentüberbreite oder fehlende erforderliche Bildressource festgestellt. Die horizontal scrollende Themenreihe auf der Startseite ist beabsichtigt.

Zusätzlich geprüft:

- Kombination von Artikelsuche und Themenfiltern sowie leerer Ergebniszustand.
- Speichern und Entfernen von Artikeln; Persistenz der Merkliste nach Neuladen.
- FAQ-Themenfilter, Suche, Öffnen aller sichtbaren Antworten und Zurücksetzen.
- Direkte FAQ-Links öffnen die passende Antwort.
- Technologie-Tabs per Klick, Pfeiltasten und Starttaste.
- Website-Suche mit passenden Ergebnissen und Schließen per Escape.
- Vergrößern und Schließen der Tokenbilder.
- Mobiles Menü und Schließen per Escape.
- Pausieren von Animationen und Wiederherstellung nach Neuladen.
- Systemeinstellung zur Bewegungsreduktion.
- Keine JavaScript-Laufzeitfehler oder fehlgeschlagenen Ressourcenabrufe während der abgeschlossenen Interaktionsprüfung.

Desktop- und Mobilansichten der Startseite sowie die Artikelansicht wurden zusätzlich anhand gerenderter Bildschirmaufnahmen geprüft. Ein Verhalten der Suchfeld-Escape-Taste wurde bei der Prüfung korrigiert: Escape schließt den Dialog unmittelbar.

## Umfang der Prüfung

Die Prüfung bestätigt die lokalen Dateien und ihre getesteten Funktionen. Eine Veröffentlichung auf GitHub Pages wurde nicht vorgenommen. Der integrierte Cloud-Preview-Zugang war in dieser Sitzung nicht erreichbar; die Render- und Interaktionstests wurden deshalb in einer separaten lokalen Chromium-Umgebung abgeschlossen. Suchmaschinenindexierung und besondere Suchergebnisdarstellungen können nicht zugesagt werden.
