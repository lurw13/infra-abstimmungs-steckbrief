---
name: abstimmungs-steckbrief
description: Erstellt einen neutralen One-Pager («Steckbrief») zu einer Abstimmungsvorlage einer Schweizer Gemeinde, eines Kantons oder des Bundes. Ordnet Ausgaben mit Budget-Vergleichen, Pro-Kopf-Werten, Kosten pro Nutzeneinheit und Vergleichsprojekten ein. Verwenden, wenn der User eine Vorlage, einen Kredit oder eine Abstimmung einordnen, prüfen oder «steckbriefen» will.
---

# Abstimmungs-Steckbrief

Ziel: Stimmberechtigte sollen schnell sehen, ob eine Ausgabe gross oder klein ist und was sie pro Nutzen kostet. Der Steckbrief gibt **nie** eine Abstimmungsempfehlung.

Gilt für alle Schweizer Gemeinden und Kantone (und für den Bund). Die Beispiele stammen aus Stadt und Kanton Zürich.

## Ablauf

1. **Vorlage klären.** Titel, Ebene (Gemeinde, Kanton oder Bund), Ort, Abstimmungsdatum, Form (Urne oder Gemeindeversammlung), Status (offen oder Resultat). Ist es ein Paket aus mehreren Teilen? Dann jeden Teil getrennt einordnen.
2. **Quellen holen**, in dieser Reihenfolge:
   1. **Das Dokument der Regierung an das Parlament** (Weisung, Antrag, Vortrag, Ratschlag, Botschaft; Namen siehe Tabelle unten). Es enthält Kostenaufteilung, Folgekosten und Finanzierung. WebFetch zuerst. Wenn eine Sperre blockiert: den Link nennen und den User bitten, das PDF herunterzuladen und anzuhängen.
   2. **Die Erläuterungen für die Stimmberechtigten** (Abstimmungsbüchlein, Abstimmungszeitung, Botschaft, Broschüre). Sie enthalten den Minderheitsstandpunkt und das Resultat im Parlament. Wenn sie online fehlen: den User bitten, **Fotos der gedruckten Unterlagen** zu machen und anzuhängen. Hörversionen für Blinde (DAISY) sind nicht zugänglich.
   3. **Medienmitteilungen** der Gemeinde, des Kantons und der betroffenen Betriebe.
   4. **Medien und Parteien** für Gegenargumente und Debatten.
3. **Basiszahlen der Ebene holen.** Für jede Vorlage braucht es: Jahresaufwand (Budget), Investitionen pro Jahr (Budget und Finanzplan, allfällige Obergrenze), Einwohnerzahl. Zuerst in `references/kennzahlen.md` nachsehen. Fehlt die Ebene dort oder ist der Wert älter als das aktuelle Budget: neu suchen (Budget-Medienmitteilung, Finanzplan, Statistikamt) und in `kennzahlen.md` ergänzen. Den Stand im Steckbrief nennen.
4. **Zusammenhänge zwischen den Ebenen prüfen.** Wer zahlt mit (Gemeinde, Kanton, Bund, Dritte)? Gibt es einen Finanzausgleich, der die Rechnung verschiebt? Zeigt die Vorlage nur einen Teil des Gesamtvolumens?
5. **Vergleichszahlen suchen.** Zuerst in derselben Gemeinde und demselben Kanton. Wenn dort nichts passt: in vergleichbar grossen Schweizer Gemeinden und Kantonen, dann in den grossen Städten (Zürich, Genf, Basel, Lausanne, Bern, Winterthur, Luzern, St. Gallen). Bekannte Werte stehen in `references/kennzahlen.md`. Neue Werte dort ergänzen.
6. **Steckbrief bauen** (Format siehe unten).
7. **Prüfen:** Jede Zahl gegen ihre Quelle. Jede Rechnung nachrechnen. Höhe des One-Pagers prüfen.

## Namen der Dokumente

Typische Namen. Sie variieren, deshalb vor Gebrauch auf der Website der Gemeinde oder des Kantons prüfen.

| Ebene | Dokument der Regierung an das Parlament | Erläuterungen für Stimmberechtigte |
|---|---|---|
| Bund | Botschaft des Bundesrates | Erläuterungen des Bundesrates («Abstimmungsbüchlein») |
| Kanton Zürich | Antrag des Regierungsrates (Vorlage-Nr.) | Abstimmungszeitung |
| Stadt Zürich, Winterthur | Weisung des Stadtrats (GR Nr.) | Abstimmungszeitung / Abstimmungspublikation |
| Kanton Bern | Vortrag des Regierungsrates | Botschaft des Grossen Rates |
| Stadt Bern | Vortrag des Gemeinderats an den Stadtrat | Abstimmungsbotschaft |
| Basel-Stadt | Ratschlag des Regierungsrates | Abstimmungserläuterungen |
| Basel-Landschaft | Landratsvorlage | Erläuterungen |
| Aargau, Luzern, St. Gallen | Botschaft des Regierungsrates | Abstimmungsbroschüre / Erläuterungen |
| Waadt | Exposé des motifs et projet de décret (EMPD) | Brochure explicative |
| Genf | Projet de loi (PL) | Brochure de vote |
| Tessin | Messaggio del Consiglio di Stato | Opuscolo informativo |
| Gemeinde mit Gemeindeversammlung | Antrag oder Weisung des Gemeinderats | Weisung / Botschaft zur Gemeindeversammlung |

Quellen auf Französisch oder Italienisch normal lesen. Den Steckbrief in der Sprache des Users schreiben. Fachbegriffe beim ersten Vorkommen in der Originalsprache in Klammern nennen.

## Die fünf Fragen (Kern des Steckbriefs)

1. **Wie gross ist der Betrag im Vergleich?** Anteil an einem Jahr Investitionen der Ebene, Anteil am Jahresaufwand, Franken pro Einwohnerin einmalig und pro Jahr über die Nutzungsdauer.
2. **Wer bezahlt?** Steuern, Gebühren, Fonds, Bund, Kanton, Gemeinden, Dritte. Den Anteil der Vorlage am Gesamtvolumen nennen. Bei Gebühren klar sagen: nicht Steuern, aber zählt oft trotzdem zu Investitionen und Schulden.
3. **Was kostet eine Nutzeneinheit?** Zum Beispiel pro km, pro Fahrt, pro Schulplatz, pro Wohnung, pro Tonne CO₂, pro geschütztem Wert. Wenn möglich **zwei Einheiten** zeigen (zum Beispiel pro km **und** pro Fahrt), weil eine allein täuschen kann. Mit einem Balkenvergleich zu Vergleichsprojekten. Wenn der Wert deutlich über den Vergleichen liegt: einen Absatz **«Warum teurer?»** mit den belegten Gründen (Landerwerb, Teuerung, MwSt., Umfang, Kostenstand).
4. **Was kommt jedes Jahr dazu?** Kapitalfolgekosten, Betrieb, Unterhalt, Zinsen. Aus dem Dokument der Regierung übernehmen.
5. **Was wird dafür nicht gebaut?** Anteil am jährlichen Investitionsrahmen über die Baujahre. Konkrete Beispiele von verschobenen oder gestrichenen Projekten nennen, wenn belegt.

Kleine Gemeinden: Die Anteile am Budget werden schnell gross (ein Schulhaus kann mehrere Jahresinvestitionen ausmachen). Dann zusätzlich den Effekt auf den Steuerfuss oder die Verschuldung pro Kopf nennen, wenn das Dokument der Regierung ihn angibt.

## Fehlende Zahlen: Annahmen

Wenn keine Quelle eine Zahl nennt, eine **begründete Annahme** aus vergleichbaren Projekten treffen. Immer orange markieren und mit «Annahme:» beginnen. Die Rechnung kurz zeigen. Erfahrungswerte:

- Unterhalt Tram- oder Bahninfrastruktur: ca. 1–1,5 % der Investition pro Jahr.
- Unterhalt Fernwärmenetze: ca. 1–2 % der Investition pro Jahr.
- Zins auf Fremdkapital einer Gemeinde oder eines Kantons: ca. 1,5 % (bei Bedarf aktualisieren).
- Nutzungsdauer: Tram und Bahn 40 Jahre, Schulhaus 50 Jahre, Netze 40 Jahre.

Diese Liste deckt nur einige Projektarten ab. Bei einer anderen Art (zum Beispiel Spital, Hallenbad, Kehrichtverbrennung, Wohnsiedlung, Software) zuerst **selbst nach Erfahrungswerten suchen**, bevor du eine Annahme triffst:

1. Im Dokument der Regierung und in früheren Vorlagen derselben Ebene nach Folgekosten ähnlicher Bauten suchen.
2. Im Web nach Richtwerten suchen: Fachverbände (zum Beispiel SIA, VSE, VöV), Bundesämter, Rechnungen anderer Städte und Kantone, Hochschulstudien.
3. Den gefundenen Wert mit Quelle in der Annahme nennen. Wenn nichts zu finden ist: einen breiten Bereich angeben und es in den offenen Fragen erwähnen.
4. Gute neue Erfahrungswerte mit Quelle in `references/kennzahlen.md` ergänzen.

## Offene Fragen

Jeden Steckbrief mit einem Kasten **«Offene Fragen zum selber Abklären»** beenden: 3–5 Fragen, die eine Stimmberechtigte selbst weiter abklären kann. Gute Fragen betreffen Risiken, Alternativen, die Nachfrage, die Folgen eines Neins und Lücken in den Quellen. Wenn möglich sagen, wo die Antwort steht.

## Format

- **One-Pager** als Artboard auf einer Design-Fläche (Artifact-Typ «Design»). Mehrere Vorlagen: je ein Artboard nebeneinander auf derselben Fläche, gleicher Aufbau.
- Beispiele als Startpunkt (kopieren, Inhalte ersetzen):
  - `references/beispiel-einzelvorlage.dc.html`: eine Vorlage, steuerfinanziert (Tram Affoltern, Stadt Zürich).
  - `references/beispiel-gebuehren.dc.html`: eine Vorlage, gebührenfinanziert (Rahmenkredit Fernwärme, Stadt Zürich).
  - `references/beispiel-paket.dc.html`: Paket aus drei Teilen auf Kantonsebene (Glattalbahn-Verlängerung Kloten, Kanton Zürich).
- Aufbau von oben nach unten:
  1. Kopfzeile: «STECKBRIEF · <GEMEINDE/KANTON> · ABSTIMMUNG <DATUM>» (bei Gemeindeversammlung: «GEMEINDEVERSAMMLUNG <DATUM>») und rechts ein Status-Badge: «Angenommen · xx % Ja», «Abgelehnt · xx % Nein» oder «noch offen».
  2. Titel und ein Absatz «Worum geht es».
  3. Bei Paketen: ein gestapelter Balken mit der Aufteilung und der Hinweis «Ein Ja oder Nein gilt für alle Teile».
  4. Drei Kennzahl-Kacheln: Betrag (bei Paketen: netto für die Ebene), pro Einwohnerin, Anteil an einem Jahr Investitionen.
  5. Die fünf Fragen als nummerierte Zeilen: Frage fett, Antwort, rechts die Hauptzahl.
  6. Zwei Kästen «DAFÜR» und «DAGEGEN» mit den Akteuren in Klammern.
  7. Kasten «OFFENE FRAGEN ZUM SELBER ABKLÄREN» (orange Fläche).
  8. Fusszeile: Rechenbasis, Status der Erläuterungen, Quellen, Stand-Datum, «Dieser Steckbrief gibt keine Abstimmungsempfehlung.»
- **Hauptzahlen mit Einheit fett schreiben**, den Nenner eingeschlossen: «112 Mio./km», «3.10 CHF/Fahrt», «21 Mio./Jahr». Darunter klein nur den Vergleich, zum Beispiel «ca. 2× Bern».
- **Orange** (#8A4B08 auf #FBF1E4) nur für Annahmen, Platzhalter und offene Fragen.
- Platzhalter in eckigen Klammern und Grossbuchstaben, zum Beispiel «[FOTOS ERGÄNZEN]», «[NACHTRAGEN]».
- Zahlen im Schweizer Format: 1'628'081, 159,1 Mio., 1.55 CHF.
- Höhe des Artboards nach dem Inhalt richten. Nach dem ersten Speichern die Höhe nachrechnen und anpassen, damit nichts abgeschnitten wird.

## Sprache und Ton

- Sprache des Users, einfache und kurze Sätze (nach Simplified Technical English und Zinsser: einfach, kurz, klar, menschlich).
- Zahlen statt Adjektive. Nicht «teuer», sondern «2× so viel wie Bern pro km».
- Neutral: Beide Seiten mit ihren stärksten belegten Argumenten. Akteure nennen. Keine Wertung, keine Empfehlung.
- Wenn eine Seite in den Quellen fehlt: das sagen und einen Platzhalter setzen, nicht erfinden.

## Antwort an den User

Nach dem Bauen: eine kurze Zusammenfassung der wichtigsten Einordnung (2–4 Punkte mit Quellen), was offen ist und welche Unterlagen der User nachliefern kann (Dokument der Regierung, Erläuterungen, Fotos).
