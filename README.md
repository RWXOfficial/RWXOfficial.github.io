# RWX-Token · Deutsche Website

Eine vollständige statische Website für **https://RWXOfficial.github.io/**. Die Auslieferung benötigt ausschließlich HTML, CSS und JavaScript. Es gibt keinen erforderlichen Buildschritt und keine Produktionsabhängigkeiten.

## Auf GitHub Pages veröffentlichen

1. Das Archiv vollständig entpacken.
2. Die enthaltenen Dateien und Ordner in das Stammverzeichnis des Repositorys **RWXOfficial.github.io** des Kontos **RWXOfficial** hochladen. `index.html` muss unmittelbar im Stammverzeichnis liegen.
3. Unter **Settings → Pages → Build and deployment** die Veröffentlichung über den gewünschten Branch und das Verzeichnis **/(root)** einstellen.
4. Nach Abschluss der Bereitstellung die Startseite und eine Journal-Unterseite öffnen.

Für die angegebene GitHub-Pages-Adresse ist keine CNAME-Datei erforderlich. Die Suchmaschinen-Datei liegt unter `https://RWXOfficial.github.io/sitemap.xml`.

## Seiten

| Datei | Inhalt |
| --- | --- |
| `index.html` | Startseite mit Tokenidee, Themenkarten, Journal und FAQ-Einstieg |
| `token.html` | Tokenprojekt, Vision und Leitgedanken |
| `technologie.html` | Interaktiver Analysepfad und technologische Grundlagen |
| `journal.html` | Artikelbibliothek mit Suche, Themenfiltern und Merkliste |
| `faq.html` | 30 ausführliche Fragen und Antworten mit Suche und Themenfiltern |
| `oekosystem.html` | Thematische Verbindungen und symbolische Tokenvisualisierungen |
| `journal/` | Sechs eigenständige Artikel mit jeweils mehr als 1.000 deutschen Wörtern |
| `transparenz.html` | Einordnung von Projektvision, Beispielen und technischen Angaben |
| `datenschutz.html` | Informationen zu Hosting und lokalen Websitefunktionen |
| `404.html` | Eigene Fehlerseite |

Alle FAQ-Fragen und Antworten enthalten „RWX-Token“. Jede Antwort umfasst mehr als 80 deutsche Wörter. Die Bilder zeigen ausschließlich symbolische Tokenmotive; Unternehmens- oder Büromockups sind nicht enthalten.

## Gestaltung und Funktionen

Die Gestaltung verwendet viel Weißraum, große Typografie, Schwarz-Weiß-Kontraste, zurückhaltende Grautöne, abgerundete Karten und das Blau des bereitgestellten Logos. Alle Seiten teilen dieselbe visuelle Sprache. Es werden keine Mobbin-Markenbestandteile oder fremden Produktinhalte eingebunden.

- Responsive Navigation und Layouts für kleine und große Bildschirme.
- Scroll-Einblendungen, schwebende Tokenmotive und animierte Orbit-Elemente.
- Themenkarten mit horizontaler Navigation und Touch-Scrollen.
- Lokale Website- und Artikelsuche; FAQ-Suche mit Themenfiltern.
- Artikelmerkliste im Browser und Zustände für leere Suchergebnisse.
- Zugängliche Tabs mit Pfeiltasten sowie Start- und Endtaste.
- Native Dialoge für Suche und Bildansicht; Schließen per Escape.
- Artikelinhaltsverzeichnis, Lesefortschritt und Zurück-nach-oben-Funktion.
- Animationen können im Fußbereich pausiert werden. Die Systemeinstellung zur Bewegungsreduktion wird berücksichtigt.

## Suchmaschinen und Vorschauen

Jede HTML-Seite enthält einen eigenen Titel, eine deutsche Meta-Beschreibung, Canonical-URL, Sprachangaben, Open-Graph- und Twitter-Metadaten. Strukturierte Daten beschreiben Website, Seiten, Breadcrumbs und Artikel. Die FAQ-Seite enthält passende FAQPage-Daten. Ob Suchmaschinen daraus besondere Ergebnisdarstellungen erzeugen, entscheiden die jeweiligen Anbieter.

Die HTML-Dateien enthalten die vollständigen Inhalte bereits im Quelltext. Ein Crawler muss kein JavaScript ausführen, um Artikel und Antworten zu lesen. Favicon und Touch-Icons basieren auf dem bereitgestellten RWX-Logo. `sitemap.xml` enthält die 14 regulären Seiten. Die Fehlerseite ist mit `noindex` markiert.

## Lokale Vorschau

Zum einfachen Lesen kann `index.html` direkt im Browser geöffnet werden. Für die vollständige lokale Prüfung einschließlich Zwischenablage und regulären URL-Pfaden ist ein lokaler Webserver sinnvoll.

Optional ist ein kleiner Vorschau-Server ohne zusätzliche Pakete enthalten. Mit einer vorhandenen Node.js-Installation:

```sh
npm run dev
```

Danach ist die Vorschau auf `http://localhost:4173/` erreichbar. Diese Hilfsdateien werden auf GitHub Pages nicht benötigt; GitHub Pages liefert die vorhandenen HTML-Dateien direkt aus.

## Inhalte bearbeiten

Texte können unmittelbar in den jeweiligen HTML-Dateien geändert werden. Das gemeinsame Design befindet sich in `assets/style.css`, die Interaktionen und der lokale Suchindex in `assets/main.js`. Die Bilddateien liegen in `assets/images/`.

Wenn ein Artikel hinzugefügt oder umbenannt wird, müssen seine Links, Metadaten, der Suchindex und `sitemap.xml` ebenfalls angepasst werden. Bei einem Domainwechsel sind Canonical-, Open-Graph-, strukturierte Daten, Sitemap und robots.txt gemeinsam zu aktualisieren.

## Inhaltliche Grundlage

RWX-Token wird als Tokenprojekt dargestellt. Nicht bestätigte Vertragsadressen, Netzwerke, Verteilungszahlen, institutionelle Partnerschaften oder technische Prüfberichte wurden nicht erfunden. Optimus und der Technologiepfad sind als Konzept erläutert. Rechtlich verantwortliche Betreiberangaben und eine verifizierte Kontaktmöglichkeit können anhand bestätigter Informationen ergänzt werden.
