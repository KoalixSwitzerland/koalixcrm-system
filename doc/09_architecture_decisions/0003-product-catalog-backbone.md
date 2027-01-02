# ADR-0003: Produkt-Katalog-Backbone

## Status
Accepted

## Context

`koalixcrm.products` enthält heute vier Modelle: `ProductType` (Stammdaten eines Katalogeintrags
mit Titel, interner Nummer, Einheit und Steuer), `Product` (eine semantisch leere
Identifier-Hülle mit FK auf `ProductType`), `ProductPrice` (zeitgebundener Preis) und
`customer_group_transform` (Umrechnungsfaktoren für Parteigruppe, Einheit und Währung). Für eine
Multi-Tenant-Plattform mit 10 000+ SKUs über mehrere Branchen (Dienstleistungen, Handelsware,
Fertigung) fehlen Varianten, Mehrsprachigkeit, Medien und ein strukturiertes Lifecycle-Management.
Das bestehende `ProductType`/`Product`-Splitmodell löst dieses Problem nicht, da `Product` keinen
eigenen semantischen Inhalt trägt.

## Decision

`ProductType` wird zu `Product` umbenannt und übernimmt die Rolle des kanonischen Katalogobjekts.
Das bisherige leere `Product`-Modell entfällt; seine Identifikationsfunktion geht auf
`ProductVariant` über. Ergänzend werden `ProductFamily`, `ProductTranslation` und `ProductMedia`
eingeführt. Das `kind`-Enum klassifiziert das Produkt als `SERVICE`, `TRADING_GOOD`,
`MANUFACTURED_GOOD`, `KIT` oder `RAW_MATERIAL`.

## Why

Nur ein einziges, klar benanntes Stammdatenobjekt (`Product`) mit einem maschinenlesbaren
`kind`-Enum ermöglicht es, Klassifizierung (ADR-0004), Preislogik (ADR-0005), Stücklisten
(ADR-0006) und Dienstleistungsprofil (ADR-0007) typsicher am selben Ankerpunkt zu befestigen,
ohne branchenspezifische Unterklassen oder separate Modelle pro Produktkategorie einzuführen.

## Alternatives Considered

- **Je eine `Product`-Unterklasse pro Branche oder Produktkategorie** — abgelehnt: erfordert
  Schema-Änderungen und Code-Deploys pro Branche, skaliert nicht in einer Multi-Tenant-Umgebung,
  verletzt den Grundsatz, dass das Backend als PyPI-Wheel installierbar bleibt und keinen
  Quantalq-eigenen Inhalt enthält.
- **Beibehaltung des `ProductType`/`Product`-Splitmodells** — abgelehnt: `Product` als leere
  Hülle ohne eigene Bedeutung erhöht den Entwickler-Overhead und verdeckt die eigentliche
  Domänensemantik.

## Consequences

### Positive
- Ein einziges kanonisches Katalogobjekt (`Product`) als Ankerpunkt für alle nachgelagerten ADRs
  (ADR-0004 bis ADR-0008).
- Das `kind`-Enum erlaubt typsichere Verzweigungen in Klassifizierung, Stücklisten und
  Dienstleistungsprofil, ohne polymorphe Modellhierarchien einzuführen.
- `ProductVariant` übernimmt die SKU-Identifikation sauber; `ProductFamily` gruppiert
  Varianten einer Linie.
- Mehrsprachigkeit (`ProductTranslation`) und Medien (`ProductMedia`) sind als separate,
  schlanke Tabellen von den Stammdaten entkoppelt.

### Negative
- Die Umbenennung `ProductType` → `Product` erfordert eine Datenmigration und bricht bestehende
  FK-Referenzen aus `contracts` und `accounting` auf die `crm_producttype`-Tabelle (siehe
  OQ-0002).
- Das neue Modell ist umfangreicher als das bisherige; Onboarding neuer Entwickler erfordert
  Kenntnis der Backbone-Entitäten und ihrer Beziehungen.

---

## Backbone-Entitäten

**`Product`** (workspace-scoped) trägt: `product_type_identifier` (Artikelnummer, optional), `title`,
`kind`-Enum `{SERVICE, TRADING_GOOD, MANUFACTURED_GOOD, KIT,
RAW_MATERIAL}`, `lifecycle_status`, `base_uom` (FK `core.Unit`), `tax_class` (FK `core.Tax`),
`brand` sowie Audit-Felder.

**`ProductFamily`** (workspace-scoped) gruppiert `Product`-Objekte einer Linie.

**`ProductVariant`** (workspace-scoped) ist die verkaufbare SKU mit FK auf `Product`; sie trägt `sku`, `gtin`,
`mpn` und die physischen Maße (ADR-0021).

**`ProductTranslation`** (workspace-scoped) speichert mehrsprachige Bezeichnung,
Kurzbeschreibung und Langbeschreibung je Sprach-Code.

**`ProductMedia`** (workspace-scoped) verwaltet Bilder, Datenblätter und Zertifikate als
Verweise auf den S3/MinIO-Objektspeicher. Der `media_type`-Enum kennt genau die Werte
`image`, `datasheet` und `certificate`; andere Werte werden vom System abgewiesen.

---

## Lifecycle-Status-Werte

`Product.lifecycle_status` kennt genau die Werte `DRAFT`, `ACTIVE`, `DISCONTINUED`, `ARCHIVED`
und `EXTERNAL_ONLY`. Die erlaubten Übergänge sind:

- `DRAFT` → `ACTIVE`
- `DRAFT` → `EXTERNAL_ONLY`
- `ACTIVE` → `DISCONTINUED`
- `DISCONTINUED` → `ARCHIVED`

Die Übergänge `ARCHIVED` → `ACTIVE`, `DISCONTINUED` → `DRAFT` und `EXTERNAL_ONLY` → jeder
andere Wert sind nicht erlaubt.

`EXTERNAL_ONLY` bezeichnet Produkte, die von einer Werkstatt oder einem Servicebetrieb
gewartet oder repariert werden, ohne dass das Produkt im eigenen Katalog verkauft oder gelagert
wird. Ein typisches Beispiel ist ein Einzelmodell, das ein Kunde zur Reparatur einliefert und
das ausschließlich als Fremdeinheit (`SerialUnit` mit `Product.lifecycle_status = EXTERNAL_ONLY`)
verwaltet wird. Der `lifecycle_status = EXTERNAL_ONLY`-Wert wahrt die Invariante, dass jede
`SerialUnit` über ihre Variante zu einem `Product` gehört, ohne einen vollständigen Katalogstammsatz zu erzwingen.

---

## Übersetzungs-Fallback-Kette

Fordert ein API-Consumer eine Produktbezeichnung in einer Sprache an, für die keine
`ProductTranslation` existiert, wendet das System die folgende dreistufige Kette an:

1. Übersetzung der workspace-weit konfigurierten Fallback-Sprache.
2. Erste vorhandene Übersetzung des Produkts (beliebige Sprache, deterministisch nach
   `language_code` geordnet).
3. Leerer String für alle Textfelder; das Produkt-Objekt selbst wird nicht unterdrückt.

---

## Workspace-Scoping-Matrix

| Entität              | Scoping   |
|----------------------|-----------|
| `Product`            | workspace |
| `ProductFamily`      | workspace |
| `ProductVariant`     | workspace |
| `ProductTranslation` | workspace |
| `ProductMedia`       | workspace |

Workspace-scoped Entitäten erben den `WorkspaceScopedModel`-Mechanismus aus ADR-0001.

---

## Lizenzbeschränkung

Dieses Modell lebt vollständig im Open-Source-Backend (`/app/koalixcrm`), das als PyPI-Wheel und
Docker-Image ausgeliefert wird. Es enthält keinen Quantalq-proprietären Inhalt. Das
REST-API-Integrationsprotokoll zwischen dem Open-Source-Backend und dem geschlossenen
Next.js-Frontend (ADR-0002) bleibt die einzige Kommunikationsbrücke; kein Domänen-Code darf
direkt in den Frontend-Build importiert werden.

---

## Abhängigkeiten zu bestehenden ADRs

**ADR-0001 (Kontakt- und Partei-Datenmodell):** Workspace-scoped Entitäten erben den in ADR-0001
definierten `WorkspaceScopedModel`+`WorkspaceScopedViewSetMixin`-Mechanismus.

**ADR-0002 (Admin-UI-Framework):** Das Next.js-Frontend greift ausschließlich über DRF-Endpunkte
auf Backbone-Entitäten zu; keine direkte Python-Modell-Referenz im Frontend.

**ADR-0004 (Klassifizierung & Attribute)** baut auf `Product` und dem `kind`-Enum auf.

**ADR-0005 (Preise & Einheiten)** referenziert `Product` als Ankerpunkt für `ProductPrice` und
`UnitOfMeasureConversion`.

**ADR-0006 (Beschaffung & Stücklisten)** nutzt `Product` mit `kind = MANUFACTURED_GOOD` als
Ausgangspunkt für `BillOfMaterials`.

**ADR-0007 (Dienstleistungsprofil)** verknüpft `ServiceProfile` 1:1 mit `Product` wo
`kind = SERVICE`.

**ADR-0008 (Digital Product Passport)** hängt `ProductPassport` per 1:1-FK an `Product`.

## Changelog
- 2027-01-01: Einweg-Upgrade mit Sicherung (ADR-0026) ist der gültige Weg; Felder von Produkt und Variante im Haupttext gemäss ADR-0021.
- 2026-05-03: Erstentscheidung. Herausgelöst aus dem vormaligen omnibus ADR-0003
  (Produkt-Katalog-Domänenmodell).
- 2026-05-03: `lifecycle_status`-Enum-Werte und erlaubte Übergänge ratifiziert
  (zuvor dokumentierte Annahme in REQ-0005). `media_type`-Enum-Werte ratifiziert
  (zuvor dokumentierte Annahme in REQ-0004). Übersetzungs-Fallback-Kette ratifiziert
  (zuvor dokumentierte Annahme in REQ-0003).
- 2026-05-03: `lifecycle_status = EXTERNAL_ONLY` als fünfter Enum-Wert ergänzt. Ermöglicht
  Reparatur-/Servicebetrieb für Fremdeinheiten ohne vollständigen Katalogstammsatz; wahrt die
  Invariante, dass jede `SerialUnit` einen `Product`-FK trägt (ADR-0012, ADR-0015).
- 2026-05-05: Amendment — Layer-1-Felder des Minimal Core Product ergänzt (siehe unten).
- 2026-06-27: Amendment — Migrationsstrategie ProductType → Product als v2.0.0-Schnitt per `SeparateDatabaseAndState` ratifiziert; Standard-`kind` `TRADING_GOOD` für migrierte Zeilen festgelegt. Schließt OQ-0002 und OQ-0008.
- 2026-06-28: Amendment — Topologie und Schlüsselung per ADR-0021 korrigiert (siehe unten).

---

## Amendment 2026-06-28 — Topologie und Schlüsselung (ADR-0021 ist die autoritative Quelle)

ADR-0021 korrigiert zwei Ungenauigkeiten in der ursprünglichen Backbone-Beschreibung dieses ADR
und ist die autoritative Quelle für alle Fragen der 3-Ebenen-Topologie und Feldschlüsselung.

### Korrektur 1 — Was `ProductFamily` gruppiert

`ProductFamily` gruppiert `Product`-Objekte. Ein `Product` gehört zu höchstens einer `ProductFamily`; ein
`Product` ohne `ProductFamily` ist ein gültiger Zustand.

### Korrektur 2 — FK-Richtung von `ProductVariant`

`ProductVariant` trägt einen FK auf `Product`. Jedes `Product` besitzt ≥1 `ProductVariant`.

### Korrektur 3 — Schlüsselung handels- und logistikspezifischer Felder

`sku`, `gtin`, `mpn`, `weight_kg` und `dimensions_*` leben auf `ProductVariant`; `kind`, `brand`,
`ClassificationNode`-Verknüpfung, `ServiceProfile`, `BillOfMaterials`, `ProductPassport` und `country_of_origin`
auf `Product`. Der kanonische Schlüssel `koalix.weight_kg` liest die Spalte der Variante.

---

## Amendment 2026-05-05 — Layer-1-Felder des Minimal Core Product

Die folgenden Felder sind direkte Spalten (Layer 1 im Schichtenmodell nach ADR-0004 Amendment 2026-05-05 und
ADR-0018). Sie sind stets vorhanden, lizenzfrei und unabhängig von jeder Layer-3-Klassifizierung.

| Feld                  | Ebene            | Typ                     | Pflicht | Hinweis                                     |
|-----------------------|------------------|-------------------------|---------|---------------------------------------------|
| `weight_kg`           | `ProductVariant` | decimal (≥ 0)           | nein    | Bruttogewicht; `koalix.weight_kg` (ADR-0018) |
| `dimensions_length_m` | `ProductVariant` | decimal (≥ 0)           | nein    | Länge in Metern                             |
| `dimensions_width_m`  | `ProductVariant` | decimal (≥ 0)           | nein    | Breite in Metern                            |
| `dimensions_height_m` | `ProductVariant` | decimal (≥ 0)           | nein    | Höhe in Metern                              |
| `manufacturer_party`  | `Product`        | FK `core.Party` (null.) | nein    | Hersteller (ADR-0001)                       |
| `country_of_origin`   | `Product`        | string ISO 3166-1 α-2   | nein    | `koalix.country_of_origin` (ADR-0018)       |

Die Felder der Backbone-Definition sowie mehrsprachige Bezeichnung und Beschreibung über `ProductTranslation`
sind ebenfalls Layer-1-Felder.

---

## Amendment 2026-06-27 — Migrationsstrategie ProductType → Product (schließt OQ-0002 und OQ-0008)

### Einordnung: Rename und App-Verlagerung, kein Modell-Split

OQ-0002 framte die Umbenennung als FK-Bruch. Die Umbenennung ist eine RENAME + APP-RELOCATION,
kein Modell-Split: das datentragende Modell (`ProductType` — trägt Titel, interne Nummer,
Einheit, Steuer) behält dieselben Primärschlüssel und dieselben Zeilen. In-Datenbank-FK-Constraints
aus `contracts` und `accounting` folgen der Umbenennung automatisch; kein zeilenweises Umschreiben
von FK-Werten ist erforderlich. Was real bricht, sind Code- und Namenreferenzen, nicht Daten.

### Gewählte Strategie: v2.0.0-Schnitt per `SeparateDatabaseAndState`

Die Umbenennung ist eine Django-Migration via `SeparateDatabaseAndState`. Die State-Operationen benennen
`crm.ProductType` → `products.Product` um und verlagern das Modell in die `products`-App; die Datenbankoperation
ist ein `ALTER TABLE crm_producttype RENAME TO products_product`. Primärschlüssel bleiben unverändert;
FK-Constraints aus `contracts` und `accounting` folgen automatisch.

Das leere `Product`-Hüllenmodell entfällt im selben Migrationsschritt.

Das Upgrade von 1.14.x ist ein Einweg-Upgrade mit Sicherung (ADR-0026, REQ-0038 bis REQ-0044); der Rückweg ist
die Wiederherstellung der Sicherung. Die Änderung ist ein BREAKING v2.0.0-Schnitt: Identifier und
API-Ressourcenpfad `producttype` → `product`. Ein paralleler Betrieb beider Modelle besteht nicht.

**Alternativen, die abgelehnt wurden:**

- **Shadow-FK-Dual-Stack analog ADR-0001 §6** — abgelehnt: er ist für einen Modell-Split gerechtfertigt; bei
  einem Rename verlängert er die Koexistenz ohne Nutzen.
- **Neue Tabelle anlegen, Daten kopieren, alte droppen** — abgelehnt: setzt geänderte Primärschlüssel voraus und
  trägt das höchste Datenverlustrisiko.
- **Rückwärtsmigration als Rückweg** — abgelehnt: die Migrationen von v2.0.0 löschen Legacy-Tabellen und
  -Spalten.

### Code-seitige Bruchstellen (nicht Daten)

In derselben PR, die die Migration enthält, sind folgende Code-seitige Bruchstellen zu
adressieren: Python-Imports und String-FK-Referenzen der Form `'crm.ProductType'`; etwaiges
Raw-SQL oder externe Integrationen, die `crm_producttype` per Tabellenname referenzieren; sowie
die öffentliche REST-Ressourcenpfad-Umbenennung (`producttype` → `product`). Der Legacy-Pfad
kann für eine begrenzte Frist als read-only Deprecation-View erhalten bleiben (analog ADR-0001
§7 Neutral).

### Standard-kind für migrierte Zeilen: `TRADING_GOOD` (schließt OQ-0008)

Der Standardwert für `kind` bei allen migrierten `ProductType`-Zeilen ist `TRADING_GOOD`. Das
`kind`-Feld ist gemäß ADR-0019 / REQ-0001 AC-1 Pflichtfeld; ein `Product` ohne `kind` wird vom
System abgewiesen, daher ist `null` keine Option. `TRADING_GOOD` ist der am wenigsten
einschränkende Wert: er erfordert weder ein `ServiceProfile` noch eine `BillOfMaterials`-Stückliste
und impliziert keinen BOM; Lagerbestand ist erlaubt. Da das ADR-0019-Sperr-Set für frisch
migrierte Zeilen leer ist (keine abhängigen Objekte vorhanden), bleibt `kind` nach der Migration
frei korrigierbar — Betreiber reklassifizieren Einträge ohne Sperrwirkung. Der Standardwert wird
in der Migrations-Dokumentation festgehalten (REQ-0007 AC-4).

### Verifikationspunkte (Umsetzungs-Verifikation, kein Architektur-Offenpunkt)

Folgende Punkte sind am Code zu verifizieren, bevor die Migration ausgeliefert wird; sie stellen
Umsetzungs-Verifikation dar und keinen neuen Architektur-Offenpunkt:

(a) Referenzieren `contracts` und `accounting` das datentragende Modell (`ProductType`) oder die
leere `Product`-Hülle? (b) Welche eingehenden FK-Referenzen auf die leere Hülle sind auf
`ProductVariant` umzuhängen? (c) Gibt es Raw-SQL oder externe Referenzen auf den Tabellennamen
`crm_producttype`?
