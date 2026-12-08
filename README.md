# Abstimmungs-Steckbrief

Ein Claude-Skill, der Abstimmungsvorlagen der Stadt und des Kantons Zürich einordnet. Er erstellt einen neutralen One-Pager mit fünf Fragen:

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

Am besten die Weisung des Stadtrats bzw. den Antrag des Regierungsrats als PDF anhängen, sonst Fotos des Abstimmungsbüchleins.

## Pflege

Die Basiszahlen in `references/kennzahlen.md` jedes Jahr nach dem neuen Budget aktualisieren. Neue Vergleichswerte aus jedem Steckbrief dort ergänzen.
