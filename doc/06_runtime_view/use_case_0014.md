# UC-0014: Snapshot der 1.14-Daten prüfen und gezielt entfernen

**ID:** UC-0014  
**Bezug:** [REQ-0041](../01_introduction_and_goals/requirements/REQ-0041.md), [REQ-0040](../01_introduction_and_goals/requirements/REQ-0040.md), [UC-0013](use_case_0013.md)  
**Lizenzseite:** Open-Source-Backend (Management-Kommandos); kein Anteil des Closed-Source-Frontends

---

## Akteure
- **Primär:** Betreiber
- **System:** KoalixCRM-Backend (`v1_snapshot_status`, `v1_snapshot_delete`), Datenbank

## Vorbedingungen
- Ein Snapshot nach [UC-0013](use_case_0013.md) besteht (SQLite-Datei `<db>.v1.14-backup-<timestamp>.sqlite3` oder PostgreSQL-Schema `koalixcrm_v1_snapshot`).
- Der Betreiber hat die v2-Installation geprüft und hält ein eigenes, getrenntes Backup.

## Auslöser
Der Betreiber sieht die Erinnerung zum Snapshot im Log und entscheidet, den Snapshot zu entfernen.

## Hauptablauf

```mermaid
flowchart TD
    A["Betreiber ruft<br/>v1_snapshot_status auf"] --> B["System zeigt Ort<br/>und Umfang des Snapshots"]
    B --> C{"Betreiber entscheidet<br/>zu löschen"}
    C -- "Ja" --> D["Betreiber ruft v1_snapshot_delete<br/>mit --confirm-delete auf"]
    D --> E["System entfernt den Snapshot"]
    E --> F["Folgende Starts schreiben<br/>keine Erinnerung mehr"]
    C -- "Nein" --> G["Snapshot bleibt bestehen"]
```

## Alternativablauf A: Löschen ohne Bestätigungsflag
- Der Betreiber ruft `python manage.py v1_snapshot_delete` ohne `--confirm-delete` auf.
- Das System löscht nichts, nennt Ort des Snapshots und das erforderliche Flag und beendet den Aufruf mit Exit-Code ungleich 0.

## Alternativablauf B: Kein Snapshot vorhanden
- Das System meldet, dass kein Snapshot besteht, und beendet den Aufruf mit Exit-Code 0.

## Nachbedingungen
- Nach dem Löschen besteht weder eine Datei des Snapshot-Namensmusters noch das Schema `koalixcrm_v1_snapshot`.
- Die Datenbank mit den v2-Daten ist unverändert.

## Behavioral Acceptance Criteria

### BAC-1: Status
- [ ] Der Betreiber sieht im Status den Ort des Snapshots und dessen Umfang (Dateigröße bei SQLite, Tabellenzahl bei PostgreSQL).

### BAC-2: Löschen
- [ ] Der Betreiber löscht den Snapshot nur durch Angabe von `--confirm-delete`.
- [ ] Der Betreiber findet nach dem Löschen im Log beim nächsten Start keine Erinnerung zum Snapshot.

---

## Referenzen
- [REQ-0041](../01_introduction_and_goals/requirements/REQ-0041.md) — Erinnerung, Status, Löschen
- [UC-0013](use_case_0013.md) — Upgrade, der den Snapshot anlegt
- [Glossar](../12_glossary/glossar.md) — `V1-Snapshot`
