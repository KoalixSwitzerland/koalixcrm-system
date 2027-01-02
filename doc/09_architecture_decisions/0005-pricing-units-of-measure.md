# ADR-0005: Preisgestaltung und Maßeinheiten

## Status
Accepted

## Context

Die bestehenden Modelle `ProductPrice` und `customer_group_transform` implementieren eine
zeitgebundene Preislogik mit Parteigruppen-Umrechnungsfaktoren und sind funktionsfähig. Sie
decken jedoch weder produktspezifische Einheitenkonversionen (z. B. Verkaufseinheit Stück ↔
Lagereinheit Karton à 12) noch eine explizite Preislistenstruktur für Kanal- oder
Kundensegmentierung ab. Der Katalog-Backbone ist in ADR-0003 definiert; das vorliegende ADR legt
fest, wie Preis- und Einheitenlogik auf `Product` aufsetzen.

## Decision

`ProductPrice` ist der zeitgebundene Preis einer `ProductVariant` (ADR-0021). `PriceList` gruppiert Preise nach
Kanal oder Kundensegment, `customer_group_transform` rechnet zwischen Parteigruppen um, und
`UnitOfMeasureConversion` ist die einzige Einheitenumrechnung je Produkt für Preise und Lager.

## Why

Eine Preisstruktur aus zeitgebundenen Preisen, Preislisten und Parteigruppen-Faktoren deckt Kanal- und
Segmentpreise ohne Regelwerk ab. Eine einzige Umrechnungstabelle hält Preis und Bestand desselben Produkts auf
demselben Verhältnis.

## Alternatives Considered

- **Komplette Neuentwicklung der Preislogik** — abgelehnt: die bestehenden Modelle sind
  funktionsfähig; ein vollständiger Ersatz verursacht Datenmigrations- und Testaufwand ohne
  architektonischen Mehrwert.
- **Zwei Umrechnungstabellen, je eine für Preis und Lager** — abgelehnt: der Betreiber pflegt dasselbe Verhältnis
  zweimal und in entgegengesetzter Leserichtung.
- **Datenbank-Constraint gegen überlappende Preise (PostgreSQL `EXCLUDE`)** — abgelehnt: nicht auf SQLite
  verfügbar, und übernommene Überlappungen aus 1.14 bleiben gültig.
- **Einheitenkonversionen global in `core.Unit` statt produktspezifisch** — abgelehnt: die
  Konversionsrate (z. B. Stück ↔ Karton) ist produktspezifisch und variiert je Hersteller und
  Verpackungsform; eine globale Konversionstabelle erfasst diese Varianz nicht korrekt.

## Consequences

### Positive
- Vertrags- und Buchhaltungsmodule lesen Preise über eine Preisauflösung.
- `PriceList` ermöglicht explizite Kanal- und Kundensegment-Preisgestaltung ohne Ad-hoc-Filterlogik
  in den API-Consumern.
- Eine Umrechnung je Produkt gilt für Preisauflösung und Lagerbuchung.

### Negative
- `ProductPrice` und `customer_group_transform` tragen Legacy-Feldnamen; eine Umbenennung erfordert
  Datenmigration.
- Die drei Preisebenen und ihr Vorrang sind in der Preisauflösung zu implementieren.
- Aus 1.14 übernommene Faktoren mit zwei Nachkommastellen sind als Mengenfaktor ungenau, bis der Betreiber sie
  korrigiert; eine Korrektur ändert die umgerechneten Preise.
- Die REST-Ressource `unit-transforms` entfällt mit v2.0.0.

---

## Drei-Ebenen-Preisvorrang

Die Preisauflösung für Variante, Datum, Partei, Einheit und Währung folgt dieser geordneten Priorität
(höchste zuerst):

1. **`ProductPrice` einer anwendbaren `PriceList`.**
2. **`ProductPrice` ohne `PriceList`** — der workspace-weite Standardpreis; gilt, wenn Ebene 1 keinen gültigen
   Preis liefert.
3. **`customer_group_transform`-Faktor** — wirkt auf den unter 1 oder 2 ermittelten Basispreis.

Die Preisauflösung ist eine reine Funktion ohne Seiteneffekte.

### Anwendbare Preise

1. **Nur die Variante.** Es zählen ausschliesslich Preise der Variante, nie Preise anderer Varianten des
   Produkts.
2. **Anwendbare Preislisten.** Eine Liste ist anwendbar, wenn sie ein Kundensegment trägt, die Partei des Belegs
   Mitglied davon ist und die Liste keinen Kanal trägt. Alle anwendbaren Listen bilden gemeinsam Ebene 1.
3. **Bedingungen am Preis.** Datum im Gültigkeitszeitraum, Währung und Einheit umrechenbar, Kundengruppe des
   Preises erfüllt.
4. **Kleinster Preis.** Innerhalb einer Ebene gilt der kleinste umgerechnete Preis.
5. **Richtung der Einheit.** Für eine Preiseinheit `P` und eine Positionseinheit `E` ist der Preis je `E` gleich
   dem Preis je `P` mal der Anzahl `P` je `E`:

   | Gespeicherte Umrechnung | Preis je `E` | Gilt |
   |---|---|---|
   | keine nötig (`P = E`) | Preis | immer |
   | `E → P` mit Faktor `f` | Preis × `f` | immer |
   | `P → E` mit Faktor `f` (Kehrrichtung) | Preis / `f` | wenn die Ebene nach den beiden Zeilen darüber keinen anwendbaren Preis hat |

### Gültige Preise

1. **Abgelehnte Werte.** Negativer Betrag, Ende vor Beginn, Überschneidung mit einem Preis gleicher Variante,
   Liste, Kundengruppe, Einheit und Währung.
2. **Nur bei Änderung.** Geprüft wird beim Anlegen und Ändern eines Preises; ein unveränderter Bestandspreis
   bleibt gültig.
3. **Gleichzeitigkeit.** Der Schreibzugriff belegt zuerst die Zeile der Variante (ADR-0011,
   Gleichzeitigkeit) und prüft dann. Preise desselben Admin-Formulars prüft das Formular gegeneinander.
4. **Ein Ort.** REST und Django-Admin rufen dieselbe Prüfung in der App `products` auf.

---

## Preis- und Einheitenentitäten

**`ProductPrice`** (workspace-scoped) — zeitgebundener Preis mit FK auf `ProductVariant`.

**`customer_group_transform`** (workspace-scoped) — Umrechnungsfaktoren für Parteigruppen je Produkt;
referenziert `PartyGroup` (ADR-0001).

**`UnitOfMeasureConversion`** (workspace-scoped) — Umrechnung je Produkt mit FK auf `Product` und `core.Unit`.
Faktor `f` einer Zeile `A → B`: 1 `A` entspricht `f` `B`. Die Kehrrichtung ist `1/f` und wird als Division durch
`f` gerechnet.

**`PriceList`** (workspace-scoped) — gruppiert `ProductPrice`-Einträge nach Kanal oder Kundensegment.

### Überführung der Preisfaktoren aus `core.UnitTransform`

Eine Datenmigration überträgt die Zeilen in `UnitOfMeasureConversion`, danach entfällt `core.UnitTransform`
samt REST-Ressource, Admin-Inline und API-Client. Ein Preisfaktor ist der Kehrwert des Mengenfaktors derselben
Richtung; die Migration vertauscht darum die Einheiten und übernimmt die Zahl ohne Rechnung und Rundung:

| `UnitTransform` | `UnitOfMeasureConversion` |
|---|---|
| `from_unit = P`, `to_unit = E`, Faktor `f` (Preis je `E` = Preis je `P` × `f`) | `from_unit = E`, `to_unit = P`, Faktor `f` |

- Der Workspace ist der des Produkts.
- Zeilen mit Faktor ≤ 0 oder gleicher Quell- und Zieleinheit entfallen.
- Von mehreren Zeilen desselben Produkts und Einheitenpaars gilt die mit der kleinsten ID.
- Die Migration listet ausgelassene Zeilen, abweichende Doppel und Faktoren, die nicht zu ihrer Gegenrichtung
  passen. Beide Richtungen eines Paars bleiben gespeichert, damit jeder Preis gleich bleibt.

---

## Workspace-Scoping-Matrix

| Entität                    | Scoping   |
|----------------------------|-----------|
| `ProductPrice`             | workspace |
| `customer_group_transform` | workspace |
| `UnitOfMeasureConversion`  | workspace |
| `PriceList`                | workspace |

Workspace-scoped Entitäten erben den `WorkspaceScopedModel`-Mechanismus aus ADR-0001.

---

## Lizenzbeschränkung

Dieses Modell lebt vollständig im Open-Source-Backend (`/app/koalixcrm`), das als PyPI-Wheel und
Docker-Image ausgeliefert wird. Es enthält keinen Quantalq-proprietären Inhalt. Das
REST-API-Integrationsprotokoll zwischen dem Open-Source-Backend und dem geschlossenen
Next.js-Frontend (ADR-0002) bleibt die einzige Kommunikationsbrücke.

---

## Abhängigkeiten zu bestehenden ADRs

**ADR-0001 (Kontakt- und Partei-Datenmodell):** `customer_group_transform` referenziert
`PartyGroup` (ehemals `CustomerGroup` gemäß ADR-0001).

**ADR-0002 (Admin-UI-Framework):** Preislisten und Einheitenkonversionen sind über DRF-Endpunkte
exponiert; keine direkte Modell-Referenz im Frontend.

**ADR-0003 (Produkt-Katalog-Backbone):** `UnitOfMeasureConversion` trägt einen FK auf `Product`.

**ADR-0021 (Produkt-Variantengranularität):** `ProductPrice` trägt einen FK auf `ProductVariant`.

**ADR-0027 (Preisberechnung beim Schreiben):** bestimmt Zeitpunkt und Rundung; die Preisauflösung kommt von hier.

## Changelog
- 2027-01-01: Preis an der Variante, anwendbare Preislisten, Ablehnung ungültiger Preise, `UnitOfMeasureConversion` als einzige Einheitenumrechnung mit Überführung von `core.UnitTransform`.
- 2026-05-03: Erstentscheidung. Herausgelöst aus dem vormaligen omnibus ADR-0003
  (Produkt-Katalog-Domänenmodell).
- 2026-05-03: Drei-Ebenen-Preisvorrang ratifiziert (zuvor dokumentierte Annahme in REQ-0012).
- 2026-06-28: Amendment — `ProductPrice` FK auf `ProductVariant` (statt `Product`) per
  ADR-0021 (siehe unten).

---

## Amendment 2026-06-28 — `ProductPrice` FK → `ProductVariant` (ADR-0021)

`ProductPrice` trägt einen FK auf `ProductVariant`; `UnitOfMeasureConversion` trägt einen FK auf `Product`. Die
Regeln stehen unter „Drei-Ebenen-Preisvorrang“ und „Preis- und Einheitenentitäten“.
