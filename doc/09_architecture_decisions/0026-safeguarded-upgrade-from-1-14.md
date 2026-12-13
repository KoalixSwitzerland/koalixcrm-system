---
id: ADR-0026
status: proposed
date: 2026-12-12
decision-makers: Product Owner KoalixCRM, dev-kxcrm-architect
jira: koalixcrm#401
conforms-to:
addresses: REQ-0038, REQ-0039, REQ-0040, REQ-0041, REQ-0042, REQ-0043, REQ-0044
---

# Gesichertes Upgrade von 1.14.x: Schutzschicht in `sync_split_migrations`, Snapshot je Datenbanksystem, CI mit zwei Code-Generationen

Gilt für das Open-Source-Backend (PyPI-Paket `koalix-crm` und Docker-Image) und die CI-Workflows im selben
Repository. Das geschlossene Frontend ist nicht betroffen; die REST-API trägt keine Daten dieser Entscheidung.
Verwandt: [UC-0013](../06_runtime_view/use_case_0013.md), [UC-0014](../06_runtime_view/use_case_0014.md),
[ADR-0001](0001-contact-and-party-data-model.md) (Datenmigration in das Partei-Modell),
[ADR-0022](0022-backend-architecture-org-binding.md).

## Context and Problem Statement

- Die Migrationen von v2.0.0 löschen Legacy-Tabellen und -Spalten und lassen sich in der Datenbank nicht
  zurückdrehen. Ein Start der v2-Software gegen ein 1.14-Datenbankvolume ist ein einseitiger Eingriff.
- Der dokumentierte Upgrade-Pfad ist `sync_split_migrations`, danach `migrate`. `sync_split_migrations` ist der
  erste Schritt beider Container-Entrypoints und der einzige Befehl, den auch pip-Installationen vor `migrate`
  aufrufen. Ein direkter Aufruf von `migrate` ist bewusst nicht Teil des Schutzes.
- Zustandsklassifikation, Backup-Bestätigung (Gate), Snapshot, Erinnerung an den Snapshot und zwei
  Snapshot-Kommandos brauchen einen gemeinsamen Ort im Backend und eine feste Reihenfolge relativ zu den
  bestehenden Schritten des Befehls, die alle schreiben.
- Der Schutz arbeitet auf zwei Datenbanksystemen (SQLite, PostgreSQL) mit unterschiedlichen Garantien für
  Transaktionen, Dateien und Rechte.
- Die CI muss eine echte 1.14-Datenbank erzeugen. Der 1.14-Code (Django 3.2, Python 3.10) und der v2-Code
  (Python 3.13) tragen denselben Paketnamen `koalixcrm` und lassen sich nicht in einem Interpreter laden.

Die Schutzschicht ist Betriebswerkzeug vor dem Start der Anwendung; Worker, Queue und das v2-Schema bestehen
zu diesem Zeitpunkt nicht. ADR-0022 bindet die Backend-Architektur der Anfragepfade; die hier beschriebene
Orchestrierung läuft ausschließlich lokal im Management-Befehl und ist von diesem Binding nicht berührt.

## Decision Drivers

- Fail-closed: Im Zweifel bricht der Befehl ab, bevor er schreibt.
- Eine Implementierung je Fähigkeit; Status, Erinnerung, Existenzprüfung und Löschen teilen dieselbe Erkennung.
- Die pip-Installation bleibt ohne Änderung von `INSTALLED_APPS` lauffähig.
- Die Schutzschicht greift auf einer 1.14-Datenbank, deren Tabellen weder Django-Modelle noch
  v2-Migrationen kennen.
- Der Datenerhalt ist gegen eine vom 1.14-Code erzeugte Datenbank nachgewiesen, nicht gegen Handarbeit.

## Considered Options

**Ort der Schutzschicht**

- **Python-Paket neben `migration_utils.py`, genutzt von drei Management-Befehlen** — gewählt.
- **Alles in `sync_split_migrations`** — rejected: Status- und Lösch-Befehl brauchen dieselbe Erkennung und
  duplizieren sie oder importieren aus einem Befehl.
- **Eigene Django-App** — rejected: braucht einen Eintrag in `INSTALLED_APPS`; die Schutzschicht besitzt weder
  Modelle noch Migrationen und muss ohne Einstellungsänderung laufen.
- **Ablage in der App `core`** — rejected: `core` ist Teil der v2-Migrationsmenge und lädt zu ORM-Zugriffen auf
  Tabellen ein, die in einer 1.14-Datenbank nicht bestehen.
- **Überschreiben von `migrate`, Signal `pre_migrate` oder System-Check** — rejected: Entscheidung des Product
  Owners (`migrate` bleibt unangetastet); zusätzlich laufen Signal und Check auch bei Test-Datenbanken und
  Fremdbefehlen, und ein Check darf keine Seiteneffekte haben.
- **Gate im Entrypoint-Skript** — rejected: pip-Installationen bleiben ungeschützt, und die Logik steht zweimal
  in Shell.
- **Celery-Worker als Orchestrator** — rejected: Worker und Queue bestehen vor dem Upgrade nicht; die Schritte
  sind rein lokal (Litmus-Test aus ADR-0022).

**SQLite-Snapshot**

- **Backup-API des Moduls `sqlite3`** — gewählt.
- **`VACUUM INTO`** — rejected: schreibt die Datenbank neu und kompaktiert sie, die Kopie ist keine seitentreue
  Sicherung; REQ-0040 fordert die Online-Backup-Schnittstelle.
- **Dateikopie des Betriebssystems** — rejected: liefert bei laufender Journal-Datei keine konsistente Kopie.

**PostgreSQL-Snapshot**

- **Eine Transaktion mit `CREATE SCHEMA` und `CREATE TABLE … AS TABLE`** — gewählt.
- **`pg_dump` als Unterprozess** — rejected: braucht Client-Programme im Image und in pip-Umgebungen und eine
  Weitergabe der Zugangsdaten; das Ergebnis liegt außerhalb des Datenbanksystems.
- **Eine Transaktion je Tabelle** — rejected: nicht atomar und über Tabellen hinweg inkonsistent.
- **`CREATE TABLE … LIKE … INCLUDING ALL`** — rejected: kopiert Constraints, Indizes und Sequenz-Defaults, die
  REQ-0040 ausschließt und die auf Quellobjekte zeigen.

**Fehlersemantik**

- **Ein Exit-Code (1), Ursache in der Meldung** — gewählt.
- **Eigener Exit-Code je Abbruchgrund** — rejected: erzeugt eine stabil zu haltende Schnittstelle; Betreiber und
  CI unterscheiden die Gründe über den Meldungstext.

**CI-Architektur**

- **Wiederverwendbarer Workflow, zwei Virtualenvs, Testdaten über 1.14-Factories, Vergleich in einem
  pytest-Modul** — gewählt.
- **Beide Generationen in einem Virtualenv** — rejected: gleicher Paketname `koalixcrm`, verschiedene
  Django-Hauptversionen.
- **Veröffentlichtes 1.14.2-Image statt Tag-Checkout** — rejected: abhängig von Aufbewahrung der Registry und
  ohne Zugriff auf die Factories für die Testdaten.
- **SQL-Seed oder Fixture-Dateien** — rejected: duplizieren das 1.14-Schema von Hand; REQ-0043 verlangt das
  Befüllen über die Modelle des 1.14-Codes.
- **Workflow-Schritte als Inline-Kopie in `release.yml`** — rejected: zwei Definitionen driften auseinander.
- **Vergleichslogik in Shell oder SQL im Workflow** — rejected: lokal nicht ausführbar und nicht testbar.

## Decision Outcome

Die Schutzschicht ist ein eigenständiges Python-Paket des Backends. `sync_split_migrations` ruft sie als
erstes auf, die zwei Snapshot-Befehle nutzen dieselbe Erkennung. Die CI weist das Upgrade in einem
wiederverwendbaren Workflow nach, den `test.yml` und das Release-Gate in `release.yml` aufrufen.

### A. Ort und Reihenfolge

1. **Eigenes Paket.** Die Schutzschicht liegt im Paket `koalixcrm/upgrade_safeguard/` neben
   `koalixcrm/migration_utils.py`. Das Paket ist keine Django-App: ohne Modelle, ohne Migrationen, ohne Eintrag
   in `INSTALLED_APPS`.
2. **Aufteilung nach Verantwortung.**

   | Baustein | Verantwortung |
   |---|---|
   | Zustandsklassifikation | liest `django_migrations` und liefert genau einen der Zustände Leer, v2, 1.14, Älter |
   | Gate | wertet `KOALIXCRM_V1_BACKUP_CONFIRMED` aus |
   | Snapshot-Adapter SQLite | legt Kopie an, verifiziert, erkennt und löscht |
   | Snapshot-Adapter PostgreSQL | legt Schema an, verifiziert, erkennt und löscht |
   | Snapshot-Fassade | wählt den Adapter nach `connection.vendor` und bietet Anlegen, Erkennen, Löschen |
   | Meldungstexte | alle Texte und die Konstanten für Variablenname und Wert |

3. **Abhängigkeitsrichtung.** Die drei Management-Befehle hängen vom Paket ab, nie umgekehrt. Das Paket
   importiert ausschließlich `django.db`, `django.conf` und die Standardbibliothek: kein Modell, kein
   ORM-Zugriff, kein anderes Modul von `koalixcrm`. Die Befehle enthalten kein SQL; sie steuern die Reihenfolge
   und übersetzen Fehler in `CommandError`.
4. **Datenbank-Alias.** Alle Bausteine arbeiten auf der Verbindung `default`, wie die bestehenden Schritte von
   `sync_split_migrations`.
5. **Reihenfolge der Schritte.** `sync_split_migrations` führt die Schritte in dieser Reihenfolge aus; kein Schritt
   springt vor einen früheren.

   | Nr. | Schritt | Schreibt | Zustände |
   |---|---|---|---|
   | 1 | Klassifikation | nein | alle |
   | 2 | Abbruch bei Zustand Älter | nein | Älter |
   | 3 | Gate | nein | 1.14 |
   | 4 | Snapshot: Wert `skip` prüfen; sonst Existenzprüfung, Anlegen, Verifikation; bei `skip` Warnung ins Log | nur eigenes Artefakt | 1.14 |
   | 5 | Neuaufbau `django_migrations` (bestehend) | ja | Leer, v2, 1.14; nur SQLite |
   | 6 | Neuaufbau der `id`- und `_ptr_id`-Spalten (bestehend) | ja | Leer, v2, 1.14; nur SQLite |
   | 7 | Aufzeichnen vorhandener Tabellen (bestehend) | ja | Leer, v2, 1.14; alle Datenbanksysteme |
   | 8 | Erinnerung an einen bestehenden Snapshot | nein | Leer, v2, 1.14 |

   ```mermaid
   flowchart TD
       S1["1 Klassifikation (nur lesend)"] --> D1{"Zustand"}
       D1 -- "Älter" --> X1["Abbruch: zuerst auf 1.14.x aktualisieren"]
       D1 -- "Leer oder v2" --> S5
       D1 -- "1.14" --> S3{"3 Gate: Variable<br/>exakt gleich dem Wert"}
       S3 -- "nein" --> X2["Abbruch: Verweigerung mit Backup-Anleitung"]
       S3 -- "ja" --> D4{"4 KOALIXCRM_V1_SNAPSHOT<br/>gleich skip"}
       D4 -- "ja" --> W["Warnung: kein Snapshot"]
       D4 -- "nein" --> E{"Snapshot-Schema<br/>besteht bereits"}
       E -- "ja" --> X3["Abbruch: Löschen oder skip"]
       E -- "nein" --> C["Snapshot anlegen und verifizieren"]
       C -- "Fehler" --> X4["Abbruch: Ursache und skip nennen"]
       C -- "ok" --> S5
       W --> S5["5 bis 7 bestehende Schritte"]
       S5 --> S8["8 Erinnerung, falls ein Snapshot besteht"]
       S8 --> OK["Exit-Code 0"]
   ```

6. **Schreibgrenze.** Vor Schritt 5 verändert kein Statement ein Schema des Django-Schemas, die Tabelle
   `django_migrations` oder eine Datenzeile. Die einzigen Schreibvorgänge der Schritte 1 bis 4 betreffen das
   neue Snapshot-Artefakt (Datei oder Schema).
7. **Schritte 5 und 6 nur auf SQLite.** Jeder Teilschritt, der `sqlite_master` abfragt (Neuaufbau von
   `django_migrations`, der `id`-Spalten und der `_ptr_id`-Spalten), prüft `connection.vendor == "sqlite"` am
   Anfang des Teilschritts selbst und kehrt sonst ohne Statement zurück. Schritt 7 läuft auf jedem
   Datenbanksystem. Auf PostgreSQL endet der Befehl in den Zuständen Leer, v2 und 1.14 (mit Bestätigung) ohne
   Fehler.
8. **`migrate` ohne Schutz.** Ein direkter Aufruf von `migrate` ordnet nichts zu, prüft kein Gate und legt keinen
   Snapshot an. Das Paket registriert weder Signal noch System-Check noch eine `migrate`-Variante.
9. **Klassifikation lesend und tolerant.** Die Klassifikation führt ausschließlich `SELECT` aus. Sie stellt über
   die Tabellenliste der Verbindung fest, ob `django_migrations` besteht, und liest nur die Spalten `app` und
   `name`; damit liest sie auch das Tabellenschema vor Django 1.9 (Spalte `id` ohne `PRIMARY KEY`). Sie verwendet
   weder den `MigrationRecorder` noch `ensure_schema`, die beide schreiben.

### B. Snapshot je Datenbanksystem

10. **Auswahl.** Die Snapshot-Fassade wählt den Adapter nach `connection.vendor`. Bei einem anderen Wert als
    `sqlite` und `postgresql` gilt das Anlegen als nicht möglich (Abbruch, außer `skip`); die Erkennung meldet
    keinen Snapshot, Status und Löschen enden mit Exit-Code 0.
11. **SQLite: Mechanismus.** Der Adapter kopiert mit der Backup-API des Moduls `sqlite3` von der bestehenden
    Verbindung in eine neue Datei. Er verwendet weder `VACUUM INTO` noch eine Dateikopie.
12. **SQLite: Pfad.** Den Pfad der Datenbankdatei liefert `settings_dict["NAME"]` der Verbindung, als absoluter
    Pfad. Die Kopie liegt im selben Verzeichnis unter `<db>.v1.14-backup-<timestamp>.sqlite3`; der Zeitstempel
    ist UTC im Format `YYYYMMDDTHHMMSSZ`, eine Uhrablesung je Lauf.
13. **SQLite: nicht-dateibasierte Namen.** Ein In-Memory-Name (`:memory:`, leerer Name, `file:`-URI) hat keinen
    Pfad. Der Snapshot gilt dann als nicht anlegbar; die Erkennung meldet keinen Snapshot.
14. **SQLite: Ablauf.** Der Adapter schreibt zuerst in eine Zwischendatei im Zielverzeichnis, deren Name nicht dem
    Snapshot-Muster entspricht (Endung `.partial`). Er übernimmt die Dateirechte der Quelldatei, verifiziert die
    Zwischendatei und veröffentlicht sie unter dem Endnamen mit einer Operation, die eine bestehende Datei nie
    ersetzt. Bei jedem Fehler entfernt er die Zwischendatei; keine Datei mit Snapshot-Namen bleibt zurück.
15. **SQLite: Verifikation.** `PRAGMA integrity_check` auf der Kopie liefert `ok`. Je Tabelle (aus
    `sqlite_master`, ohne interne `sqlite_*`-Tabellen) vergleicht der Adapter die Zeilenzahl der Kopie mit der
    der Quelle, beide nach Abschluss des Kopierens gelesen. Schreibt während des Snapshots ein anderer Prozess in
    die Quelle, weicht eine Zeilenzahl ab und der Snapshot gilt als nicht angelegt.
16. **PostgreSQL: Mechanismus.** Der Adapter führt alles in einer einzigen Transaktion der Isolationsstufe
    `REPEATABLE READ` aus: `SET TRANSACTION` als erstes Statement, `CREATE SCHEMA koalixcrm_v1_snapshot` ohne
    `IF NOT EXISTS`, je Tabelle `CREATE TABLE … AS TABLE`, Verifikation, `COMMIT`. Jeder Fehler führt zu
    `ROLLBACK`; das transaktionale DDL von PostgreSQL macht den Snapshot atomar, es bleibt kein halbes Schema.
17. **PostgreSQL: Django-Schema.** Das Django-Schema ist `current_schema()` der Verbindung, das erste existierende
    Schema des `search_path`. Der Snapshot enthält jede gewöhnliche und partitionierte Tabelle dieses Schemas
    einschließlich `django_migrations`; Views, Sequenzen und Fremdtabellen gehören nicht dazu. Die Tabellenliste
    liest der Adapter innerhalb der Snapshot-Transaktion.
18. **PostgreSQL: Verifikation.** Der Adapter vergleicht in derselben Transaktion je Tabelle die Zeilenzahl der
    Kopie mit der der Quelle. Eine Abweichung löst `ROLLBACK` aus.
19. **PostgreSQL: Rechte.** Der Datenbankbenutzer braucht keine Superuser-Rechte:

    | Recht | Wofür |
    |---|---|
    | `CREATE` auf der Datenbank | `CREATE SCHEMA koalixcrm_v1_snapshot` |
    | `SELECT` auf allen Tabellen des Django-Schemas | Kopieren und Zählen |

    Ein fehlendes Recht ist ein Snapshot-Fehlschlag mit der Fehlermeldung der Datenbank als Ursache.
20. **Speicherplatz.** Der Adapter schätzt den Platzbedarf nicht vorab. Ein Schreibfehler beendet den Versuch;
    PostgreSQL rollt zurück, SQLite entfernt die Zwischendatei. Die Meldung nennt die Ursache.
21. **Erkennung.** Eine Funktion der Fassade liefert die Orte der bestehenden Snapshots. Status, Erinnerung,
    Existenzprüfung und Löschen nutzen ausschließlich sie.

    | Datenbank | Ein Snapshot besteht, wenn |
    |---|---|
    | SQLite | im Verzeichnis der Datenbankdatei ein Eintrag mit Präfix `<db>.v1.14-backup-` und Endung `.sqlite3` liegt (Zeichenvergleich, keine Glob-Auswertung; die Datenbankdatei selbst ist ausgenommen) |
    | PostgreSQL | das Schema `koalixcrm_v1_snapshot` in `pg_namespace` besteht |

22. **Löschen.** Nur `v1_snapshot_delete --confirm-delete` ruft die Löschfunktion der Fassade auf.

    | Datenbank | Löschen |
    |---|---|
    | SQLite | entfernt jede erkannte Snapshot-Datei; die Datenbankdatei bleibt |
    | PostgreSQL | `DROP SCHEMA koalixcrm_v1_snapshot CASCADE` in einer Transaktion; keine andere Tabelle wird berührt |

### C. Fehlersemantik

23. **Ein Abbruchweg.** Jeder Abbruch wirft `CommandError`. Django gibt die Meldung auf stderr aus und beendet
    den Prozess mit Exit-Code 1. Es gibt keinen weiteren Fehler-Exit-Code. Die Entrypoints geben diesen Code
    unverändert weiter.
24. **Garantien je Abbruchweg.**

    | Abbruch | Schema und `django_migrations` | Snapshot-Artefakt |
    |---|---|---|
    | Klassifikation nicht möglich | unverändert | keines |
    | Zustand Älter | unverändert | keines |
    | Gate verweigert | unverändert | keines |
    | PostgreSQL-Schema besteht bereits | unverändert | bestehendes Schema unverändert |
    | SQLite-Datei gleichen Namens besteht | unverändert | bestehende Datei unverändert |
    | Snapshot nicht anlegbar oder nicht verifizierbar | unverändert | SQLite: keine Datei mit Snapshot-Namen; PostgreSQL: kein Schema |
    | Fehler in Schritt 5 bis 7 oder in `migrate` | nicht garantiert | Snapshot besteht |

25. **Fail-closed.** Jede unerwartete Ausnahme in den Schritten 1 bis 4 beendet den Befehl mit Exit-Code 1, bevor
    ein Schritt schreibt. Allein Schritt 8 fängt Ausnahmen ab: ein Fehler beim Prüfen des Snapshots wird
    protokolliert und ändert den Exit-Code nicht. Schritt 8 läuft nur in erfolgreichen Läufen; ein abgebrochener
    Lauf schreibt seine Abbruchmeldung statt der Erinnerung.
26. **Keine Rückabwicklung nach Schritt 4.** Ein Fehler in den Schritten 5 bis 7 oder in `migrate` rollt weder den
    Snapshot noch Teile des Schemas zurück. Der Snapshot und das Backup des Betreibers sind der Weg zurück.
27. **Gate-Auswertung.** Das Gate vergleicht den Wert der Variable bei jedem Lauf exakt (Zeichenvergleich, ohne
    Normalisierung) mit der Konstante des Pakets. `KOALIXCRM_V1_SNAPSHOT` wird mit demselben exakten Vergleich
    gegen `skip` geprüft; jeder andere Wert gilt wie ein fehlender Wert.
28. **Meldungstexte an einer Stelle.** Alle Texte der Verweigerung, des Abbruchs bei Zustand Älter, der
    Snapshot-Fehler, des bestehenden Snapshots, der Erinnerung und der Warnung bei `skip` stehen im Baustein
    Meldungstexte. Dort stehen auch Variablenname und Wert. Befehle, Entrypoints und Tests verwenden diese
    Definitionen; keine andere Stelle formuliert sie.
29. **Log-Kanal.** Erinnerung und Warnung bei `skip` schreibt das Paket mit Stufe WARNING über ein Python-Logger-Objekt
    unter dem Paketnamen. Ohne konfiguriertes `LOGGING` schreibt Pythons Standard-Handler WARNING-Einträge auf
    stderr. Das Paket schreibt keine Zeileninhalte in Logs oder Meldungen.
30. **Entrypoints.** Beide Entrypoints rufen `sync_split_migrations` und `migrate --noinput` ohne
    Fehlerunterdrückung auf. Sie enthalten weder Gate- noch Snapshot-Logik. Der Produktions-Entrypoint setzt als
    Standardwert von `DJANGO_SETTINGS_MODULE` das eingebaute Modul
    `projectsettings.settings.production_docker_postgres_settings`; `projectsettings/wsgi.py` nennt denselben
    Modulpfad (REQ-0047).

### D. CI-Nachweis

31. **Wiederverwendbarer Workflow.** Eine eigene Workflow-Datei (`on: workflow_call`) enthält den Nachweis.
    `test.yml` ruft sie als Job bei Push und Pull Request auf `main` und `develop` auf. `release.yml` ruft sie als
    Job vor dem Job `release` auf; `release` setzt `needs` auf diesen Job, und ein Fehlschlag verhindert das
    Release. Der Workflow läuft mit `permissions: contents: read` und benötigt keine Secrets.
32. **Ein Ort für den Quellstand.** Der Git-Tag `v1.14.2` steht als Variable `env` an genau einer Stelle dieses
    Workflows. Ein zweiter Checkout im Unterverzeichnis `koalixcrm-v1` liest den Tag aus dieser Variable.
33. **Zwei Generationen, ein Datenträger.**

    | Generation | Interpreter | Installation | Zweck |
    |---|---|---|---|
    | 1.14.2 | Python 3.10, eigenes Virtualenv | `install_requires` des Tags plus `factory_boy` | Datenbank bauen, befüllen, Ausgangsmanifest schreiben |
    | v2 (aktueller Stand) | Python 3.13, eigenes Virtualenv | Abhängigkeiten des aktuellen Stands | Upgrade ausführen, vergleichen, prüfen |

    Die v2-Seite verwendet das eingebaute Produktions-Settings-Modul und wählt die Datenbank über `SQL_ENGINE`,
    `SQL_DATABASE`, `SQL_USER`, `SQL_PASSWORD`, `SQL_HOST` und `SQL_PORT`; die 1.14-Seite erhält dieselben Werte
    über ihr Settings-Modul. Beide Generationen teilen ausschließlich die Datenbank (SQLite-Datei in einem Temp-Verzeichnis oder
    PostgreSQL-Container des Workflows). Sie importieren nichts voneinander; das Test-Modul ruft die 1.14-Seite als
    Unterprozess mit dem Interpreter und dem Settings-Modul der 1.14-Seite auf. Das Settings-Modul der 1.14-Seite
    stammt vom Test-Code, erbt die Basis-Einstellungen des Tags und liest `DATABASES` aus denselben
    `SQL_*`-Variablen.
34. **Testdaten über 1.14-Factories.** Ein Seed-Skript im Test-Verzeichnis des v2-Repositorys läuft unter dem
    1.14-Interpreter und befüllt die Datenbank über die Modelle und Factories des Tags. Die Werte sind fest
    (keine zufälligen Faker-Werte, feste Daten); mindestens ein Feld trägt Nicht-ASCII-Zeichen.
35. **Ausgangsmanifest.** Nach dem Befüllen liest dieselbe 1.14-Seite die Datenbank per SQL und schreibt ein
    JSON-Manifest: Zeilenzahl jeder Tabelle und die Feldwerte von mindestens drei Datensätzen je Entitätsgruppe.
    Der Vergleich stützt sich damit nicht auf die Konstanten des Seed-Skripts.
36. **Vergleich in einem pytest-Modul.** Ein pytest-Modul im Test-Verzeichnis des v2-Repositorys unter dem
    v2-Interpreter besitzt Ablauf, Zuordnungstabelle und Vergleich:

    | Verantwortung | Inhalt |
    |---|---|
    | Ablauf | Verweigerung, Upgrade, zweiter Lauf, zweiter Versuch gegen bestehendes Schema als Unterprozess-Aufrufe |
    | Zuordnungstabelle | eine Datentabelle: 1.14-Tabelle und Feld, v2-Tabelle und Feld je Entitätsgruppe von REQ-0043 AC-4 |
    | Vergleich | Zeilenzahlen und Feldwerte gegen das Manifest; Fehlermeldung nennt die Entität |
    | Snapshot-Prüfung | Zeilenzahlen je 1.14-Tabelle und Primärschlüssel von `crm_contact` gegen das Manifest |
    | Idempotenz | zweiter Lauf ändert weder Schema, Protokoll, Zeilen noch Snapshot-Anzahl |

    Die Workflow-Datei enthält nur Umgebungsaufbau und einen pytest-Aufruf; der Nachweis läuft lokal mit denselben
    Umgebungsvariablen. Ohne diese Variablen überspringt sich das Modul.
37. **Matrix und PostgreSQL.** Der Workflow läuft als Matrix mit den Werten `sqlite` und `postgresql`. Im Fall
    `postgresql` startet ein Schritt des Workflows den PostgreSQL-Container mit `docker run` und wartet auf seinen
    Healthcheck; ein Service-Container scheidet aus, weil GitHub Actions in `services.<id>.image` keine Variable
    `env` auflöst. Der Container trägt die Hauptversion 16, festgelegt in einer Variable `env` des Workflows an
    genau einer Stelle. Der Datenbankbenutzer
    ist kein Superuser und besitzt die Datenbank; damit belegt der Lauf, dass die Rechte aus Punkt 19 genügen.
38. **Entrypoint-Prüfung.** Die Verweigerungsprüfung für den Container baut das Image aus
    `docker/prod/Dockerfile.django` des Checkouts und startet es mit seinem Entrypoint und dem eingebauten
    Settings-Modul (Standardwert, keine Überschreibung von `DJANGO_SETTINGS_MODULE`) gegen dieselbe Datenbank.
    Der Test injiziert kein eigenes Settings-Modul; Datenbank, `SECRET_KEY` und `DJANGO_ALLOWED_HOSTS` kommen
    ausschließlich aus Umgebungsvariablen. Im SQLite-Lauf setzt der Test `SQL_ENGINE` auf den SQLite-Treiber und
    `SQL_DATABASE` auf die in den Container eingebundene Datei. Der Test prüft Exit-Code ungleich 0 und dass
    `gunicorn` nicht gestartet ist.

### E. Wiederherstellung (Dokumentation, kein Befehl)

39. **Nur Dokumentation.** Das System bietet keinen Wiederherstellungsbefehl. `docs/migration-v1.14.0-to-v2.0.0.md`
    beschreibt je Quelle ein Verfahren innerhalb dieser Grenzen:

    | Quelle | Form des Verfahrens | Grenze für die Dokumentation |
    |---|---|---|
    | SQLite-Snapshot-Datei | Anwendung stoppen, Datenbankdatei durch eine Kopie der Snapshot-Datei ersetzen, 1.14.x-Software starten | die Snapshot-Datei ist eine vollständige Datenbankdatei; veraltete `-wal`- und `-shm`-Dateien der ersetzten Datenbank entfallen; die Snapshot-Datei bleibt erhalten |
    | PostgreSQL `pg_dump` | Standardwiederherstellung des Dumps in eine leere Datenbank | kein Bezug zum Snapshot |
    | PostgreSQL-Snapshot-Schema | v2-Tabellen aus dem Django-Schema entfernen, mit der 1.14.x-Software ein leeres 1.14-Schema anlegen, Daten je Tabelle aus `koalixcrm_v1_snapshot` einfügen, `django_migrations` aus dem Snapshot ersetzen, Sequenzen mit den Mitteln der 1.14.x-Software zurücksetzen | derselbe Datenbankserver und dieselbe Datenbank; der Snapshot trägt keine Indizes, Constraints und Sequenzen und ist ohne das 1.14-Schema keine lauffähige Datenbank; die Fremdschlüssel von Django sind aufschiebbar, das Einfügen läuft in einer Transaktion |

40. **Prüfung der Wiederherstellung.** Jedes Verfahren endet mit dem Vergleich der Zeilenzahlen von `crm_contact` und
    `django_migrations` und der Aussage, dass danach die 1.14.x-Software läuft.

## Why

- **Eigenes Paket (§1 bis §3):** Drei Befehle teilen Erkennung, Gate und Meldungen; ein Paket ohne Modelle läuft
  auf einer 1.14-Datenbank und ohne Änderung von `INSTALLED_APPS`.
- **Reihenfolge mit Schreibgrenze (§5, §6):** Nur eine feste Folge „lesen, bestätigen, sichern, dann schreiben“
  stellt sicher, dass kein Abbruch vor dem Snapshot Daten verändert hat.
- **Kein Eingriff in `migrate` (§8):** Die Schutzschicht bleibt an der Stelle, die der dokumentierte Pfad
  durchläuft, und beeinflusst weder Test-Datenbanken noch Fremdbefehle.
- **Backup-API und transaktionales DDL (§11, §16):** Beide Mechanismen liefern je Datenbanksystem die
  Konsistenz- und Atomaritätsgarantie, die REQ-0040 verlangt, ohne Zusatzprogramme.
- **Eine Erkennungsfunktion (§21):** Status, Erinnerung, Überschreibschutz und Löschen können nicht
  auseinanderlaufen.
- **Ein Exit-Code und zentrale Texte (§23, §28):** Die Entrypoints leiten den Code unverändert weiter, und der
  Wortlaut der Verweigerung hat genau eine Quelle, die Tests prüfen.
- **Zwei Virtualenvs, 1.14-Factories, Manifest (§33 bis §35):** Nur der echte 1.14-Code erzeugt die Datenbank, wie
  Betreiber sie besitzen, und das Manifest macht den Vergleich unabhängig vom Seed.
- **Eingebautes Settings-Modul im Container-Test (§30, §38):** Die Verweigerungsprüfung läuft gegen genau das
  Modul, das Betreiber erhalten, und nicht gegen ein Test-Double.
- **Wiederverwendbarer Workflow (§31):** Test- und Release-Pfad führen dieselbe Definition aus.

## Consequences

- Good, because ein Betreiber ohne Bestätigung nie ein Schema verliert; der Container startet nicht.
- Good, because der PostgreSQL-Snapshot ohne Zusatzprogramm und mit Standardrechten entsteht und atomar ist.
- Good, because Status, Erinnerung und Löschen genau eine Erkennung teilen.
- Good, because das Release-Gate das Upgrade gegen eine echte 1.14-Datenbank auf beiden Datenbanksystemen belegt.
- Bad, because ein direkter `migrate`-Aufruf ungeschützt bleibt; nur Dokumentation und Release Notes weisen darauf hin.
- Bad, because der PostgreSQL-Snapshot Daten ohne Indizes, Constraints und Sequenzen hält und im selben
  Datenbankserver liegt; ein Serververlust vernichtet Quelle und Snapshot.
- Bad, because der SQLite-Snapshot den Speicherplatz einer zweiten Datenbankkopie belegt und bei gleichzeitigem
  Schreiben fehlschlägt (fail-closed).
- Bad, because Fehler nach dem Snapshot (Schritte 5 bis 7, `migrate`) keine automatische Rückabwicklung kennen.
- Bad, because die CI zwei Python-Generationen und einen PostgreSQL-Container aufbaut und länger läuft als die
  übrigen Checks.

## Confirmation

- Ein Unit-Test je Zustand (Leer, v2, 1.14, Älter) prüft die Klassifikation, ein Test mit
  `django_migrations` ohne `PRIMARY KEY` prüft das Lesen des alten Tabellenschemas.
- Ein Test prüft, dass die Klassifikation nur `SELECT` ausführt (aufgezeichnete Statements).
- Ein Test prüft die Reihenfolge der Schritte 1 bis 8 und dass vor Schritt 5 kein schreibendes Statement auf das
  Django-Schema läuft.
- Ein Test prüft die Abbruchtabelle (§24) je Zeile: Schema, `django_migrations` und Snapshot-Artefakt.
- Ein Test prüft, dass Schritt 5 und 6 bei `postgresql` nicht laufen.
- Ein Test prüft, dass das Paket keine Datei von `koalixcrm` außer sich selbst importiert.
- Ein Test prüft Erkennung, Anlegen, Überschreibschutz und Löschen je Datenbanksystem; der PostgreSQL-Fall läuft
  in der CI gegen den PostgreSQL-Container des Workflows (§37).
- Ein Test prüft, dass `migrate` allein weder Zuordnung, Gate noch Snapshot auslöst.
- Der CI-Nachweis aus §31 bis §38 läuft bei jedem Pull Request und blockiert das Release.
- Ein Review prüft, dass `docs/migration-v1.14.0-to-v2.0.0.md` die drei Verfahren aus §39 enthält und
  `pg2sqlite.py` sowie `pre_migrate_cleanup.py` an keiner Stelle nennt (REQ-0044).

## More Information

- Der Stand der Technik bei selbst gehosteten Anwendungen ist ein Backup durch den Betreiber, das die Software
  per Bestätigung erzwingt, oder eine automatische Sicherung der Software selbst. Diese Entscheidung kombiniert
  beides: Bestätigung als Gate, Snapshot als Absicherung ohne Zusatzwerkzeug. Django selbst bietet kein
  Backup-Gate vor `migrate`.
- Der Datenerhalt der Partei-Migration selbst belegen die Verify-Migrationen der Contacts-App (ADR-0001); der
  CI-Nachweis dieses ADR belegt ihn gegen eine echte 1.14-Datenbank.
