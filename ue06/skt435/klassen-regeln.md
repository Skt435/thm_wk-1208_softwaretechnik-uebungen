# Fachliche Modellregeln

## Personen und Hochschulkonten

- `Person` ist eine abstrakte Oberklasse von `Lehrperson` und `Studierende`.
- Jede Person besitzt genau ein Hochschulkonto. Jedes Hochschulkonto ist genau einer Person zugeordnet.
- Ein Hochschulkonto enthält genau eine Kennung und einen Namen.
- Eine Lehrperson führt zusätzlich einen Titel.
- Studierende führen zusätzlich einen Studiengang.

## Sprechstunden und Zeitfenster

- Eine Lehrperson kann keine, eine oder beliebig viele Sprechstunden anbieten (`0..*`).
- Jede Sprechstunde gehört genau einer Lehrperson (`1`).
- Eine Sprechstunde besitzt Datum, Beginn, Ende und Ort.
- Jede Sprechstunde besteht aus mindestens einem Zeitfenster (`1..*`).
- Jedes Zeitfenster gehört genau einer Sprechstunde (`1`).
- Zwischen Sprechstunde und Zeitfenster besteht eine **Komposition**: Wird die Sprechstunde gelöscht, werden ihre Zeitfenster ebenfalls gelöscht. Ein Zeitfenster kann daher nicht unabhängig von seiner Sprechstunde existieren.

## Buchungen

- Ein Zeitfenster hat entweder keine oder höchstens eine Buchung (`0..1`).
- Jede Buchung gehört genau zu einem Zeitfenster (`1`).
- Jede Buchung wird genau von einer studierenden Person getätigt (`1`).
- Studierende können keine, eine oder beliebig viele Buchungen tätigen (`0..*`).
- Eine Buchung enthält den Buchungszeitpunkt und das Anliegen.

## Sekretariate

- Ein Sekretariat besitzt eine Bezeichnung und einen Raum.
- Ein Sekretariat betreut mehrere Lehrpersonen; dies wird als mindestens eine und beliebig viele Lehrpersonen (`1..*`) modelliert.
- Eine Lehrperson wird von keinem oder genau einem Sekretariat betreut (`0..1`).

## Kardinalitätsannahmen

- „Beliebig viele Sprechstunden“ schließt null Sprechstunden ein und wird deshalb mit `0..*` angegeben.
- „Besteht aus mindestens einem Zeitfenster“ führt ausdrücklich zu `1..*` Zeitfenstern je Sprechstunde.
- „Höchstens eine Buchung“ erlaubt auch kein vorhandenes Buchungsobjekt und führt zu `0..1` Buchungen je Zeitfenster.
- Dass jede Buchung genau einem Zeitfenster und genau einer studierenden Person zugeordnet ist, folgt aus der fachlichen Bedeutung einer Buchung und der Formulierung, dass sie die buchende Person nennt.
- Die eindeutige Rückzuordnung eines Hochschulkontos zu genau einer Person ist eine fachliche Annahme; gemeinsam genutzte Hochschulkonten sind im beschriebenen Modell nicht vorgesehen.
