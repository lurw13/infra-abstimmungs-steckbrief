# Abstimmungs-Steckbrief

Ein Claude-Skill, der Abstimmungsvorlagen von Schweizer Gemeinden, Kantonen und des Bundes einordnet. Die Beispiele stammen aus Stadt und Kanton Zürich. Er erstellt einen neutralen One-Pager mit fünf Fragen:

1. Wie gross ist der Betrag im Vergleich?
2. Wer bezahlt?
3. Was kostet eine Nutzeneinheit?
4. Was kommt jedes Jahr dazu?
5. Was wird dafür nicht gebaut?

Dazu kommen Argumente beider Seiten und offene Fragen zum selber Abklären. Der Steckbrief gibt keine Abstimmungsempfehlung.

## Inhalt

- `SKILL.md`: Anleitung für Claude (Ablauf, Quellen, Regeln, Format).
- `references/kennzahlen.md`: Basiszahlen von Stadt und Kanton sowie Vergleichswerte (Tram, Fernwärme, Velo, Hochwasserschutz, Schulen, Wohnen).
- `references/beispiel-*.dc.html`: drei fertige Steckbriefe als Vorlage (Tram Affoltern, Rahmenkredit Fernwärme, Glattalbahn-Verlängerung Kloten).

## Verwenden

Den Ordner als Skill in Claude hinzufügen. Dann zum Beispiel: «Mach einen Steckbrief zur Vorlage XY vom 28. Februar 2027.»

Am besten das Dokument der Regierung an das Parlament als PDF anhängen (zum Beispiel Weisung, Antrag, Vortrag, Ratschlag oder Botschaft), sonst Fotos der Abstimmungsunterlagen. `SKILL.md` enthält eine Tabelle mit den Namen dieser Dokumente pro Kanton.

## Lizenz

MIT, siehe `LICENSE`.

## Pflege

Die Basiszahlen in `references/kennzahlen.md` jedes Jahr nach dem neuen Budget aktualisieren. Neue Vergleichswerte aus jedem Steckbrief dort ergänzen.
