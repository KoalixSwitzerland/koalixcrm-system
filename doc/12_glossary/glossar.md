# Glossar — KoalixCRM

Dieses Dokument definiert die im System verwendeten Domänenbegriffe verbindlich.
Nachgelagerte Anforderungen, Use Cases und ADRs verwenden die hier definierten Begriffe.

---

## Produktdomäne

**Artikelnummer**  
Optionale, je Workspace eindeutige Nummer eines `Product` (`product_type_identifier`). Geregelt durch
REQ-0001.

**AttributeDefinition**  
Metadaten-Eintrag, der ein einzelnes Attribut beschreibt: Datentyp, Validierungsregeln, Flags
(`is_required`, `is_localized`, `is_multivalued`) und Scope (`GLOBAL`, `WORKSPACE`, `INHERITED`).
Geregelt durch ADR-0004.

**AttributeGroup**  
Bündel thematisch zusammengehöriger `AttributeDefinition`-Einträge (z. B. „Nährwerte je 100 g").
Geregelt durch ADR-0004.

**AttributeSet**  
Workspace-scoped Verknüpfung zwischen einer Kombination aus `ClassificationNode` und/oder
`kind`-Enum und einer Menge von `AttributeGroup`-Einträgen. Bestimmt, welche Attribute ein
Produkt erbt. Geregelt durch ADR-0004.

**Basiseinheit**  
Die Einheit (`base_uom`) eines Produkts, in der sein Bestand geführt wird. Geregelt durch REQ-0021.

**Bestandsschlüssel**  
Kombination aus Workspace, Variante, Lagerplatz, Charge, Seriennummer, Eigentümerart und Eigentümer;
je Schlüssel gibt es genau eine Bestandszeile. Geregelt durch REQ-0019.

**BillOfMaterials (BOM)**  
Stückliste nach ISA-95 Part 2 für ein `Product` mit `kind = MANUFACTURED_GOOD`. Enthält eine
geordnete Liste von `BomItem`-Einträgen. Geregelt durch ADR-0006.

**BomItem**  
Einzelne Zeile einer `BillOfMaterials`: Komponenten-Produkt, Menge, Einheit, Ausschuss-Prozentsatz
und optionale Alternativkomponente. Geregelt durch ADR-0006.

**Classification**  
Globales Klassifizierungsschema (z. B. UNSPSC, eCl@ss, intern). Mehrere Schemata koexistieren.
Geregelt durch ADR-0004.

**ClassificationNode**  
Einzelner Knoten im hierarchischen Baum eines `Classification`-Schemas. Geregelt durch ADR-0004.

**customer_group_transform**  
Bestehendes Modell für Umrechnungsfaktoren nach Parteigruppe, Einheit und Währung. Referenziert
`PartyGroup` (ADR-0001). Geregelt durch ADR-0005.

**GTIN (Global Trade Item Number)**  
GS1-Artikelnummer mit 8, 12, 13 oder 14 Ziffern und Prüfziffer, gespeichert mit 14 Stellen an der
`ProductVariant`. Geregelt durch REQ-0002.

**kind**  
Enum-Feld auf `Product` mit den Werten `SERVICE`, `TRADING_GOOD`, `MANUFACTURED_GOOD`, `KIT`,
`RAW_MATERIAL`. Bestimmt, welche nachgelagerten Entitäten (`BillOfMaterials`, `ServiceProfile`)
an ein Produkt gebunden werden können. Geregelt durch ADR-0003.

**lifecycle_status**  
Status-Enum auf `Product` mit mindestens den Werten `DRAFT`, `ACTIVE`, `DISCONTINUED`, `ARCHIVED`.
Steuert, ob ein Produkt in neuen kommerziellen Dokumenten verwendet werden darf. Geregelt durch
ADR-0003, REQ-0005.

**Party**  
Gemeinsamer Supertyp für `Organization` und `Contact` gemäß UBL-2.3-Partei-Muster. Geregelt durch
ADR-0001.

**PartyGroup**  
Workspace-scoped Gruppierung von `Party`-Einträgen (ehemals `CustomerGroup`). Geregelt durch
ADR-0001. Wird von `customer_group_transform` (ADR-0005) referenziert.

**PriceList**  
Workspace-scoped Gruppierung von `ProductPrice`-Einträgen nach Kanal oder Kundensegment.
Geregelt durch ADR-0005.

**Product**  
Kanonisches Stammdatenobjekt des Produktkatalogs (`products.Product`). Trägt Artikelnummer
(`product_type_identifier`), Titel, `kind`, `lifecycle_status`, Basiseinheit und Steuerklasse. SKU, GTIN
und MPN trägt die `ProductVariant`. Geregelt durch ADR-0003 und REQ-0001.

**ProductAttributeDecimal / String / Enum / Bool / Reference / Int**  
Die sechs typisierten Wertetabellen des EAV-Systems. Jede trägt einen zusammengesetzten Index auf
`(product_id, attribute_definition_id)`. Geregelt durch ADR-0004.

**ProductClassification**  
Workspace-scoped M:N-Verknüpfung zwischen `Product` und `ClassificationNode`. Geregelt durch
ADR-0004.

**ProductFamily**  
Workspace-scoped Gruppierung aller Varianten einer Produktlinie. Geregelt durch ADR-0003.

**ProductMedia**  
Workspace-scoped Verweis auf ein Medienobjekt (Bild, Datenblatt, Zertifikat) im S3/MinIO-Speicher.
Liefert Presigned-URLs über die API. Geregelt durch ADR-0003.

**ProductPassport**  
Workspace-scoped JSONB-Vorhalter für EU-Digital-Product-Passport-Daten (1:1 mit `Product`).
Struktur wird durch ein Folge-ADR festgelegt. Geregelt durch ADR-0008.

**ProductPrice**  
Workspace-scoped zeitgebundener Preis einer `ProductVariant`, optional mit Preisliste und Kundengruppe.
Geregelt durch ADR-0005, ADR-0021 und REQ-0011.

**ProductSupply**  
Workspace-scoped Verknüpfung eines `Product` mit einem Lieferanten-`Party`
(`PartyRole.role_type = 'supplier'`). Trägt Lieferanten-SKU, Lieferzeit, MOQ, Einkaufspreis.
Geregelt durch ADR-0006.

**ProductTranslation**  
Workspace-scoped mehrsprachige Bezeichnung, Kurzbeschreibung und Langbeschreibung eines `Product`,
je Sprachcode (BCP-47). Geregelt durch ADR-0003.

**ProductVariant**  
Workspace-scoped verkaufbare SKU mit FK auf `Product`; jedes Produkt hat mindestens eine. Träger von
SKU, GTIN, Preis und Bestand. Geregelt durch ADR-0021 und REQ-0002.

**ServiceProfile**  
Workspace-scoped 1:1-Erweiterung von `Product` für `kind = SERVICE`. Trägt `billing_model`
(`fixed | hourly | subscription | tiered`), `default_duration`, `deliverable` und `sla_reference`.
Geregelt durch ADR-0007.

**SKU (Stock Keeping Unit)**  
Je Workspace eindeutiger Identifikator einer `ProductVariant`. Geregelt durch REQ-0002.

**Storno (Lagerbewegung)**  
Gegenbuchung, die eine Bewegung genau umkehrt und über `compensates` auf sie verweist. Geregelt durch
REQ-0021.

**UnitOfMeasureConversion**  
Workspace-scoped produktspezifischer Einheitenumrechnungsfaktor (z. B. Stück ↔ Karton à 12); 1 Einheit der Ausgangseinheit entspricht `Faktor` Einheiten der Zieleinheit.
Geregelt durch ADR-0005.

**WorkspaceScopedModel**  
Django-Basisklasse aus ADR-0001, die sicherstellt, dass tenant-eigene Daten automatisch nach
`request.active_workspace` gefiltert werden. Alle produktdomänen-internen Entitäten erben diesen
Mechanismus.

---

## Sicherheit und Lieferkette

**Schwachstellen-Gate**  
Prüfung der gebauten Images (ausgelieferte Images und Test-Images) mit Trivy bei jedem Pull Request nach
`develop`. HIGH/CRITICAL (CVSS ≥ 7.0) in Anwendungsbibliotheken blockieren den Merge, auch ohne behobene
Version; Betriebssystempakete werden berichtet; MEDIUM und LOW sind nicht Gegenstand. Ein wöchentlicher
Lauf prüft das aktuelle Release-Image und blockiert nie. Geregelt durch REQ-0029 bis REQ-0035.

**Ausnahmedatei (`.trivyignore.yaml`)**  
Die eine Datei im Repository-Wurzelverzeichnis, in der Ausnahmen vom Gate stehen; jeder Eintrag trägt eine
nicht leere `statement` und ein Ablaufdatum `expired_at`. Geregelt durch REQ-0031.

**Gemeinsamer Scan (Shared Scan)**  
Die Aktion, der wiederverwendbare Workflow, die `trivy.yaml`, das Skript für den lokalen Lauf und die
Prüfung der Ausnahmeeinträge im öffentlichen Repository `QuantalQ/quaq-tool-001-02-ci-workflows`, per
vollständigem Commit-SHA fixiert. Geregelt durch REQ-0032.

---

## Betrieb und Upgrade

**1.14-Datenbank**  
Datenbank, deren Migrationsprotokoll `crm` / `0059_auto_20240329_2207` und keine v2-Migration enthält.
Einzige unterstützte Upgrade-Quelle für v2.0.0. Geregelt durch REQ-0038.

**Upgrade-Gate**  
Prüfung, die jeden Schema-Eingriff an einer 1.14-Datenbank verweigert, solange die Umgebungsvariable
`KOALIXCRM_V1_BACKUP_CONFIRMED` nicht exakt den Wert `i-made-a-backup-before-upgrade-and-stored-it-safely`
trägt. Geregelt durch REQ-0039.

**v2-Migration**  
Zeile im Migrationsprotokoll (`django_migrations`) einer der Apps `core`, `contacts`,
`contract_object_management`, `products`, `reporting` oder `stock`. Geregelt durch REQ-0038.

**V1-Snapshot**  
Automatische Datenkopie der 1.14-Datenbank unmittelbar vor dem ersten Schema-Eingriff des Upgrades:
bei SQLite eine Kopie der Datenbankdatei (`<db>.v1.14-backup-<timestamp>.sqlite3`), bei PostgreSQL das
Schema `koalixcrm_v1_snapshot` mit den Daten aller Tabellen. Geregelt durch REQ-0040 und REQ-0041.

**Produktions-Settings-Modul**  
Das Modul `projectsettings.settings.production_docker_postgres_settings` im Repository; Standard-Settings-Modul
der Produktions-Images, ausschließlich über Umgebungsvariablen konfiguriert. Geregelt durch REQ-0047.

---

## Zugriffsdomäne

**Rolle**  
Aufgabenbezogener Rechtesatz, den eine Auth-Gruppe in genau einem Workspace hält. Die Rechte je Rolle und
Entität regelt REQ-0053.

**Dienstkonto**  
Nicht interaktives Konto der eigenen Dienste (`ServiceAccountGrant`). Es ist keine wählbare Rolle; seine
Rechte regelt REQ-0054.

---

## Buchhaltungsdomäne

**Belegbezug**  
Verweis einer Buchung auf genau eine Rechnung oder Gutschrift. Geregelt durch REQ-0057.

**Belegdatum**  
Erstellungsdatum einer Rechnung beziehungsweise Ausgabedatum einer Gutschrift; bestimmt Buchungsdatum und
Buchungsperiode. Geregelt durch REQ-0056.

**Buchungswährung**  
Die eine Währung, in der ein Workspace bucht. Geregelt durch REQ-0056.

**Offene-Posten-Konto**  
Aktivkonto eines Workspaces (`is_open_interest_account`), auf dem die Forderungen aus Belegen stehen.
Geregelt durch REQ-0055.

**Steuerkontozuordnung**  
Konten, die ein Workspace einem Steuersatz zuweist (`TaxAccountAssignment`). Geregelt durch REQ-0055.
