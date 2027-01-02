# UC-0015: Produktvariante auf einer Belegposition wählen

**ID:** UC-0015  
**Bezug:** [ADR-0021](../09_architecture_decisions/0021-produkt-variantengranularitaet-topologie-schluesselung-attributkaskade.md), [REQ-0060](../01_introduction_and_goals/requirements/REQ-0060.md), [REQ-0011](../01_introduction_and_goals/requirements/REQ-0011.md), [REQ-0012](../01_introduction_and_goals/requirements/REQ-0012.md)  
**Lizenzseite:** Open-Source-Backend (Datenmodell, Prüfung, API, Django-Admin); Closed-Source-Frontend (UI)

---

## Akteure
- **Primär:** Benutzer mit Schreibrecht auf Belege im aktiven Workspace
- **Rollen:** gemäss Berechtigungsmatrix ([REQ-0053](../01_introduction_and_goals/requirements/REQ-0053.md))
- **System:** KoalixCRM-Backend (DRF, Django-Admin), KoalixCRM-Frontend

## Vorbedingungen
- Ein nicht gebuchter Beleg existiert im aktiven Workspace.
- Das Produkt besitzt mindestens eine `ProductVariant` ([REQ-0002](../01_introduction_and_goals/requirements/REQ-0002.md) AC-6).

## Auslöser
Der Benutzer erfasst oder ändert eine Belegposition mit einem Produkt.

## Hauptablauf

```mermaid
flowchart TD
    A["Produkt in der Position wählen"] --> B{"Mehrere Varianten#63;"}
    B -- "Nein" --> C["System setzt die einzige Variante"]
    B -- "Ja" --> D["Benutzer wählt eine Variante"]
    C --> E["Beleg speichern"]
    D --> E
    E --> F["Position mit Variante und deren Preis anzeigen"]
```

```mermaid
sequenceDiagram
    actor U as "Benutzer"
    participant FE as "Oberfläche"
    participant BE as "Backend"

    U->>FE: Produkt wählen
    FE->>BE: Varianten des Produkts abfragen
    BE-->>FE: Varianten
    alt mehrere Varianten
        U->>FE: Variante wählen
    end
    FE->>BE: Position speichern (product_type, variant)
    alt Variante zulässig
        BE-->>FE: Position gespeichert
    else Variante fehlt oder gehört zu einem anderen Produkt
        BE-->>FE: HTTP 400 auf dem Feld variant
    end
```

## Alternativablauf A: Keine Variante gewählt
- Das Produkt hat mehrere Varianten und der Benutzer speichert ohne Auswahl.
- Das System speichert nichts und meldet am Feld der Variante, dass eine Auswahl nötig ist.

## Alternativablauf B: Folgebeleg
- Der Benutzer erzeugt aus dem Beleg einen Folgebeleg.
- Der Folgebeleg trägt je Position dieselbe Variante.

## Alternativablauf C: Kein Preis für die Variante
- Für die gewählte Variante gilt kein Preis.
- Die Meldung nennt die Variante; ein Preis einer anderen Variante erscheint nicht ([REQ-0011](../01_introduction_and_goals/requirements/REQ-0011.md) AC-4).

## Nachbedingungen
- Jede Position mit Produkt nennt genau eine Variante dieses Produkts.

## Behavioral Acceptance Criteria

### BAC-1: Auswahl
- [ ] Die Auswahl der Variante zeigt ausschliesslich Varianten des gewählten Produkts.
- [ ] Jeder Eintrag der Auswahl zeigt die SKU der Variante.
- [ ] Bei genau einer Variante ist diese nach der Produktwahl vorausgewählt oder beim Speichern gesetzt, ohne Eingabe des Benutzers.
- [ ] Ein Wechsel des Produkts verwirft die zuvor gewählte Variante.

### BAC-2: Anzeige
- [ ] Die gespeicherte Position zeigt Produkt und Variante.
- [ ] Eine Meldung zu einer fehlenden oder unzulässigen Variante steht am Feld der Variante; die Eingaben bleiben erhalten.

---

## Referenzen
- [REQ-0060](../01_introduction_and_goals/requirements/REQ-0060.md) — Variante auf der Belegposition
- [Glossar](../12_glossary/glossar.md) — `Product`, `ProductVariant`, SKU
