---
id: ADR-0027
status: accepted
date: 2026-12-27
decision-makers: Product Owner KoalixCRM, dev-kxcrm-architect
jira:
conforms-to: ORG-BE-ADR-0001, ORG-BE-ADR-0002
addresses: REQ-0048, REQ-0049
---

# Preisberechnung beim Schreiben: ein expliziter Berechnungsschritt für REST-API und Django-Admin, in einer Transaktion

Gilt für das Open-Source-Backend (PyPI-Paket `koalix-crm` und Docker-Image), den PDF-Dienst
`koalixcrm-fop-service` und die mitgelieferten XSL-Vorlagen. Das Backend bleibt ohne die App `products` und ohne
Worker lauffähig. Das geschlossene Frontend erreicht die Preise ausschließlich über die öffentliche REST-API.
Verwandt: [UC-CS-03](../06_runtime_view/QQ_SD_Use_Case_ContractsSales.md),
[ADR-0005](0005-pricing-units-of-measure.md) (Preisauflösung),
[ADR-0022](0022-backend-architecture-org-binding.md),
[ADR-0026](0026-safeguarded-upgrade-from-1-14.md) (Upgrade von 1.14.x),
[ADR-0029](0029-accounting-per-workspace-and-document-booking.md) (Sperre gebuchter Belege, Steuersatz je
Workspace).

## Context and Problem Statement

Die Summen eines kommerziellen Belegs hängen von Feldern des Belegs (Partei, Währung, Rabatt) und von seinen
Positionen ab. Positionen haben eine eigene REST-Ressource; die Summen ändern sich also auch ohne Schreibzugriff
auf den Beleg. Buchhaltung, Admin-Listen und PDF-Export lesen die gespeicherten Werte.

Die Frage: Wo und wann berechnet das Backend die Preise, sodass Schreibzugriffe über REST und Admin dieselben,
widerspruchsfreien Summen hinterlassen und die REST-API eine reine CRUD-API bleibt?

## Decision Drivers

- Summen und Positionen stimmen nach jedem erfolgreichen Schreibzugriff überein.
- Der REST-Client ruft keine Berechnung auf.
- REST und Admin verhalten sich gleich, auch im Fehlerfall.
- Ein ausgestellter Beleg behält seine Beträge.
- Die vorhandene Rechenlogik (`contracts/models/calculations.py`) wird weiterverwendet.

## Considered Options

- **Expliziter Berechnungsschritt, den REST-ViewSets und Admin aufrufen** — gewählt.
- **Signale `post_save` und `post_delete` auf Beleg und Position** — rejected:
  - Die Berechnung speichert selbst Positionen und Beleg und löst sich erneut aus; das verlangt Sperrflags.
  - Ein Admin-Speichern mit n Positionen rechnet bis zu n+1 Mal, auf halb gespeicherten Ständen.
  - Django sendet die Signale nur für die konkrete Klasse; Beleg braucht je Untertyp eine Registrierung.
  - Die Signale feuern auch in Fixtures, Skripten und Testfactories und nicht bei `QuerySet.update`,
    `bulk_create` und `bulk_update`; der Auslöser ist damit zugleich zu breit und lückenhaft.
  - Ein fehlender Preis trifft erst nach dem Schreiben der Zeile auf; ohne umschließende Transaktion bleibt sie
    stehen.
- **Signal, das die Berechnung mit `transaction.on_commit` je Beleg einmal einplant** — rejected: die
  Berechnung läuft nach dem Commit, kann den Schreibzugriff nicht mehr ablehnen und braucht eine eigene
  Buchführung je Transaktion.
- **`save()` und `delete()` der Modelle überschreiben** — rejected: dieselbe Rekursion und Mehrfachberechnung wie
  bei Signalen, und `QuerySet.delete` und Kaskaden rufen `delete()` nicht auf.
- **Berechnung im Celery-Worker** — rejected: Antwort und Datenbank tragen bis zum Lauf des Workers veraltete
  Summen, und eine Installation ohne Worker berechnet nichts.
- **Berechnung beim Lesen, keine gespeicherten Beträge** — rejected: Beträge ausgestellter Belege folgen jeder
  Preisänderung im Katalog; Buchhaltung, Sortieren und Filtern brauchen gespeicherte Werte.
- **Datenbank-Trigger** — rejected: dupliziert die Preisauflösung in SQL je Datenbanksystem.
- **Eigener REST-Endpunkt zum Berechnen** — rejected: der Client trägt die Konsistenz, und die API ist keine
  reine CRUD-API.

## Decision Outcome

Ein Berechnungsschritt in der App `contracts` wird von den schreibenden REST-Methoden und vom Django-Admin
ausdrücklich aufgerufen und läuft in derselben Transaktion wie der Schreibzugriff. Er rechnet nur Belege im
Entwurfsstatus und lehnt einen Schreibzugriff ab, für den kein Preis anwendbar ist.

```mermaid
sequenceDiagram
    participant C as Client (REST oder Admin)
    participant W as ViewSet oder ModelAdmin
    participant P as Berechnungsschritt
    participant DB as Datenbank
    C->>W: Schreibzugriff auf Beleg oder Position
    W->>DB: Transaktion öffnen, Belegzeile schreibend belegen
    W->>W: Prüfung auf gebucht und festgeschriebene Beträge
    W->>DB: Zeile anlegen, ändern oder löschen
    W->>P: Beleg neu berechnen
    P->>DB: Positionen lesen, Preisfelder schreiben
    alt Preis fehlt
        P-->>W: Fehler
        W->>DB: Rollback
        W-->>C: Ablehnung mit Positionsnummer
    else Preise vollständig
        W->>DB: Commit
        W-->>C: Ressource mit berechneten Feldern
    end
```

### A. Ort und Auslöser

1. **Ein Berechnungsschritt.** Eine Funktion der App `contracts` nimmt einen Beleg und einen Preisstichtag,
   berechnet alle Positionen und die Belegsummen und baut auf der Rechenlogik in `calculations.py` auf. Sie
   schreibt ausschließlich die Preisfelder, `position_price_per_unit` der Positionen mit Katalogpreis, den
   verwendeten Steuersatz der Positionen (§15) und `last_modification` (`update_fields`). Kein Signal
   und kein `save()` eines Modells löst sie aus.
2. **Ausdrückliche Aufrufer.**

   | Schreibzugriff | REST | Django-Admin | Berechneter Beleg |
   |---|---|---|---|
   | Beleg anlegen, ändern | die sieben Beleg-ViewSets | `save_related` nach allen Inlines | dieser Beleg |
   | Position anlegen, ändern, löschen | ViewSet der Positionen | Inline, über den Beleg | Beleg der Position |
   | Beleg löschen | die sieben Beleg-ViewSets | Löschaktion | keiner |

3. **Gemeinsamer REST-Baustein.** Die Beleg-ViewSets und das Positions-ViewSet teilen ein Mixin, das Sperre,
   Schreibzugriff und Berechnung in dieser Reihenfolge ausführt und die Instanz vor der Antwort neu lädt.
4. **Position gehört zu einem Beleg.** `commercial_document` einer Position ist beim Ändern unveränderlich. Beleg
   und Position liegen im selben Workspace; sonst antwortet die API mit 400.
5. **Ableiten übernimmt Preise.** Ein aus einem Beleg erzeugter Folgebeleg übernimmt die Preisfelder von Beleg
   und Positionen sowie die Variante jeder Position unverändert; das Ableiten rechnet nicht.

   | Wert der Position | Verhalten im Folgebeleg |
   |---|---|
   | Einzelpreis | eingefroren: das Ableiten setzt `overwrite_product_price`, wenn die Quellposition einen `position_price_per_unit` trägt; spätere Berechnungen nehmen diesen Preis, nicht den Katalogpreis |
   | Steuersatz mit Produkt | **nicht eingefroren:** jede Berechnung des Folgebelegs nimmt den aktuellen Satz aus der Steuerklasse des Produkts, auch wenn `position_tax_rate` gesetzt ist |
   | Steuersatz mit Produkt in der Gutschrift zu einer Rechnung (`corrects_invoice`) | eingefroren: jede Berechnung nimmt den Satz, mit dem die Rechnungsposition berechnet ist (§15), solange die Position ihr Produkt behält |
   | Steuersatz ohne Produkt | `position_tax_rate` wird kopiert und gilt |

6. **Kein weiterer Auslöser.** Migrationen, Fixtures, Skripte, `QuerySet.update`, Massenoperationen und
   Änderungen an Preisliste oder Steuersatz berechnen nichts. Ein Skript, das Preise braucht, ruft den
   Berechnungsschritt selbst auf.
7. **Lokaler Dienst in Django.** Der Berechnungsschritt ist die Ausnahme der Transaktionsintegrität nach
   ORG-BE-ADR-0002, die dieses ADR erteilt: kein Worker ruft ihn auf, und er trägt den zugehörigen
   `Justification:`-Docstring.

### B. Festgeschriebene Beträge

8. **Offen nur im Entwurf.** Ein Beleg ist für einen Schreibzugriff offen, wenn er neu angelegt wird oder wenn
   sein Status vor **und** nach dem Zugriff ein Entwurfsstatus ist. Ein gebuchter Beleg ist nie offen, auch im
   Entwurfsstatus; was an ihm gesperrt ist, regelt ADR-0029 §23.

   | Belegart | Entwurfsstatus |
   |---|---|
   | Quotation | `I` |
   | Invoice, PaymentReminder, CreditNote, DespatchAdvice | `C` |
   | PurchaseOrder | `O` |
   | SalesOrder (ohne Status) | immer offen |

   Ein Zurücksetzen auf den Entwurfsstatus öffnet einen nicht gebuchten Beleg: Die folgenden
   Schreibzugriffe rechnen ihn.

9. **Offen heißt rechnen.** Jeder Schreibzugriff auf einen offenen Beleg oder seine Positionen berechnet den
   Beleg mit dem Tagesdatum als Preisstichtag.
10. **Sonst unveränderliche Preisgrundlage.** Ist der Beleg nicht offen, rechnet das System nicht und lehnt jede
    Änderung der Preisgrundlage ab: über REST mit 409, im Admin als schreibgeschützte Felder und
    Formularfehler.

    | Objekt | Preisgrundlage |
    |---|---|
    | Beleg | `party`, `currency`, `discount` |
    | Position | Anlegen, Löschen, `product_type`, `variant`, `quantity`, `unit`, `discount`, `overwrite_product_price`, `position_price_per_unit`, `position_tax_rate` |

    Alle anderen Felder, darunter der Status, bleiben änderbar.

### C. Atomarität und Nebenläufigkeit

11. **Eine Transaktion.** Schreibzugriff und Berechnung laufen in einer `transaction.atomic`; im Admin ist das die
    Transaktion der Änderungsansicht. Ein Fehler hinterlässt weder Zeilen noch Teilsummen.
12. **Sperre je Beleg.** Der erste Datenbankzugriff der Transaktion belegt die Zeile in
    `crm_commercialdocument` durch eine Aktualisierung ohne Wertänderung (ADR-0029 §30). Gleichzeitige
    Schreibzugriffe auf Positionen desselben Belegs und seine Buchung laufen nacheinander. Auf SQLite sperrt die
    Aktualisierung die ganze Datenbank bis zum Ende der Transaktion.

### D. Fehlender Preis

13. **Ablehnen.** Ist für eine Position kein Preis anwendbar, wird der gesamte Schreibzugriff abgelehnt.

    | Weg | Verhalten |
    |---|---|
    | REST | 400, Körper im DRF-Fehlerformat: `{"non_field_errors": ["Position <position_number>: <Grund>"]}` |
    | Admin | Die Formularprüfung des Positions-Inlines meldet denselben Grund an der Position; die Eingaben bleiben im Formular |

14. **Eine Preisprüfung.** Die Formularprüfung und der Berechnungsschritt verwenden dieselbe Preisauflösung.
    Den Fehler „kein Preis“ der Preisauflösung behandelt das System nur bei installierter App `products`.

### E. Preisfelder und REST-Vertrag

15. **Vier Felder an Beleg und Position.**

    | Feld | Art | Spalte im 1.14-Schema |
    |---|---|---|
    | `net_price` | gespeichert, berechnet | `last_calculated_price` |
    | `tax_amount` | gespeichert, berechnet | `last_calculated_tax` |
    | `gross_price` | `GeneratedField` der Datenbank (`db_persist=True`): `net_price + tax_amount` | keine |
    | `last_pricing_date` | gespeichert, berechnet | `last_pricing_date` |

    Die Werte der Position gelten vor dem Belegrabatt, die Werte des Belegs danach. Eine Position mit Produkt
    speichert zusätzlich den verwendeten Steuersatz (`calculated_tax_class`, Verweis mit Löschschutz).
16. **Nur lesen.** Alle vier Felder stehen in jeder Antwort und sind in jedem Serializer read-only; ein im
    Request gesendeter Wert bleibt ohne Wirkung. Den verwendeten Steuersatz nimmt ebenfalls kein Serializer
    entgegen. `position_price_per_unit` ist Eingabe bei
    `overwrite_product_price`, sonst schreibt ihn die Berechnung.
17. **Rundung.** Die Berechnung rundet `net_price` und `tax_amount` des Belegs je für sich mit `Currency.round`:
    kaufmännisch auf den Rundungsschritt der Währung, ein halber Schritt von null weg. `gross_price` ist die
    Summe der gerundeten Werte und wird nicht erneut gerundet.

### F. Folgen für Schema, Austauschformate und Upgrade

18. **Migration.** Eine Migration der App `contracts` benennt an beiden Tabellen die zwei Spalten um
    (`RenameField`) und fügt `gross_price` hinzu. Die Datenbank füllt `gross_price` für bestehende Zeilen; eine
    Datenmigration entfällt. Die Migration legt kein Modell an, deshalb verzeichnet
    `sync_split_migrations` sie nie vorab, und `migrate` führt sie bei Upgrades von 1.14.x und bei
    v2-Installationen aus.
19. **JSON und XML.** Die flachen und die `nested/`-Antworten, die DTOs in `contracts_api_py`, die DTOs des
    PDF-Dienstes und dessen XML tragen die Namen aus §15. `tax_summary` behält seine Schlüssel.
    Der Steuersatz in der Position und in `tax_summary` ist der verwendete; fehlt er, gilt der des Produkts, ohne
    Produkt `position_tax_rate`.
20. **XSL.** Die mitgelieferten Vorlagen lesen den Bruttobetrag aus `gross_price` und addieren nicht selbst.
21. **Upgrade-Anleitung.** `docs/migration-v1.14.0-to-v2.0.0.md` nennt die Umbenennungen für REST-Clients und
    eigene XSL-Vorlagen als Umschreiberegeln. Der Datenerhalt-Test aus ADR-0026 bildet die alten Spalten auf die
    neuen ab.

### G. Voraussetzung

22. **Preis je Variante.** Jede Position mit Produkt trägt eine Variante dieses Produkts (REQ-0060,
    [ADR-0021](0021-produkt-variantengranularitaet-topologie-schluesselung-attributkaskade.md)). Die
    Preisauflösung `resolve_price` liefert den Preis dieser Variante unter Beachtung der anwendbaren Preislisten
    ([ADR-0005](0005-pricing-units-of-measure.md)). Die Variante gehört zur Preisgrundlage (§10).

## Why

- **Ausdrücklicher Aufruf (§1 bis §3):** Nur die Stelle, die den ganzen Schreibzugriff kennt, rechnet genau
  einmal, nach allen Zeilen und innerhalb derselben Transaktion.
- **Entwurfsstatus als Grenze (§8 bis §10):** Ein ausgestellter Beleg behält die Beträge, die der Empfänger
  erhalten hat, und widerspricht seinen Positionen nie.
- **Eingefrorener Einzelpreis (§5):** Die Rechnung nennt den Preis, den das Angebot zugesagt hat.
- **Steuersatz der Gutschrift (§5):** Die Gutschrift nimmt die Steuer zurück, die auf der Rechnung steht.
- **Belegen durch Schreiben (§12):** Preisberechnung und Buchung schließen sich auf beiden Datenbanksystemen
  gegenseitig aus.
- **Ablehnen statt speichern (§13):** Ein gespeicherter Beleg mit unpassenden Summen ist für Client und Benutzer
  nicht von einem richtigen zu unterscheiden.
- **Erzeugte Spalte (§15):** `gross_price` ist sortier- und filterbar und kann von Netto und Steuer nicht
  abweichen, ohne eigenen Code.

## Consequences

- Good, because REST und Admin denselben Schritt nutzen und der Client nichts aufrufen muss.
- Good, because Tests den Berechnungsschritt direkt aufrufen und Factories keine Berechnung auslösen.
- Bad, because ein neuer Schreibweg den Berechnungsschritt selbst aufrufen muss; ein vergessener Aufruf fällt nur
  durch Tests auf.
- Bad, because ein abgelaufener Katalogpreis jeden Schreibzugriff auf einen Entwurf ablehnt, bis die Position
  einen Preis hat oder `overwrite_product_price` trägt.
- Bad, because ein Entwurf bei jeder Änderung für Positionen ohne `overwrite_product_price` die Katalogpreise
  des Tages erhält.
- Good, because ein Folgebeleg auch nach einer Preisänderung die Einzelpreise seiner Quelle trägt.
- Bad, because der Benutzer in einem Folgebeleg `overwrite_product_price` entfernt, um den Katalogpreis zu
  erhalten.
- Bad, because ein eingefrorener Einzelpreis beim Ändern von Währung, Einheit oder Partei des Folgebelegs
  unverändert bleibt und nicht umgerechnet wird.
- Bad, because ein geänderter Steuersatz eines Produkts im Entwurf eines Folgebelegs wirkt, ausgenommen die
  Gutschrift zu einer Rechnung; der Bruttobetrag weicht dann von der Quelle ab.
- Good, because Produkt und Einheit gegen Löschen geschützt sind, solange eine Position auf sie verweist; keine
  Löschung verändert die Positionen eines Belegs an der Berechnung vorbei.
- Bad, because ein mit fremdem Status angelegter Beleg keine Positionen mehr aufnimmt; Importe setzen den Status
  nach den Positionen.
- Bad, because REST-Clients, eigene XSL-Vorlagen und das Frontend die neuen Feldnamen übernehmen müssen.

## Confirmation

- Je REST-Ressource und im Admin prüft ein Test Anlegen, Ändern und Löschen: Summen und Positionen stimmen
  überein (§2).
- Ein Test leitet einen Beleg ab, ändert Katalogpreis und Steuersatz und prüft nach einem Schreibzugriff den
  gleichen Einzelpreis und den neuen Steuersatz; bei der Gutschrift zu einer Rechnung prüft er den Steuersatz der
  Rechnung (§5).
- Ein Test prüft je Belegart den Entwurfsstatus, die Ablehnung mit 409 und die unveränderten Beträge, auch für
  eine gebuchte Rechnung im Entwurfsstatus (§8 bis §10).
- Ein Test prüft, dass ein fehlender Preis 400 liefert und keine Zeile verändert (§11, §13).
- Ein Test gegen PostgreSQL schreibt zwei Positionen gleichzeitig und prüft die Summe (§12).
- Ein Test wechselt den Steuersatz des Produkts nach der Berechnung und prüft die Daten des PDF-Exports (§19).
- Ein Test prüft, dass `save()` eines Belegs oder einer Position nicht rechnet (§1, §6).
- Ein Test prüft die Read-only-Felder je Serializer (§16).
- Der Upgrade-Test aus ADR-0026 und der Vorlagen-Test der XSL-Vorlagen laufen mit den neuen Namen (§18 bis §21).
