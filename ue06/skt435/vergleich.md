# Von Hand und mit dem Agenten — Terminplaner für die THM

## Aufgabe 1 — Use-Case-Diagramm

- Ursprünglich fehlten beim Use-Case „Zeitfenster buchen“ die Benachrichtigung der Lehrperson und die Bestätigung mit iCal-Datei aus Beschreibung 2.
- „Freies Zeitfenster buchen“ war als Name zu eng gefasst, weil der Buchungsversuch bei einer ausgebuchten Sprechstunde zur Warteliste führen kann.
- Die Erweiterungsbeziehung ist nach der Umbenennung schlüssig: „Auf Warteliste setzen“ erweitert „Zeitfenster buchen“ unter der Bedingung „Sprechstunde ausgebucht“.
- Die Anmeldung wird mit `<<include>>` eingebunden; ihre Prüfung erfolgt durch den externen Anmeldedienst.

**Meine Korrektur in `usecase.puml`:** „Freies Zeitfenster buchen“ wurde in „Zeitfenster buchen“ umbenannt. Die Buchung bindet nun „Lehrperson benachrichtigen“ und „Bestätigung mit iCal-Datei schicken“ per `<<include>>` ein. Lehrende wurden mit der Benachrichtigung und Studierende mit der Bestätigung verbunden. Die Warteliste bleibt eine bedingte Erweiterung der Buchung.

## Aufgabe 2 — Aktivitätsdiagramm

- Im ursprünglichen Ablauf lag „Anliegen eintragen“ innerhalb der Wiederholung. Bei einer zwischenzeitlichen Vergabe hätte die Studentin das Anliegen deshalb erneut eingetragen.
- Die drei Aktionen nach einer erfolgreichen Buchung sind korrekt parallel modelliert und werden vor „Buchung abschließen“ wieder zusammengeführt.

**Die Änderung um die Warteliste:** Vor der ersten Auswahl und nach einer zwischenzeitlichen Vergabe wird geprüft, ob freie Zeitfenster verfügbar sind. Falls nicht, kann sich die Studentin auf die Warteliste setzen lassen; dieser Pfad endet ohne Buchung. Bei erneuter Auswahl bleibt das zuvor eingetragene Anliegen erhalten.

## Aufgabe 3 — Klassendiagramm

| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | nicht durchgeführt | 0 |
| technische statt fachlicher Datentypen | nicht durchgeführt | 0 |
| Erfundenes (Attribute, Klassen, Operationen) | nicht durchgeführt | 0 |
| fehlende oder abweichende Multiplizitäten | nicht durchgeführt | 0 |
| Assoziation statt Komposition | nicht durchgeführt | 0 |

**Was die Regeln behoben haben und was nicht:** Im aktuellen Klassendiagramm wurden anhand von `fall.md` und `klassen-regeln.md` keine Verstöße festgestellt. Ein separater Vergleichstest ohne Regeln wurde nicht durchgeführt; deshalb lässt sich nicht feststellen, ob oder was die Regeln gegenüber einem solchen Lauf behoben hätten.

### Meine Regeln für Datenmodelle

- Für diese Auswertung wurden keine zusätzlichen eigenen Regeln formuliert. Verwendet wurden die dokumentierten Regeln aus `klassen-regeln.md`.

## Aufgabe 4 — Zustandsdiagramm

| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| Keine fachlichen Abweichungen festgestellt | — | Das Zustandsdiagramm bildet die beschriebenen Zustände, Übergänge, Zeitbedingung und Endzustände ab. |

## Ein System, vier Sichten

### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| Studierende | Akteur „Studierende“ | Partition „Studentin“ | Klasse `Studierende` | indirekt als buchende Person |
| Lehrperson | Akteur „Lehrende“ und Empfängerin einer Benachrichtigung | Empfängerin einer Benachrichtigung | Klasse `Lehrperson` | löst Sperren, Freigeben und Absagen aus |
| Sprechstunde | anlegen, absagen und in Zeitfenster teilen | ausgewählte Sprechstunde | Klasse `Sprechstunde` | ihre Absage führt zu `Abgesagt` |
| Zeitfenster | Gegenstand von Teilen und Buchen | Gegenstand des Buchungsablaufs | Klasse `Zeitfenster` | modelliertes Zustandsobjekt |
| Buchung/Buchen | buchen und stornieren | eintragen und abschließen | Klasse `Buchung` | Übergänge „Buchen“ und „Stornieren“ |
| Anmeldung | Use-Case „Mit Hochschulkonto anmelden“ | bedingte Aktion „Mit Hochschulkonto anmelden“ | Klasse `Hochschulkonto` | — |
| iCal-Datei | Bestätigung und separater Download | Bestandteil der Bestätigung | — | — |
| Warteliste | erweiternder Use-Case | alternativer Ablauf ohne Buchung | — | — |
| Absage | Use-Case „Sprechstunde absagen“ | — | — | Übergänge nach `Abgesagt` |

### Wo passt es nicht zusammen?

- Die Warteliste kommt im Use-Case- und Aktivitätsdiagramm vor, aber nicht im Klassendiagramm.
- Sperren und Freigeben kommen im Zustandsdiagramm vor, jedoch nicht als Use-Cases.
- Die iCal-Datei wird beim Buchen automatisch mit der Bestätigung verschickt und zusätzlich als separater Download angeboten. Die beiden Möglichkeiten sind nicht näher miteinander verknüpft.
- Für dieselbe fachliche Rolle werden die Bezeichnungen „Lehrende“, „Lehrperson“ und „Studentin“ beziehungsweise „Studierende“ verwendet.
- Die Benachrichtigung der Lehrperson beim Buchen war zunächst nur im Aktivitätsdiagramm vorhanden; sie wurde im Use-Case-Diagramm ergänzt.

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** In `usecase.puml` die Use-Cases „Sprechstunde in 15-Minuten-Zeitfenster teilen“ und „Zeitfenster buchen“; in `aktivitaet.puml` der Titel sowie alle Aktionen und Bedingungen mit „Zeitfenster“; in `klassen.md` die Klasse `Zeitfenster` und ihre beiden Beziehungen; in `zustand.md` der Titel und der modellierte Gegenstand des gesamten Diagramms. Für eine durchgängig konsistente Umbenennung müssten außerdem die Überschrift sowie alle Regeln mit „Zeitfenster“ in `klassen-regeln.md` angepasst werden. `fall.md` ist die vorgegebene Fallbeschreibung und bleibt unverändert; die Überschrift dieses Abschnitts in `vergleich.md` beschreibt die mögliche Umbenennung und wird daher nicht ersetzt.
