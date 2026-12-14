# Changelog OSVBadges

Neueste Version oben. Jede Version ist ein Git-Tag; im Plugin-Set wird der Tag gewählt.

## 0.10.3 (14.12.2026)

- Vorlage heißt jetzt Kachelanzeige.twig: Set 83 lieferte nach dem Build von 0.10.2 den neuen PHP-Code, aber die Vorlage weiter aus dem Plenty-Cache (wie 0.9.4, 0.9.7, 0.10.0). Keine inhaltliche Änderung.

## 0.10.2 (14.12.2026)

- Lieferzusage ohne Seitensprünge am Handy (Messung 14.12.2026 in Set 83: CLS 0,54 Kategorie, 0,83 Sale, Live 0): der Platz unter „In den Warenkorb“ wird jetzt wie am Rechner fest reserviert, die Zeile sitzt absolut darin. Die Klasse html.osvk-wx-an setzt ein Kopf-Skript (Container Template.Style) vor dem ersten Zeichnen; das Kachel-Skript korrigiert sie bei Tageswechsel, Uhrzeit und Lieferland. Aktionskacheln (osvs-kachel) bekommen keine Zeile.

## 0.10.1 (14.12.2026)

- Lieferzusage: neues Feld „Uhrzeit am letzten Tag“ (Kay 14.12.2026: 23.12. bis 8 Uhr). Mit „08:00“ verschwindet die Zeile am Bestellschluss ab 8 Uhr (Uhr des Kunden), leer = ganzer Tag.

## 0.10.0 (14.12.2026)

- Lieferzusage „Kommt vor Weihnachten an“ (Kay/Lisa 12.–14.12.2026): Zeile ohne Kasten in Dunkelblau mit goldenem Geschenk auf jeder Kachel mit „Sofort versandfertig“, am Rechner unten links unter „Zum Artikel“ (Kachel 32 px höher, Platz fest reserviert), am Handy unter „In den Warenkorb“ (16 px). Nur bis zum Bestellschluss aus der Konfiguration (danach verschwindet sie von selbst) und nur für die eingestellten Lieferländer (vorbelegt 1 = Deutschland; Lieferland aus den Seitendaten, nach Anmeldung die Lieferadresse). Neues Menü „Lieferzusage“: an/aus, Bestellschluss, Text, Lieferländer. Dieselben Werte gehören in OSV Artikelseite 0.4.0 (Kasten auf der Artikelseite). Vorbelegt aus, bis Kay das Datum setzt.
- Vorlage heißt jetzt Kacheln.twig (Vorlagen-Cache, wie 0.9.4 und 0.9.7)

## 0.9.7 (10.12.2026)

- Vorlage heißt jetzt KategorieAnzeige.twig: Set 83 lieferte nach dem Bereitstellen von 0.9.6 weiter die zwischengespeicherte Vorlage aus, die Filterkorrektur fehlte im Seitencode (wie 0.9.4)

## 0.9.6 (10.12.2026)

- Filter „Größe“ auf Kategorieseiten bleibt in der Reihenfolge aus Plenty (Position der Facettenwerte: bis 20 cm, 21 - 30 cm, 31 - 45 cm, 46 - 60 cm, ab 61 cm). Bisher sortierte das Plugin jede Filterliste nach Anzahl, dadurch stand die Stufe mit den meisten Artikeln oben und „bis 20 cm“ zuletzt, auch bei Räuchermännchen und Nussknacker. Erkannt wird eine Größenliste daran, dass jeder Eintrag mit „bis“, „ab“ oder einer Zahl beginnt. Hersteller, Modell und Motiv weiter nach Anzahl.

## 0.9.5 (26.11.2026)

- Aktionskachel verschiebt beim Laden nichts mehr: neuer Baustein „OSV Badges Aktionsplatz“ (Container `Ceres::Template.Style`) hält den Platz an Stelle 1 schon im Seitenkopf frei, die Kachel füllt ihn nur noch. Vorher am Rechner CLS bis 0,08 (2560 px), Tablet 0,05; lokal danach 0 bis 0,0002 (Kay 26.11.: Search Console)
- Tablet (768–991 px): Kachel mit fester Höhe 430 px, gleich dem freigehaltenen Platz

## 0.9.4 (26.11.2026)

- Vorlage heißt jetzt AktionsAnzeige.twig: Set 78 lieferte nach dem Bereitstellen von 0.9.2 noch die zwischengespeicherte Vorlage aus, die Farbkorrektur fehlte im Seitencode
- Aktionskachel: Bild an die Höhe der Kachel angepasst, ganze Figur so groß wie möglich (0.9.3 „eingepasst“ machte den Engel wegen des weißen Bildrands zu klein)

## 0.9.3 (26.11.2026)

- Aktionskachel: Artikelbild zeigt die ganze Figur (eingepasst statt auf 150 % vergrößert); auf breiten Bildschirmen waren Kopf und Fuß abgeschnitten (Kay, 26.11.)

## 0.9.2 (26.11.2026)

- Aktionskachel und Band: Texte wurden beim Darüberfahren mit der Maus schwarz (Linkfarbe der Shop-Vorlage, Kay 26.11.), Farben jetzt fest; Button wird beim Darüberfahren etwas heller

## 0.9.1 (26.11.2026)

- Plenty-Build lehnte 0.9.0 ab („clone or new are not allowed“, Hilfsfunktion über Variable aufgerufen): Datum jetzt über strtotime, Textfelder über eine eigene Methode

## 0.9.0 (26.11.2026)

- Neues Menü „Aktionen“ mit drei Plätzen: Aktionskachel im Artikelraster (Rechner und Tablet, zwei Kacheln breit, Nachtblau mit Gold) und schmales Band über den Artikeln (Handy) für eine Variante, in gewählten Kategorien, nur zwischen „Sichtbar ab“ und „Sichtbar bis“ (Kay, 26.11.: Vorbestellung Jahresengel 2027)
- Bild, Name, Preis, Link und Erscheinungsdatum kommen aus dem Artikel; Texte mit {name}, {preis}, {datum}
- Vorlage heißt jetzt KachelAnzeige.twig (neue Felder, damit Plenty nicht die zwischengespeicherte Vorlage ausliefert)

## 0.8.8 (18.11.2026)

- Gutschein-Code im Etikett der Artikelseite antippen bzw. anklicken kopiert ihn, kurz erscheint „✓ kopiert“; das Bild-Karussell reagiert auf diesen Klick nicht (Kay, 18.11.: Code war nicht kopierbar). Auf der Kachel bleibt ein Klick der Weg zum Artikel

## 0.8.7 (18.11.2026)

- Zeile „Gilt bis …“ sitzt jetzt im Bildbereich der Artikelseite. Der Bildbereich ist sticky, vorher scrollte die Zeile darunter weg (Kay, 18.11.)

## 0.8.6 (18.11.2026)

- Vorlage heißt jetzt BadgeAnzeige.twig: Set 78 lieferte nach dem Bereitstellen von 0.8.5 noch die zwischengespeicherte Vorlage von 0.8.3 aus, die alten Etikett-Texte fehlten, es erschien kein Etikett. Der neue Name erzwingt das Neuladen
- Etikett-Text abgesichert: fehlt ein Text, bricht die Anzeige nicht mehr ab

## 0.8.5 (17.11.2026)

- Etikett-Text je Gutschein aus dem Feld „Beschreibung“ der Kampagne, {code} und {rabatt} werden ersetzt; fehlt {code}, wird „mit Gutschein {code}“ angehängt (Kay: Text gehört an den Gutschein, nicht ins Plugin)
- Ohne Beschreibung passender Text nach Rabattart: Versand „Versandkostenfrei mit Gutschein …“, Prozent/Betrag „15 % Rabatt mit Gutschein …“, Artikel „4 für 3 mit Gutschein …“
- Die beiden Etikett-Texte in der Plugin-Konfiguration entfallen; Zeile unter dem Artikelbild bleibt einstellbar (Standard „Gilt bis {ende}, nicht mit anderen Gutscheinen kombinierbar.“)

## 0.8.4 (17.11.2026)

- Gutschein-Code im Etikett als dunkelblaues Kästchen mit weißer Schrift hervorgehoben (Variante B, Kay 17.11.), Etikett bleibt gold

## 0.8.3 (17.11.2026)

- Codes und Bezüge direkt abrufen statt über einen Variablennamen (0.8.2 kam in Set 78 nicht an, vermutlich vom Plenty-Build abgelehnt)

## 0.8.2 (17.11.2026)

- Codes und Artikel der Kampagne werden ausdrücklich nachgeladen (in Set 78 kam die Kampagne ohne sie an: „0 Codes“)

## 0.8.1 (17.11.2026)

- Gutschein mit Rabatt „Versand“: eigenes Etikett „Mit Code {code} versandkostenfrei“ (einstellbar), statt „… sparen“
- Ende der Kampagne gilt einschließlich des letzten Tags (Plenty speichert nur das Datum)
- Etiketten brechen bei langem Text in eine zweite Zeile um, statt abgeschnitten zu werden

## 0.8.0 (17.11.2026)

- Gutschein-Aktion: In der Konfiguration (Reiter „Gutschein-Aktion“) die ID der Gutscheinkampagne eintragen. Laufzeit, Rabatt, Code und Artikel kommen aus der Kampagne. Artikel der Kampagne bekommen auf Kacheln (Kategorie, Suche) und auf dem großen Artikelbild das Etikett „Mit Code … sparen“, auf der Artikelseite darunter eine Zeile mit Enddatum und „Nicht mit anderen Gutscheinen kombinierbar“. Das Gutschein-Etikett hat Vorrang vor „Sie sparen“
- Ein- und Ausschalten nach Start und Ende der Kampagne im Browser, auch bei zwischengespeicherten Seiten pünktlich. Kampagnen werden 10 Minuten zwischengespeichert
- Nur Kampagnen mit einem gemeinsamen Code und Artikeln als Bezug; Kategorien als Bezug werden noch nicht ausgewertet

## 0.7.1 (22.10.2026)

- Lieferschild nach Lieferbarkeit eingefärbt: grün nur noch „Sofort versandfertig“ und eMail-Versand (Gutscheine), orange Vorbestellung wie bisher, blau „Lieferzeit auf Anfrage“, grau alle übrigen. Bisher war jede Lieferbarkeit außer Vorbestellung grün, auch „auf Anfrage“

## 0.7.0 (19.10.2026)

- Kacheln der OSV-Suche wie auf den Kategorieseiten: Lieferschild und am Rechner „Zum Artikel“ (statt des eigenen Knopfs der Suche). Gilt nur für Suchkacheln mit der Markierung osvk-voll (ab OSVSuche 0.10.0, liefert die Lieferdaten mit); ältere Suchkacheln bleiben unverändert. Kategorieseiten unverändert

## 0.6.5 (10.10.2026)

- Nach einem Filterklick springt die Seite an den Anfang der neuen Artikelliste (Sortierzeile oben im Bild, Filter links daneben) statt an die alte Stelle; Ceres allein springt ganz nach oben (Kay: an der alten Stelle landet man mitten in der neuen Liste)

## 0.6.4 (10.10.2026)

- Energielabel wieder oben links im Bild: 0.6.3 hatte den unteren Kachelteil zum Bezugspunkt gemacht, das Label rutschte über den Preis
- Karten einer Reihe gleich hoch (z. B. Paket mit Zeile „1 Stück“)
- Knopf „Zum Artikel“ unten in jeder Kachel am Rechner (ab 992 px; am Handy zeigt Ceres „In den Warenkorb“), Platz fest reserviert; in der Konfiguration abschaltbar, Text änderbar

## 0.6.3 (10.10.2026)

- Seite verschiebt sich beim Scrollen nicht mehr: Ceres baut Kacheln beim Sichtbarwerden neu auf und warf dabei die Lieferzeile raus, die Kachel wurde kurz 26 px kürzer und wieder länger (betraf auch 0.5.x). Platz für die Lieferzeile jetzt fest per CSS reserviert. Gemessen am Handy beim Durchscrollen: Verschiebung durch Kacheln 0,23 → 0
- Filter bleiben zugeklappt, auch nachdem Ceres sie beim Sichtbarwerden neu aufbaut (Zustand in data-Attributen statt Klassen)
- Rücksprung nach Filterklick stellt 8 Sekunden lang nach, falls die Seite sich noch verschiebt; hört auf, sobald der Besucher selbst scrollt

## 0.6.2 (10.10.2026)

- Doppelter Haken bei angehakten Filtern endgültig weg: Ceres setzt sein Symbol vor den Namen (.flex-grow-1::before), nicht vor das Feld

## 0.6.1 (09.10.2026)

- Nach einem Filterklick lädt Ceres die Seite neu und sprang bisher nach oben; die Seite steht jetzt wieder an derselben Stelle
- Angehakte Filter hell hinterlegt statt vollflächig blau, nur noch ein Haken (Ceres-Haken ausgeblendet)
- Suchfeld schon ab 8 Einträgen (z. B. Modell)

## 0.6.0 (09.10.2026)

- Filter auf Kategorieseiten als schlanke Liste: keine Kästen und eigenen Scrollbalken mehr, Trennlinien, Kästchen zum Anhaken
- Häufigste Einträge zuerst (nur Anzeige-Reihenfolge), je Filter 6 sichtbar, Rest über „Alle … anzeigen“
- Suchfeld ab 12 Einträgen (z. B. Motiv, Hersteller), ab 0.6.1 ab 8
- Neu in der Konfiguration: Bereich „Filter auf Kategorieseiten“ (an/aus, Anzahl sichtbar, Suchfeld ab)

## 0.5.2 (09.10.2026)

- Sterne korrekt gefüllt: Sternzeile wieder mit fester Breite (85px, wie im Feedback-Plugin). In 0.5.1 zeigte die Zeile durch display:flex nur einen gefüllten Stern
- Anzahl direkt rechts neben den Sternen statt darüber

## 0.5.1 (09.10.2026) – fehlerhaft, nicht verwenden

- Bewertungssterne auf den Kacheln: Durchschnitt und Anzahl (item.feedbackDecimal, item.feedbackCount) werden für die Kacheldaten mit angefordert; sie fehlten, weil im Shop eine ältere Feldliste die von Ceres überdeckt
- Sterne linksbündig unter der Lieferzeile, mit Anzahl

## 0.5.0 (09.10.2026)

- Kacheln als Karte (Preis vorn, UVP dahinter, Reihen bündig, leere Sterne aus), Lieferbarkeit mit Liefertermin

## 0.4.0 (09.10.2026)

- Gold-Etikett statt rotem Band

## 0.3.0 (09.10.2026)

- Band am unteren Bildrand statt Eckband, Energielabel bleibt frei

## 0.2.0 (09.10.2026)

- Schräges Eckband, Badge-Texte in der Konfiguration

## 0.1.0 (09.10.2026)

- Badge „Sie sparen“ auf Artikelkacheln (Kategorien und OSV-Suche)
