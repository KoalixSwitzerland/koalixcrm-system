---
id: ADR-0029
status: proposed
date: 2026-12-31
decision-makers: Product Owner KoalixCRM, dev-kxcrm-architect
jira:
conforms-to: ORG-BE-ADR-0013 (im Umfang von ADR-0028)
addresses: REQ-0050, REQ-0053, REQ-0055, REQ-0056, REQ-0057, REQ-0059
---

# Buchhaltung je Workspace: Workspace-Bindung, Belegbezug, Buchungslogik in der optionalen App, Sperre in den Modellen

Gilt für das Open-Source-Backend (PyPI-Paket `koalix-crm` und Docker-Image). Das geschlossene Frontend enthält
keine Buchungsregel; es erhält die Folgen ausschliesslich über die öffentliche REST-API. Das Backend bleibt für
Dritte aus PyPI installierbar, mit und ohne die App `accounting`.

## Context and Problem Statement

- Ein Workspace ist ein Mandant mit eigenem Kontenplan und eigenen Steuersätzen
  ([REQ-0055](../01_introduction_and_goals/requirements/REQ-0055.md),
  [REQ-0059](../01_introduction_and_goals/requirements/REQ-0059.md)).
- Umsatz und Steuer sind je Steuersatz aus den Buchungen ersichtlich, auch nach einer Satzänderung.
- Die App `accounting` ist optional. `core`, `contracts` und `products` kennen ihre Modelle nicht.
- Ein Beleg ist ganz oder gar nicht und genau einmal gebucht; ein gebuchter Beleg und seine Buchungen sind
  unveränderlich ([REQ-0056](../01_introduction_and_goals/requirements/REQ-0056.md),
  [REQ-0057](../01_introduction_and_goals/requirements/REQ-0057.md)).
- Die Regeln gelten für REST, Django-Admin, Inlines, Aktionen und die Preisberechnung, auf PostgreSQL und
  SQLite.

Wo stehen Workspace, Belegbezug, Buchungswährung, Buchungslogik und Sperren?

## Decision Drivers

- Fail-closed: Im Zweifel entsteht keine Buchung und keine Änderung.
- Bestehende Mechanismen erweitern: `WorkspaceScopedModel`, Workspace-Prüfung der Referenzen, Policy je App,
  `ActionPermissionsMixin`, `apps.is_installed`, Admin-Erweiterung durch die optionale App.
- Keine Abhängigkeit einer Pflicht-App von `accounting`, weder im Code noch in den Migrationen.
- Jeder Datensatz eines bestehenden Bestands bleibt erhalten.

## Considered Options

**Belegbezug einer Buchung**

- **Zwei nullbare Fremdschlüssel, Rechnung und Gutschrift** (gewählt).
- **Ein Fremdschlüssel auf `CommercialDocument`** — rejected: lässt Offerten und Bestellungen als Beleg zu; die
  Belegart ist erst über eine Abfrage der Untertabellen bekannt.
- **Generische Referenz (Content Type und ID)** — rejected: ohne Fremdschlüssel kein Löschschutz (REQ-0050).

**«Ist gebucht»**

- **Buchungsart an der Buchung** (gewählt).
- **Ableitung aus `is_open_interest_account` des Zielkontos** — rejected: Das Umsetzen des Merkmals auf ein
  anderes Konto hebt die Sperre auf und erlaubt eine zweite Buchung.
- **Merkmal am Beleg** — rejected: eine zweite Quelle neben den Buchungen; `contracts` führt ein Feld der
  optionalen App.

**Ort der Buchungslogik**

- **Ein Modul in `accounting`** (gewählt).
- **Methoden an Rechnung und Gutschrift in `contracts`** — rejected: Vier Aktionen teilen Prüfungen, Sperre und
  Schreiben; `contracts` bräuchte überall Zugriffe auf die optionale App.
- **Worker** — rejected: Die Buchung liest und schreibt ausschliesslich die eigene Datenbank in einer
  Transaktion, und der Benutzer erhält die Antwort in der Aktion.

**Buchungswährung**

- **Eigenes Modell in `accounting`, eine Zeile je Workspace** (gewählt).
- **Feld an `core.Workspace`** — rejected: `Workspace` pflegt ausschliesslich ein Superuser (REQ-0053 AC-3),
  die Währung legt die Buchhaltung fest; die Unveränderlichkeit hängt an Buchungen, die `core` nicht kennt.

**Steuersatz einer Buchung**

- **Verweis auf den Steuersatz, der ab der ersten Buchung unveränderlich ist** (gewählt).
- **Prozentwert an der Buchung kopieren** — rejected: eine zweite Quelle neben dem Steuersatz; zwei Sätze mit
  gleichem Prozentwert (befreit, Export) sind nicht unterscheidbar.
- **Ein Steuerkonto je Satz, ohne Verweis** — rejected: trennt die Steuer, nicht den Umsatz.
- **Gemeinsamer Steuersatz aller Workspaces** — rejected: Die Buchung eines Mandanten sperrt den Steuersatz aller
  anderen.

**Schutz vor gleichzeitigem Buchen**

- **Schreibender Zugriff auf die Belegzeile als erster Schritt der Transaktion** (gewählt).
- **`select_for_update`** — rejected: auf SQLite wirkungslos.
- **Datenbank-Constraint auf den Buchungen** — rejected: Ein Beleg erzeugt mehrere Buchungen; eine Buchung je
  Kontenpaar begrenzt nicht die Zahl der Buchungsläufe.

**Zuordnung beim Upgrade**

- **Ein Ziel-Workspace für den ganzen Bestand, aus den Bezügen bestimmt, sonst Abbruch** (gewählt).
- **Kontenplan je betroffenem Workspace kopieren** — rejected: vervielfältigt Konten und teilt Kontostände ohne
  fachliche Grundlage.
- **Immer `Default Workspace`** — rejected: Bezüge auf Belege und Produkte anderer Workspaces verletzen die
  Trennung.

## Decision Outcome

Die Buchhaltungsmodelle sind workspace-gebunden. Die App `accounting` enthält die gesamte Buchungslogik und
hängt sich an die Oberflächen von `contracts`, `core` und `products`. `contracts` kennt ausschliesslich die
Frage «ist dieser Beleg gebucht».

```mermaid
flowchart LR
    subgraph optional["accounting (optional)"]
        ACT["Buchungsaktionen"] --> LOG["Buchungsmodul"]
        LOG --> DATA[("Konten, Perioden, Buchungen,<br/>Zuordnungen, Buchhaltungseinstellung")]
        ANS["Antwort «ist gebucht»"] --> DATA
    end
    subgraph pflicht["contracts"]
        DOC[("Belege und Positionen")]
        LOCK["Sperre gebuchter Belege"]
        LOCK --> DOC
    end
    ACT -. "ergänzt die Admin-Seiten" .-> pflicht
    ANS -. "meldet sich an" .-> LOCK
    LOG --> DOC
```

### A. Workspace-Bindung und Bestand

1. **Gemeinsame Basisklasse.** `Account`, `AccountingPeriod`, `Booking`, `ProductCategory`,
   `ProductCategoryAssignment`, `TaxAccountAssignment` und die Buchhaltungseinstellung (§15) erben
   `WorkspaceScopedModel`.
2. **Bestehende Trennung.** REST und Admin verwenden die vorhandenen Workspace-Mixins samt der zentralen
   Prüfung fremder Referenzen. Ein vom Server gesetzter Workspace gilt auch in eigenen
   `create()`-Methoden der Serializer.
3. **Ausdrücklich nach Workspace.** Jede Summe, jeder Bericht und das Buchungsmodul filtern nach dem Workspace
   des Kontos, der Periode oder des Belegs, nie allein nach dem Kontext der Anfrage.
4. **Ein Ziel beim Upgrade.** Die Migration setzt jeden bestehenden Datensatz der Buchhaltung auf genau einen
   Ziel-Workspace. Ihn bestimmen die Workspaces der gebuchten Rechnungen, der zugeordneten Produkte und der
   Vorlagen der Perioden:

   | Befund | Ergebnis |
   |---|---|
   | keine Datensätze der Buchhaltung | nichts zu tun, kein Workspace entsteht |
   | alle Bezüge in einem Workspace | dieser Workspace |
   | keine Bezüge | `Default Workspace` |
   | Bezüge in mehreren Workspaces | Abbruch vor jeder Änderung; die Meldung nennt die Datensätze je Workspace |

   Ein Bestand aus 1.14.x liegt vollständig in `Default Workspace` und erhält diesen
   ([ADR-0026](0026-safeguarded-upgrade-from-1-14.md)).
5. **Dreischrittige Migration.** Spalte nullbar anlegen, Daten setzen, Spalte verpflichtend machen und
   Constraints anlegen, wie in den übrigen Apps.

### B. Eindeutigkeit

6. **Zwei Datenbank-Constraints.**

   | Regel | Constraint |
   |---|---|
   | ein Offene-Posten-Konto je Workspace | bedingt eindeutig auf `workspace`, wo `is_open_interest_account` |
   | eine Steuerkontozuordnung je Workspace und Steuersatz | eindeutig auf (`workspace`, `tax`); `tax` ist ein Fremdschlüssel, kein One-to-one |

7. **Meldung vor Constraint.** Die Modellprüfung weist beide Verstösse und ein Offene-Posten-Konto mit anderem
   Typ als Aktiven ab. Der Admin und die Serializer verwenden sie; der gebundene Admin-Formulartyp schliesst
   `workspace` nicht von der Prüfung aus.
8. **Bestehende Dubletten.** Hat der Bestand mehrere Offene-Posten-Konten, behält das mit der kleinsten
   Kontonummer (bei Gleichstand der kleinsten ID) das Merkmal. Die Migration protokolliert jedes andere und
   entfernt keinen Datensatz. Sie läuft nach der Einordnung der Buchungen (§11).

### C. Belegbezug und Zustand «gebucht»

9. **Zwei Fremdschlüssel.** `booking_reference` verweist auf die Rechnung, `credit_note_reference` auf die
   Gutschrift, beide mit Löschschutz. Ein Check-Constraint erlaubt höchstens einen. Die Werte von
   `booking_reference` aus 1.14.x bleiben unverändert.
10. **Buchungsart.** Jede Buchung trägt eine vom Server gesetzte Art:

    | Art | Bedeutung | Belegbezug |
    |---|---|---|
    | `document` | Netto- oder Steuerbuchung eines Belegs | Rechnung oder Gutschrift |
    | `payment` | Zahlung | Rechnung |
    | `refund` | Rückerstattung | Gutschrift |
    | leer | manuelle Buchung oder nicht einordenbare Bestandsbuchung | keiner beziehungsweise bestehend |

    Ein Beleg ist gebucht, wenn eine Buchung der Art `document` auf ihn verweist.
11. **Bestandsbuchungen einordnen.** Mit Belegbezug auf ein Offene-Posten-Konto: `document`; von einem
    Offene-Posten-Konto: `payment`; sonst leer, mit Eintrag im Protokoll.
12. **REST-Ausgabe.** `booking_reference` und `credit_note_reference` sind die ID des Belegs oder `null`,
    `entry_kind` ist die Art. Alle drei sind schreibgeschützt, in REST, Admin und Inlines.
13. **Optionale App.** Kein Modell und keine Migration einer Pflicht-App verweist auf `accounting`. Frühere
    Migrationen, die `accounting` oder `subscriptions` nennen, führen Abhängigkeit, Felder und deren Entfernung
    nur, wenn die App installiert ist; eine Hilfsfunktion in `migration_utils` trifft die Entscheidung. Mit
    installierter App ist der Migrationsplan unverändert. Ob `accounting` installiert ist, steht vor dem ersten
    `migrate` fest.
14. **Pflichtpartner.** `accounting` nennt `contracts` und `products` unter `required_peers`.

### D. Buchungswährung und Steuerkonten

15. **Buchhaltungseinstellung.** Ein Modell in `accounting` mit höchstens einer Zeile je Workspace hält die
    Buchungswährung (Fremdschlüssel auf `core.Currency`, mit Löschschutz). Die Rechte sind die der
    Buchhaltung.
16. **Unveränderlich mit Belegbuchungen.** Hat der Workspace eine Buchung mit gesetzter Art (§10), sind das Ändern der Währung und das
    Löschen der Zeile verweigert. Das erstmalige Festlegen ist immer möglich.
17. **Steuersatz ohne Buchhaltung.** `core.Tax` prüft keine Kontozuordnung und kennt `accounting` nicht. Eine
    fehlende Zuordnung weist erst das Buchen ab.
18. **Steuersatz je Workspace.** `core.Tax` erbt `WorkspaceScopedModel`. Die Migration gibt jedem Workspace jeden
    bisher gemeinsamen Steuersatz: der erste behält den Datensatz, die übrigen erhalten Kopien, und Produkte und
    Zuordnungen verweisen danach auf die ihres Workspaces. Die Zuordnung der Konten gehört zum Workspace des
    Steuersatzes, gepflegt auf ihrer eigenen Seite und im Inline des Steuersatzes.

### E. Sperren

19. **Unveränderliche Buchungen.** Eine gespeicherte Buchung mit Belegbezug lässt sich weder ändern noch
    löschen; Empfänger auf `pre_save` und `pre_delete` weisen beides ab, auch einem Superuser. Der Admin zeigt
    sie lesend ohne Löschen.
20. **Perioden-Inline lesend.** Die Buchungsliste auf der Seite einer Periode bietet weder Anlegen noch Ändern
    noch Löschen.
21. **Mindestbetrag.** Ein Validator am Feld `amount` verlangt mindestens 0.01. Ein Datenbank-Constraint
    besteht nicht, damit Bestandsbuchungen erhalten bleiben.
22. **Frage ohne Abhängigkeit.** `contracts` bietet `is_booked(beleg)` und eine Anmeldung für die Antwort.
    `accounting` meldet sich in `ready()` an. Ohne Anmeldung ist kein Beleg gebucht.
23. **Sperre in den Modellen.** Empfänger in `contracts` weisen für gebuchte Belege ab:

    | Gegenstand | verweigert |
    |---|---|
    | `Position`, `CommercialDocumentPosition` | Anlegen, Ändern, Löschen, Verschieben von und auf den Beleg |
    | Beleg | Ändern von Rabatt, Währung, gespeichertem Netto- und Steuerbetrag |
    | Gutschrift | zusätzlich Ändern von `issue_date` und `corrects_invoice` |

    REST antwortet mit HTTP 409, an derselben zentralen Stelle wie beim Löschschutz. Ein Empfänger in
    `accounting` weist ebenso das Ändern eines Steuersatzes ab, auf den eine Buchung verweist.
24. **Oberflächen folgen.** Das Positions-Inline bietet bei gebuchtem Beleg auch dem Superuser weder Anlegen
    noch Ändern noch Löschen; die Felder aus §23 sind schreibgeschützt.
25. **Keine Neuberechnung.** Die Preisberechnung lässt einen gebuchten Beleg unverändert und meldet das.

### F. Buchungslogik

26. **Ein Modul.** `accounting/document_booking.py` enthält Buchen von Rechnung und Gutschrift, Zahlung und
    Rückerstattung. Es ist eine Sammlung von Funktionen, keine Service-Schicht. `contracts` enthält keine
    Buchungslogik und keinen Verweis auf `accounting`.
27. **Aktionen von der App.** `accounting` ergänzt die Admin-Klassen von Rechnung und Gutschrift um ihre
    Aktionen, unabhängig von der Reihenfolge der Registrierung. Ohne die App besteht keine Buchungsaktion.
    Jede Aktion nennt ihre Rechte (ADR-0028 §29): `accounting.add_booking`, die Gutschriftbuchung zusätzlich
    `change_creditnote`.
28. **Gespeicherte Beträge.** Gebucht wird, was auf dem Beleg steht. `contracts` summiert Beträge und Steuern der
    Positionen, Belegrabatt und Rundung in einer Funktion ohne Schreibzugriff. Die Preisberechnung ermittelt
    damit die Totale, die Buchungsprüfung vergleicht sie mit den gespeicherten. Die Prüfung rechnet das Netto
    aus Einzelpreis, Menge und Rabatt nach und nimmt die Steuer je Position, wie sie gespeichert ist. Als Rundung gelten Abweichungen unter einem
    Rundungsschritt der Währung zuzüglich eines halben Rappens je Positionssteuer. Nur bei Produkten mit
    Umrechnungsfaktor (Einheit, Währung, Parteigruppe) weicht auch der gespeicherte Einzelpreis bis zu einem
    halben Rappen je Einheit ab; dort gilt der gespeicherte Positionsbetrag.

    Netto und Steuer sind je Steuersatz getrennt gebucht; jede Buchung verweist mit Löschschutz auf ihn. Die
    Preisberechnung speichert den Steuersatz an der Position. Beim Buchen gilt er nur, wenn er die gespeicherte
    Steuer ergibt, sonst der des Produkts, sonst der einzige passende des Workspaces, sonst Abweisung.
29. **Ablauf einer Buchung.** Alles in einer Transaktion; jeder Verstoss bricht sie ab.

    ```mermaid
    sequenceDiagram
        participant A as Aktion
        participant M as Buchungsmodul
        participant DB as Datenbank
        A->>M: Beleg buchen
        M->>DB: Belegzeile schreibend belegen
        M->>DB: Einstellung des Workspaces schreibend belegen
        M->>DB: «gebucht», Periode, Konten, Positionen lesen
        M->>DB: Steuersätze des Workspaces schreibend belegen
        M->>M: prüfen und Anteile verteilen
        M->>DB: alle Buchungen schreiben
        M-->>A: Erfolg oder Grund
    ```

30. **Belegen durch Schreiben.** Eine Aktualisierung der Belegzeile ohne Wertänderung ist der erste
    Datenbankzugriff. Auf PostgreSQL sperrt sie die Zeile, auf SQLite die Datenbank bis zum Ende der
    Transaktion. Die Sperre aus §23 belegt den Beleg auf dieselbe Weise vor ihrer Prüfung, ebenso §16 die
    Einstellung und die Sperre des Steuersatzes diesen.
31. **Jeder Beleg für sich.** Eine Aktion auf mehreren Belegen bucht je Beleg in eigener Transaktion.

## Why

- Die vorhandenen Workspace-Mechanismen decken Filterung, Referenzprüfung und Löschschutz des Workspaces ab
  (§1, §2).
- Zwei Fremdschlüssel kommen ohne Datenverschiebung aus, und «höchstens ein Beleg» steht in der Datenbank (§9).
- Die Buchungsart hält die Sperre an einer Tatsache fest, die niemand nachträglich ändert (§10, §19).
- Die Richtung `accounting` → `contracts` erfüllt «ohne die App keine Buchungsaktion» durch den Aufbau (§22,
  §27).
- Die Sperre in den Modellen erreicht jeden Schreibweg über das ORM, auch Plugins und Einbetter (§19, §23).
- Belegen durch Schreiben wirkt auf beiden Datenbanksystemen ohne Einstellung des Einbetters (§30).

## Consequences

- Good, because REST, Admin, Inlines, Aktionen und Preisberechnung dieselbe Sperre erfahren.
- Good, because Rechnung, Gutschrift, Zahlung und Rückerstattung Prüfungen und Sperre teilen.
- Good, because ein Workspace mit Buchhaltungsdaten nicht löschbar ist.
- Bad, because `QuerySet.update`, `bulk_create` und rohes SQL die Empfänger aus §19 und §23 nicht auslösen.
- Good, because eine spätere MWST-Abrechnung Umsatz und Steuer je Satz allein aus den Buchungen liest.
- Bad, because jeder neue Workspace seine Steuersätze selbst anlegt.
- Bad, because eine Satzänderung das Umstellen der Produkte auf den neuen Steuersatz verlangt.
- Bad, because nach dem Upgrade kein Beleg buchbar ist, bis die Buchungswährung festgelegt ist.
- Bad, because eine falsch gewählte erste Buchungswährung in einem Workspace mit Belegbuchungen aus 1.14.x nur ein
  Eingriff in die Datenbank korrigiert.
- Bad, because ein Bestand mit Bezügen in mehreren Workspaces vor dem Upgrade bereinigt wird (§4).
- Bad, because die Entfernung der App `accounting` die Sperre aufhebt.
- Bad, because `accounting` einer Installation ohne diese App nicht nachträglich hinzugefügt werden kann: Django
  meldet eine inkonsistente Migrationshistorie.
- Bad, because auf SQLite gleichzeitige Buchungen aufeinander warten und nach Ablauf des Timeouts abbrechen.
- Bad, because nicht einordenbare Bestandsbuchungen ihren Beleg nicht sperren (§11).

## Derived Requirements

- REQ-0050 AC-1: Konto, Produktkategorie und die Währung der Buchhaltungseinstellung sind gegen Löschen
  geschützt, solange eine Kategorie, Zuordnung oder Einstellung auf sie verweist.
- REQ-0053: Die Buchhaltungseinstellung steht in der Zeile «Buchhaltung».

## Confirmation

- Ein Test mit zwei Workspaces prüft Listen, Auswahlfelder, Referenzen, Summen und Berichte.
- Ein Test prüft je Zeile der Tabellen in §4 und §11 die Migration, der Upgrade-Test zusätzlich den
  Belegbezug.
- Ein Test prüft zwei Steuersätze auf demselben Konto, den Wechsel des Steuersatzes am Produkt und die Sperre.
- Ein Test prüft beide Constraints und ihre Meldung in Admin und REST.
- Ein Test prüft je Zeile aus §19 und §23 jeden Schreibweg, auch als Superuser.
- Ein Test mit zwei gleichzeitigen Verbindungen prüft auf PostgreSQL und SQLite genau eine Buchung.
- Ein Test vergleicht den Migrationsplan mit `accounting` gegen eine festgehaltene Liste der bestehenden Migrationen.
- Ein Test startet ohne `accounting` in `INSTALLED_APPS` und führt `check`, `migrate`, Anlegen und Drucken aus.
- Ein Test meldet jeden Import und jede Modellreferenz von `contracts`, `core` und `products` auf `accounting`
  und schlägt fehl, wenn er keine Quelldatei findet.

## More Information

- Das Buchungsmodul schreibt mehrere Zeilen synchron in Django. Das ist die für die Transaktion nötige,
  ausschliesslich lokale Verarbeitung im Sinn von
  [ADR-0022](0022-backend-architecture-org-binding.md); das Modul trägt die `Justification:`-Angabe.
- Verwandt: [ADR-0028](0028-role-permissions-per-workspace.md) (Rechte),
  [ADR-0026](0026-safeguarded-upgrade-from-1-14.md) (Upgrade),
  [ADR-0024](0024-master-data-governance-canonical-core-tenant-periphery.md) (gemeinsame Stammdaten).
