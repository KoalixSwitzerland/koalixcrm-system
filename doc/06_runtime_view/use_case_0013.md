# UC-0013: Bestehende 1.14.x-Installation auf v2.0.0 aktualisieren

**ID:** UC-0013  
**Bezug:** [REQ-0038](../01_introduction_and_goals/requirements/REQ-0038.md), [REQ-0039](../01_introduction_and_goals/requirements/REQ-0039.md), [REQ-0040](../01_introduction_and_goals/requirements/REQ-0040.md), [REQ-0041](../01_introduction_and_goals/requirements/REQ-0041.md), [REQ-0042](../01_introduction_and_goals/requirements/REQ-0042.md), [REQ-0043](../01_introduction_and_goals/requirements/REQ-0043.md), [REQ-0044](../01_introduction_and_goals/requirements/REQ-0044.md), [REQ-0045](../01_introduction_and_goals/requirements/REQ-0045.md), [REQ-0046](../01_introduction_and_goals/requirements/REQ-0046.md), [REQ-0047](../01_introduction_and_goals/requirements/REQ-0047.md)  
**Lizenzseite:** Open-Source-Backend (Management-Kommandos, Entrypoints, Dokumentation); kein Anteil des Closed-Source-Frontends

---

## Akteure
- **Primär:** Betreiber einer 1.14.x-Installation; typisch ist der Betreiber des Images aus `koalixcrm-prod-container` (PostgreSQL), daneben Betreiber mit PyPI-Paket `koalix-crm` oder SQLite
- **System:** KoalixCRM-Backend (v2-Django-Image mit eingebautem Produktions-Settings-Modul, `sync_split_migrations`, `migrate`, Container-Entrypoint), Datenbank (SQLite oder PostgreSQL)

## Vorbedingungen
- Die Installation läuft auf Version 1.14.x; das Migrationsprotokoll der Datenbank enthält `crm` / `0059_auto_20240329_2207` und keine v2-Migration.
- Der Betreiber hat die Release Notes von v2.0.0 und `docs/migration-v1.14.0-to-v2.0.0.md` gelesen.
- Die neue Infrastruktur von v2.0.0 (Celery-Worker-Image, SQS oder ElasticMQ, S3-kompatibler Speicher, PDF-Dienst, OIDC-Anbieter) steht bereit; der Betreiber orchestriert sie selbst.
- Der Betreiber hat die Umgebungsvariablen seiner 1.14-Installation (`SQL_*`, `SECRET_KEY`, `DJANGO_ALLOWED_HOSTS`, `DEBUG`) zur Hand.

## Auslöser
Der Betreiber stellt die Installation auf v2.0.0 um: Er ersetzt das 1.14-Image durch das v2-Django-Image und startet es gegen die bestehende Datenbank oder ruft in der aktualisierten pip-Installation `python manage.py migrate` auf.

## Hauptablauf (Container-Variante)

```mermaid
flowchart TD
    A["Betreiber sichert die Datenbank<br/>(Dateikopie oder pg_dump)"] --> B["Betreiber übernimmt seine 1.14-Variablen<br/>und setzt KOALIXCRM_V1_BACKUP_CONFIRMED"]
    B --> C["Betreiber startet das v2-Django-Image<br/>(eingebaute Produktions-Settings)"]
    C --> D{"System: Zustand<br/>der Datenbank"}
    D -- "1.14 und Bestätigung gültig" --> E["System legt Snapshot an"]
    E --> F["System führt<br/>sync_split_migrations und migrate aus"]
    F --> G["System startet den Anwendungsserver"]
    G --> H["Betreiber prüft die Anwendung<br/>und die Log-Erinnerung zum Snapshot"]
```

```mermaid
sequenceDiagram
    actor OP as "Betreiber"
    participant EP as "Entrypoint"
    participant SYNC as "sync_split_migrations"
    participant DB as "Datenbank"

    OP->>EP: v2-Django-Image starten<br/>(SQL_*, SECRET_KEY, KOALIXCRM_V1_BACKUP_CONFIRMED gesetzt)
    EP->>SYNC: aufrufen
    SYNC->>DB: Migrationsprotokoll lesen
    DB-->>SYNC: crm.0059 vorhanden, keine v2-Migration
    SYNC->>SYNC: Bestätigung prüfen (gültig)
    SYNC->>DB: Snapshot anlegen und verifizieren
    DB-->>SYNC: Snapshot vollständig
    SYNC->>DB: Schema und Protokoll abgleichen
    SYNC-->>EP: Exit-Code 0
    EP->>DB: migrate --noinput
    DB-->>EP: Migrationen angewendet
    EP-->>OP: Anwendungsserver läuft, Log erinnert an den Snapshot
```

## Alternativablauf A: pip-Installation

- Der Betreiber aktualisiert das Paket `koalix-crm` auf v2.0.0 und passt `INSTALLED_APPS` und die Einstellungen nach den Release Notes an.
- Der Betreiber sichert die Datenbank und setzt `KOALIXCRM_V1_BACKUP_CONFIRMED`.
- Der Betreiber ruft nach dem dokumentierten Pfad `python manage.py sync_split_migrations` und danach `python manage.py migrate --noinput` auf.
- `sync_split_migrations` prüft Zustand und Bestätigung vor seinem ersten Schema-Eingriff und legt den Snapshot an; `migrate` wendet danach die Migrationen an.
- Ein Aufruf von `migrate` ohne vorherigen Lauf von `sync_split_migrations` liegt außerhalb des Schutzes: Das System prüft weder Zustand noch Bestätigung und legt keinen Snapshot an.

## Alternativablauf B: Snapshot überspringen
- Der Betreiber setzt zusätzlich `KOALIXCRM_V1_SNAPSHOT=skip`.
- Das System prüft das Gate unverändert, legt keinen Snapshot an und schreibt eine Warnung ins Log.

## Alternativablauf C: Datenbank bereits auf v2 oder leer
- Das System erkennt den Zustand v2 oder Leer und führt `sync_split_migrations` und `migrate` ohne Gate und ohne Snapshot aus.
- Ein zweiter Lauf auf einer bereits aktualisierten Datenbank ändert nichts.

## Ausnahmeablauf I: Pflichtvariable `SECRET_KEY` fehlt
- Das Produktions-Settings-Modul beendet den Start mit einer Fehlermeldung, die `SECRET_KEY` nennt; der Container beendet sich mit Exit-Code ungleich 0, bevor `sync_split_migrations` Daten verändert.

## Ausnahmeablauf D: Bestätigung fehlt oder ist ungültig
- Das System verweigert den Schema-Eingriff, schreibt die Verweigerungsmeldung auf stderr und beendet den Aufruf mit Exit-Code ungleich 0.
- Der Container beendet sich und startet den Anwendungsserver nicht.
- Der Betreiber sichert die Datenbank, setzt die Variable mit dem Wert aus der Meldung und startet neu.

## Ausnahmeablauf E: Snapshot nicht anlegbar
- Das System bricht vor dem ersten Schema-Eingriff mit Exit-Code ungleich 0 ab und nennt die Ursache (zum Beispiel Zielverzeichnis nicht beschreibbar, fehlende Schema-Rechte).
- Der Betreiber behebt die Ursache oder setzt `KOALIXCRM_V1_SNAPSHOT=skip` und startet neu.

## Ausnahmeablauf F: Datenbank älter als 1.14.x
- Das System bricht mit Exit-Code ungleich 0 ab und weist darauf hin, zuerst auf Version 1.14.x zu aktualisieren.
- Die Variablen `KOALIXCRM_V1_BACKUP_CONFIRMED` und `KOALIXCRM_V1_SNAPSHOT` ändern dieses Verhalten nicht.

## Ausnahmeablauf G: Snapshot-Schema besteht bereits
- Besteht bei PostgreSQL das Schema `koalixcrm_v1_snapshot` bereits, beendet sich `sync_split_migrations` mit Exit-Code ungleich 0 und überschreibt es nicht.
- Die Meldung nennt `python manage.py v1_snapshot_delete --confirm-delete` und `KOALIXCRM_V1_SNAPSHOT=skip`.

## Ausnahmeablauf H: Migrationsschritt schlägt fehl
- Der Entrypoint beendet sich mit Exit-Code ungleich 0 und startet den Anwendungsserver nicht.
- Hat `sync_split_migrations` zuvor v2-Migrationen eingetragen, ordnet ein erneuter Lauf die Datenbank dem Zustand v2 zu; Bestätigung und Snapshot bestehen dann bereits.
- Der Betreiber stellt die Datenbank aus Backup oder Snapshot nach dem Wiederherstellungsverfahren in `docs/migration-v1.14.0-to-v2.0.0.md` wieder her und startet die 1.14.x-Version.

## Nachbedingungen
- Das Migrationsprotokoll enthält die v2-Migrationen; die Daten liegen im Partei-Modell.
- Bei Pfad ohne `KOALIXCRM_V1_SNAPSHOT=skip` besteht ein Snapshot, und jeder Start erinnert daran (Entfernen: [UC-0014](use_case_0014.md)).
- Bei Verweigerung, Abbruch oder Snapshot-Fehlschlag ist die Datenbank unverändert.

## Behavioral Acceptance Criteria

### BAC-1: Verweigerung
- [ ] Die Verweigerungsmeldung ist ohne Kenntnis der Dokumentation vollständig lesbar und nennt Backup-Kommandos, Variablenname, Wert und Dokumentverweis.
- [ ] Der Betreiber startet das v2-Image mit seinen bisherigen Variablen `SQL_*`, `SECRET_KEY`, `DJANGO_ALLOWED_HOSTS` und `DEBUG` ohne Umbenennung.
- [ ] Nach einer Verweigerung zeigt `docker compose ps` den Container als beendet und nicht als laufend.

### BAC-2: Erfolgreicher Upgrade
- [ ] Der Betreiber meldet sich nach dem Upgrade an und sieht seine Kontakte, Verträge, Rechnungen, Preise und Konten.
- [ ] Der Betreiber findet im Log von `sync_split_migrations` eine Warnung, die den Snapshot und das Löschkommando nennt.
- [ ] Ein erneuter Start desselben Containers startet ohne Fehlermeldung und ohne neuen Snapshot.
- [ ] Das Log jedes Container-Starts erinnert an den Snapshot, solange er besteht.

### BAC-3: Migrationsdokumentation
- [ ] Der Betreiber des Images aus `koalixcrm-prod-container` findet in `docs/migration-v1.14.0-to-v2.0.0.md` einen eigenen Abschnitt mit Variablen-Zuordnung und zusätzlichen Diensten.
- [ ] Der Betreiber findet im Dokument `docs/migration-v1.14.0-to-v2.0.0.md` genau einen Upgrade-Ablauf mit Backup, Variable, Snapshot und Wiederherstellung.
- [ ] Der Betreiber findet im selben Dokument den Abschnitt zur Migration eigener XSL-Vorlagen.

---

## Referenzen
- [REQ-0038](../01_introduction_and_goals/requirements/REQ-0038.md) — Zustandszuordnung
- [REQ-0039](../01_introduction_and_goals/requirements/REQ-0039.md) — Gate
- [REQ-0040](../01_introduction_and_goals/requirements/REQ-0040.md) — Snapshot
- [REQ-0042](../01_introduction_and_goals/requirements/REQ-0042.md) — Entrypoints
- [REQ-0047](../01_introduction_and_goals/requirements/REQ-0047.md) — Produktions-Settings-Modul
- [UC-0014](use_case_0014.md) — Snapshot nach dem Upgrade entfernen
- [Glossar](../12_glossary/glossar.md) — `1.14-Datenbank`, `Upgrade-Gate`, `V1-Snapshot`
