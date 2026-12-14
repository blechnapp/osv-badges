# OSV Badges

Badges auf den Artikelkacheln, auf Kategorieseiten und in den Ergebnissen der OSV-Suche.

## Aktionen (ab 0.9.0)

Konfiguration, Menü „Aktionen“ mit drei Plätzen „Aktion 1“ bis „Aktion 3“. Je Aktion:

- **Aktion anzeigen** an/aus, **Kategorie-IDs** (mehrere mit Komma), **Artikelnummer** der Variante (oder Varianten-ID), **Sichtbar ab / bis** (jeweils einschließlich, Kalendertag), **Stelle im Artikelraster**.
- Texte: Eckband, Kennzeile, Titel, Zeile darunter, Text, Lieferzeile, Button, dazu Titel und Zeile für das Band am Handy. Platzhalter: `{name}` (Artikelname), `{preis}` (aktueller Shoppreis), `{datum}` (Erscheinungsdatum der Variante).
- Bild, Name, Preis, Link und Erscheinungsdatum holt das Plugin aus dem Artikel (Änderungen nach höchstens 10 Minuten).

Am Rechner und Tablet erscheint eine nachtblaue Aktionskachel mit Gold, zwei Kacheln breit, an der eingestellten Stelle im Raster. Am Handy steht stattdessen ein schmales Band über den Artikeln. Nur auf Seite 1 der Kategorie; vor „Sichtbar ab“ und nach „Sichtbar bis“ verschwindet die Aktion von selbst. Container-Verknüpfung: **OSV Badges Aktionsplatz** → `Ceres::Template.Style` (je Plugin-Set). Sie hält den Platz der Kachel an Stelle 1 schon beim ersten Zeichnen frei, damit beim Laden nichts verrutscht (CLS). Ohne Verknüpfung erscheint die Kachel trotzdem, verschiebt dann aber die Artikel. Prüfen im Browser: `OSVBadgesAktionen` in der Konsole zeigt die geladenen Aktionen und den Grund, falls eine fehlt.

## Lieferzusage „Kommt vor Weihnachten an“ (ab 0.10.0)

Konfiguration, Menü „Lieferzusage“: **anzeigen** an/aus, **Bestellschluss** (einschließlich, Kalendertag), **Uhrzeit am letzten Tag** (HH:MM, z. B. 08:00, leer = ganzer Tag; Uhr des Kunden), **Text** (vorbelegt „Kommt vor Weihnachten an“), **Lieferland-IDs** (vorbelegt 1 = Deutschland, leer = alle). Die Zeile steht auf jeder Kachel mit „Sofort versandfertig“: Rechner unten links unter „Zum Artikel“, Handy unter „In den Warenkorb“, dunkelblau mit goldenem Geschenk. Nach dem Bestellschluss verschwindet sie von selbst (Kalendertag im Browser, auch bei zwischengespeicherten Seiten). Das Lieferland kommt aus den Seitendaten des Shops (ohne Anmeldung Deutschland, nach Anmeldung die Lieferadresse); bei anderem Land keine Zeile. Dieselben Werte (Bestellschluss, Länder) im Plugin OSV Artikelseite eintragen, dort steht der Kasten auf der Artikelseite. Prüfen im Browser: `OSVBadgesWeihnachten.aktiv()` und `OSVBadgesWeihnachten.lieferland()` in der Konsole.

## Gutschein-Aktion (ab 0.8.0)

Konfiguration, Reiter „Gutschein-Aktion“: ID der Gutscheinkampagne eintragen (mehrere mit Komma). Code, Rabatt, Start, Ende und die Artikel liest das Plugin aus der Kampagne. Der Text des Etiketts kommt aus dem Feld „Beschreibung“ der Kampagne ({code} und {rabatt} werden ersetzt), ohne Beschreibung passend zur Rabattart. Auf der Artikelseite steht darunter eine Zeile mit Enddatum. Vor dem Start und nach dem Ende verschwindet alles von selbst. Texte sind einstellbar. Voraussetzung: Kampagne mit einem gemeinsamen Code, Artikel als Bezug (Kategorien werden noch nicht ausgewertet). Änderungen an der Kampagne erscheinen nach höchstens 10 Minuten.

## Badge „Sie sparen“
- Erscheint auf jeder Kachel mit Streichpreis, also wenn der Shoppreis unter der Shop-UVP liegt
  (Ceres zeigt den Streichpreis nur dann).
- UVP unter der Grenze (Standard 100 €): „Sie sparen 30 %“, ab der Grenze: „Sie sparen 27,08 €“.
  Gleiche Regel wie das Badge auf der Artikelseite.
- Sind Shoppreis und UVP wieder gleich, zeigt Ceres keinen Streichpreis mehr und das Badge entfällt von selbst.

## Einrichtung
1. Container-Verknüpfung: **OSV Badges** → `Ceres::Script.AfterScriptsLoaded`.
2. Konfiguration „Badge „Sie sparen““: an/aus, Grenze in Euro und die beiden Texte.
   `{prozent}` und `{euro}` werden durch den Betrag ersetzt, z. B. „Du sparst {prozent}“.
   Passt ein Text nicht ins Band, endet er mit „…“.

## Hinweise
- Das Badge ist ein goldenes Etikett (Gold der Shop-Leiste, Schrift dunkelblau) am unteren Bildrand,
  links angesetzt. Es liegt auf dem Bild, verschiebt nichts und lässt die Ecke oben links für das Energielabel frei.
- Das Skript setzt die Badges nach dem Start der Ceres-App und sieht danach jede Sekunde nach,
  damit auch Kacheln nach Filtern, Blättern oder aus der OSV-Suche ihr Badge bekommen.
- Weitere Badges: im Skript eine Regel in `REGELN` anhängen.
- Kein MutationObserver, kein Vue.component, kein Zugriff auf den Ceres-Store.

## Versionen
- 0.4.0: Gold-Etikett statt rotem Band.
- 0.3.0: Band am unteren Bildrand statt Eckband (Energielabel oben links bleibt frei).
- 0.2.0: Schräges Eckband statt Kästchen; Texte in der Konfiguration.
- 0.1.0: Badge „Sie sparen“.

## Kachel-Gestaltung (ab 0.5.0)

- **Kacheln als Karte:** weiße Karte mit leichtem Schatten, Preis groß und blau vorn, durchgestrichene UVP klein dahinter, alles linksbündig. Der Artikelname ist am Rechner immer drei Zeilen hoch (länger wird mit „…“ gekürzt), damit Preise und Lieferbarkeit je Reihe auf einer Höhe stehen. Sterne ohne Bewertung werden ausgeblendet.
- **Lieferbarkeit:** kleines Schild unter dem Preis, grün „Sofort versandfertig“, orange bei Vorbestellung „Lieferbar ab {datum}“ mit dem Erscheinungsdatum der Variante (Kalendertag, ohne Zeitzonen-Umrechnung). Gilt für Kategorieseiten; die Kacheln der OSV-Suche bekommen kein Schild.
- Beides lässt sich in der Konfiguration unter „Kachel-Gestaltung“ einzeln abschalten.

## Filter auf Kategorieseiten (ab 0.6.0)

- Die Ceres-Filter (Hersteller, Motiv, Größe …) erscheinen als schlanke Liste ohne Kästen. Einträge mit den meisten Artikeln stehen oben; je Filter sind 6 sichtbar, der Rest klappt über „Alle … anzeigen“ auf. Angehakte Einträge bleiben immer sichtbar.
- Ab 8 Einträgen gibt es ein Suchfeld („Motiv suchen …“).
- Die Reihenfolge ändert nur die Anzeige; die Ceres-Filter selbst bleiben unverändert.
- Ein Filterklick lädt die Seite neu (Ceres); nach dem Laden springt das Plugin an den Anfang der neuen Artikelliste (Sortierzeile), nicht ganz nach oben.
- Konfiguration „Filter auf Kategorieseiten“: an/aus, Anzahl sichtbarer Einträge, Suchfeld ab.
