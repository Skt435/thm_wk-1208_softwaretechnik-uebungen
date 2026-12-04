# Klassendiagramm des Terminplaners

```mermaid
classDiagram
    direction LR

    class Person {
        <<abstract>>
    }

    class Hochschulkonto {
        +String kennung
        +String name
    }

    class Lehrperson {
        +String titel
    }

    class Studierende {
        +String studiengang
    }

    class Sprechstunde {
        +Date datum
        +Time beginn
        +Time ende
        +String ort
    }

    class Zeitfenster

    class Buchung {
        +DateTime buchungszeitpunkt
        +String anliegen
    }

    class Sekretariat {
        +String bezeichnung
        +String raum
    }

    Person <|-- Lehrperson
    Person <|-- Studierende
    Person "1" -- "1" Hochschulkonto : hat
    Lehrperson "1" -- "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : hat
    Studierende "1" -- "0..*" Buchung : tätigt
    Sekretariat "0..1" -- "1..*" Lehrperson : betreut
```
