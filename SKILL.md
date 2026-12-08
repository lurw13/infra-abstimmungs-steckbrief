---
name: abstimmungs-steckbrief
description: Erstellt einen neutralen One-Pager («Steckbrief») zu einer Abstimmungsvorlage der Stadt oder des Kantons Zürich. Ordnet Ausgaben mit Budget-Vergleichen, Pro-Kopf-Werten, Kosten pro Nutzeneinheit und Vergleichsprojekten ein. Verwenden, wenn der User eine Vorlage, einen Kredit oder eine Abstimmung einordnen, prüfen oder «steckbriefen» will.
---

# Abstimmungs-Steckbrief

Ziel: Stimmberechtigte sollen schnell sehen, ob eine Ausgabe gross oder klein ist und was sie pro Nutzen kostet. Der Steckbrief gibt **nie** eine Abstimmungsempfehlung.

## Ablauf

1. **Vorlage klären.** Titel, Ebene (Stadt oder Kanton Zürich), Abstimmungsdatum, Status (offen oder Resultat). Ist es ein Paket aus mehreren Teilen? Dann jeden Teil getrennt einordnen.
2. **Quellen in dieser Reihenfolge holen:**
   1. **Weisung oder Antrag:** Stadt: «Weisung des Stadtrats an den Gemeinderat» (GR Nr., PDF auf gemeinderat-zuerich.ch). Kanton: «Antrag des Regierungsrates» (Vorlage-Nr., PDF auf parlzhcdws.cmicloud.ch). Diese Dokumente enthalten Kostenaufteilung, Folgekosten und Finanzierung. WebFetch zuerst. Wenn eine Cookie-Sperre blockiert: den Link nennen und den User bitten, das PDF herunterzuladen und anzuhängen.
   2. **Abstimmungsbüchlein:** Stadt: stadt-zuerich.ch/abstimmungen (PDF-Muster: `.../publikationen/<JAHR>/<JJJJMMTT>-abstimmungspublikation.pdf`). Kanton: zh.ch, Abstimmungszeitung als PDF. Es enthält den Minderheitsstandpunkt und die Gemeinderats- oder Kantonsratsabstimmung. Wenn es online fehlt: den User bitten, **Fotos des gedruckten Büchleins** zu machen und anzuhängen. Die DAISY-Hörversion ist nicht zugänglich.
   3. **Medienmitteilungen** von Stadt, Kanton und Betrieben (VBZ, ewz, ZVV).
   4. **Medien und Parteien** (SRF, SDA, Tsüri, NZZ, Parteiparolen) für Gegenargumente und Debatten.
3. **Basiszahlen aktualisieren.** `references/kennzahlen.md` enthält die letzten bekannten Werte. Vor jedem Steckbrief prüfen, ob es ein neueres Budget oder neuere Einwohnerzahlen gibt, und den Stand im Steckbrief nennen.
4. **Vergleichszahlen suchen.** Zuerst in Zürich (Stadt und Kanton). Wenn dort nichts passt: in den nächstgrösseren Schweizer Städten und Kantonen (Genf, Basel, Bern, Lausanne, Winterthur; Kantone BE, VD, AG, BS, LU). Bekannte Werte stehen in `references/kennzahlen.md`. Neue Werte dort ergänzen.
5. **Steckbrief bauen** (Format siehe unten).
6. **Prüfen:** Jede Zahl gegen ihre Quelle. Jede Rechnung nachrechnen. Höhe des One-Pagers prüfen.

## Die fünf Fragen (Kern des Steckbriefs)

1. **Wie gross ist der Betrag im Vergleich?** Anteil an einem Jahr Investitionen der Ebene, Anteil am Jahresaufwand, Franken pro Einwohnerin einmalig und pro Jahr über die Nutzungsdauer.
2. **Wer bezahlt?** Steuern, Gebühren, Fonds, Bund, Kanton, Dritte. Den Anteil der Vorlage am Gesamtvolumen nennen. Bei Gebühren klar sagen: nicht Steuern, aber zählt oft trotzdem zu Investitionen und Schulden.
3. **Was kostet eine Nutzeneinheit?** Zum Beispiel pro km, pro Fahrt, pro Schulplatz, pro Wohnung, pro Tonne CO₂, pro geschütztem Wert. Wenn möglich **zwei Einheiten** zeigen (zum Beispiel pro km **und** pro Fahrt), weil eine allein täuschen kann. Mit einem Balkenvergleich zu Vergleichsprojekten. Wenn der Wert deutlich über den Vergleichen liegt: einen Absatz **«Warum teurer?»** mit den belegten Gründen (Landerwerb, Teuerung, MwSt., Umfang, Kostenstand).
4. **Was kommt jedes Jahr dazu?** Kapitalfolgekosten, Betrieb, Unterhalt, Zinsen. Aus Weisung oder Antrag übernehmen.
5. **Was wird dafür nicht gebaut?** Anteil am jährlichen Investitionsrahmen über die Baujahre. Konkrete Beispiele von verschobenen oder gestrichenen Projekten nennen, wenn belegt.

## Fehlende Zahlen: Annahmen

Wenn keine Quelle eine Zahl nennt, eine **begründete Annahme** aus vergleichbaren Projekten treffen. Immer orange markieren und mit «Annahme:» beginnen. Die Rechnung kurz zeigen. Erfahrungswerte:

- Unterhalt Tram- oder Bahninfrastruktur: ca. 1–1,5 % der Investition pro Jahr.
- Unterhalt Fernwärmenetze: ca. 1–2 % der Investition pro Jahr.
- Zins auf Fremdkapital der Stadt oder des Kantons: ca. 1,5 % (bei Bedarf aktualisieren).
- Nutzungsdauer: Tram und Bahn 40 Jahre, Schulhaus 50 Jahre, Netze 40 Jahre.

## Offene Fragen

Jeden Steckbrief mit einem Kasten **«Offene Fragen zum selber Abklären»** beenden: 3–5 Fragen, die eine Stimmberechtigte selbst weiter abklären kann. Gute Fragen betreffen Risiken, Alternativen, die Nachfrage, die Folgen eines Neins und Lücken in den Quellen. Wenn möglich sagen, wo die Antwort steht (zum Beispiel «die Weisung GR Nr. … nennt die Folgekosten»).

## Format

- **One-Pager** als Artboard auf einer Design-Fläche (Artifact-Typ «Design»). Mehrere Vorlagen: je ein Artboard nebeneinander auf derselben Fläche, gleicher Aufbau.
- Beispiele als Startpunkt (kopieren, Inhalte ersetzen):
  - `references/beispiel-einzelvorlage.dc.html`: eine Vorlage, steuerfinanziert (Tram Affoltern).
  - `references/beispiel-gebuehren.dc.html`: eine Vorlage, gebührenfinanziert (Rahmenkredit Fernwärme).
  - `references/beispiel-paket.dc.html`: Paket aus drei Teilen auf Kantonsebene (Glattalbahn-Verlängerung Kloten).
- Aufbau von oben nach unten:
  1. Kopfzeile: «STECKBRIEF · STADT/KANTON ZÜRICH · ABSTIMMUNG <DATUM>» und rechts ein Status-Badge: «Angenommen · xx % Ja», «Abgelehnt · xx % Nein» oder «noch offen».
  2. Titel und ein Absatz «Worum geht es».
  3. Bei Paketen: ein gestapelter Balken mit der Aufteilung und der Hinweis «Ein Ja oder Nein gilt für alle Teile».
  4. Drei Kennzahl-Kacheln: Betrag (bei Paketen: netto für die Ebene), pro Einwohnerin, Anteil an einem Jahr Investitionen.
  5. Die fünf Fragen als nummerierte Zeilen: Frage fett, Antwort, rechts die Hauptzahl.
  6. Zwei Kästen «DAFÜR» und «DAGEGEN» mit den Akteuren in Klammern.
  7. Kasten «OFFENE FRAGEN ZUM SELBER ABKLÄREN» (orange Fläche).
  8. Fusszeile: Rechenbasis, Status des Abstimmungsbüchleins, Quellen, Stand-Datum, «Dieser Steckbrief gibt keine Abstimmungsempfehlung.»
- **Hauptzahlen mit Einheit fett schreiben**, den Nenner eingeschlossen: «112 Mio./km», «3.10 CHF/Fahrt», «21 Mio./Jahr». Darunter klein nur den Vergleich, zum Beispiel «ca. 2× Bern».
- **Orange** (#8A4B08 auf #FBF1E4) nur für Annahmen, Platzhalter und offene Fragen.
- Platzhalter in eckigen Klammern und Grossbuchstaben, zum Beispiel «[FOTOS ERGÄNZEN]», «[NACHTRAGEN]».
- Zahlen im Schweizer Format: 1'628'081, 159,1 Mio., 1.55 CHF.
- Höhe des Artboards nach dem Inhalt richten. Nach dem ersten Speichern die Höhe nachrechnen und anpassen, damit nichts abgeschnitten wird.

## Sprache und Ton

- Deutsch, einfache und kurze Sätze (nach Simplified Technical English und Zinsser: einfach, kurz, klar, menschlich).
- Zahlen statt Adjektive. Nicht «teuer», sondern «2× so viel wie Bern pro km».
- Neutral: Beide Seiten mit ihren stärksten belegten Argumenten. Akteure nennen. Keine Wertung, keine Empfehlung.
- Wenn eine Seite in den Quellen fehlt: das sagen und einen Platzhalter setzen, nicht erfinden.

## Antwort an den User

Nach dem Bauen: eine kurze Zusammenfassung der wichtigsten Einordnung (2–4 Punkte mit Quellen), was offen ist und welche Unterlagen der User nachliefern kann (Weisung, Büchlein, Fotos).
