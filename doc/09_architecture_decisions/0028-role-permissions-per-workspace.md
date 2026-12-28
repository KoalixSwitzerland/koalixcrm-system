---
id: ADR-0028
status: accepted
date: 2026-12-28
decision-makers: Product Owner KoalixCRM, dev-kxcrm-architect
jira: koalixcrm#429
conforms-to: ORG-BE-ADR-0013 (mit den Abweichungen unter «More Information»), ORG-BE-ADR-0014 §9, §10
addresses: REQ-0053, REQ-0054
---

# Rechte pro Rolle: Policy je App, Projektion auf Gruppen, Einschränkung pro Workspace in einem Auth-Backend

Gilt für das Open-Source-Backend (PyPI-Paket `koalix-crm` und Docker-Image). Das geschlossene Frontend enthält
keine Rechteregel; es erhält die Folgen ausschliesslich über die öffentliche REST-API (HTTP 403, ausgelassene
Kostenfelder). Das Backend bleibt für Dritte aus PyPI installierbar.

## Context and Problem Statement

- Django beantwortet `user.has_perm()` ohne Workspace. `Group.permissions` vereinigt die Rechte über alle
  Workspaces: Wer in A Viewer und in B Admin ist, trägt die Rechte des Admins auch nach A.
- REST (`DjangoModelPermissions`), Admin-Seiten, Inlines, Admin-Menü und Aktionen fragen Django nach Rechten.
  Die Regel gilt an allen diesen Stellen gleich (REQ-0053).
- Das Paket läuft in fremden Projekten mit fremden Einstellungen. Eine fehlende Einstellung darf keine Rechte
  öffnen, auch unter einem Server, der keine Systemchecks ausführt.

Welche Rolle was darf, steht in [REQ-0053](../01_introduction_and_goals/requirements/REQ-0053.md). Diese
Entscheidung legt fest, wo die Tabelle steht und wie das Backend sie durchsetzt.

## Decision Drivers

- Fail-closed: Ein Recht ohne deckende Rolle im aktiven Workspace ist verweigert.
- Eine Regel an einer Stelle für REST und Django-Admin.
- Die Zahl der Abfragen zur Rollenauflösung hängt nicht von der Zahl der geprüften Rechte ab.
- Die Rechte einer Rolle sind je App lesbar und im Review prüfbar.

## Considered Options

- **Auth-Backend, das Rechte ausschliesslich entzieht, über projizierten Gruppenrechten** (gewählt).
- **DRF-Permission-Klasse plus Admin-Mixins** — rejected: Django hat für jede Admin-Klasse, jedes Inline, das
  Menü und jede Aktion eigene Prüfmethoden. Jede Admin-Klasse ohne Mixin, auch die eines Einbetters oder
  Plugins, prüft ohne Workspace und niemand bemerkt es.
- **Rollenprüfung allein über Gruppenrechte** — rejected: `Group.permissions` kennt keinen Workspace; die
  Rechte aller Rollen wirken in jedem Workspace des Benutzers.
- **Rechte direkt aus den Rollen, ohne Gruppenrechte** — rejected: Ausserhalb eines Requests und in Apps, die
  Gruppenrechte lesen, hat niemand Rechte; das Gruppenformular zeigt nichts Nachvollziehbares; die
  organisationsweit festgelegte Projektion entfällt. Allein das Dienstkonto erhält seine Rechte direkt (§21).
- **Framework für Objektrechte (django-guardian)** — rejected: Die Rechte hängen an Workspace, Belegart und
  Eigentümer, die die Daten bereits tragen; eine Rechtezeile je Datensatz verdoppelt diese Angaben.

## Decision Outcome

Jede App beschreibt die Rechte ihrer Modelle in einer Policy, eine Projektion schreibt sie auf die Gruppen,
und `koalixcrm.core.auth_backends.WorkspaceRoleBackend` entzieht je Request alles, was die Rollen im aktiven
Workspace nicht decken.

```mermaid
flowchart TD
    Q["has_perm(Benutzer, app.codename)"] --> SU{"aktiver Superuser?"}
    SU -- ja --> OK["erlaubt (Django fragt kein Backend)"]
    SU -- nein --> AN{"anonym, inaktiv oder<br/>App ausserhalb koalixcrm?"}
    AN -- ja --> PASS["keine Aussage:<br/>nächstes Backend entscheidet"]
    AN -- nein --> SA{"Dienstkonto?"}
    SA -- ja --> SYS{"in SYSTEM?"}
    SYS -- ja --> OK2["erlaubt"]
    SYS -- nein --> NO["PermissionDenied"]
    SA -- nein --> CTX{"Workspace-Kontext"}
    CTX -- "kein Request" --> PASS
    CTX -- "Request ohne Workspace" --> NO
    CTX -- "Workspace aktiv" --> ROLE{"decken die Rollen<br/>dort das Recht?"}
    ROLE -- nein --> NO
    ROLE -- ja --> PASS
    PASS --> MB["ModelBackend: projizierte Gruppenrechte"]
```

### A. Policy

1. **Eine Policy je App.** Jede App beschreibt in `<app>/permission_policy.py` ausschliesslich die Rechte ihrer
   eigenen Modelle, als Tabelle Entität × Rolle mit den Stufen aus REQ-0053.
2. **Eine Schnittstelle.** Das Modul bietet `permissions_for_role(role) -> set[codename]` ohne App-Label.
   `core/role_policy.py` sammelt die Module der installierten koalixcrm-Apps und setzt das Label davor.
3. **Keine Blanko-Grundlage.** Eine Rolle hat ausschliesslich, was eine Zeile ihr gibt. Die Policy der App
   `accounting` gibt keiner wählbaren Rolle etwas, weil ihre Modelle keinem Workspace gehören.
4. **Jedes Modell eine Zeile.** Ein Systemcheck meldet jedes eigene Modell in keiner oder mehr als einer Zeile,
   jeden unbekannten Modellnamen und jede App ohne Policy. Zeilen ohne Rechte sind eigene Zeilen.
5. **SYSTEM ist keine Rolle.** `SYSTEM` ist eine Konstante in `core/role_policy.py`, kein Wert von `Role`.

### B. Entscheidung je Request

6. **Ein Backend entzieht.** `WorkspaceRoleBackend` beantwortet `has_perm` und `has_module_perms`. Es wirft
   `PermissionDenied`; Django bricht die Kette ab, kein späteres Backend vergibt das Recht. Ein gedecktes Recht
   beantwortet es mit `False`, vergeben wird es vom `ModelBackend` aus den Gruppenrechten.
7. **Fälle abschliessend.**

   | Fall | Antwort des Backends |
   |---|---|
   | anonym oder inaktiv | `False` |
   | App ausserhalb von koalixcrm | `False` |
   | Dienstkonto, Recht in `SYSTEM` | `True` |
   | Dienstkonto, Recht nicht in `SYSTEM` | `PermissionDenied`, mit und ohne Workspace |
   | kein Workspace-Kontext (Celery, Kommando, Shell) | `False` |
   | angemeldeter Benutzer im Request ohne Workspace | `PermissionDenied` |
   | Workspace aktiv, Rollen decken das Recht nicht | `PermissionDenied` |
   | Workspace aktiv, Rollen decken das Recht | `False` |

8. **Nur echte Rollenzeilen.** Das Backend liest die `RoleInWorkspace`-Zeilen des Benutzers im aktiven,
   aktivierten Workspace. Es verwendet `roles_in_workspace()` nicht, das dem Superuser und dem Dienstkonto alle
   Rollen zuschreibt.
9. **Workspace aus dem Kontext.** Der aktive Workspace ist der des `WorkspaceContextMiddleware`: in REST der der
   URL, auch bei Token-Anmeldung, weil `process_view` ihn vor der DRF-Anmeldung setzt; im Admin der der
   Session. «Kein Workspace» und «kein Request» sind unterscheidbare Zustände. Nennt die URL keinen aktiven
   Workspace, gilt «kein Workspace».
10. **Keine Prüfung ausser Kontext.** Kein Code ruft `has_perm` innerhalb von `all_workspaces()` auf.
11. **Zwischenspeicher am Benutzerobjekt.** Rollen je Workspace und das Merkmal «Dienstkonto» liegen am
    Benutzerobjekt. Ein Zähler im Prozess, den Änderungen an `RoleInWorkspace`, `ServiceAccountGrant` und
    Gruppenmitgliedschaften erhöhen, verwirft veraltete Einträge. Gruppenrechte speichert Django im
    Benutzerobjekt (`_perm_cache`); das Backend entzieht davor und bleibt so auch bei altem Cache wirksam.

### C. Einbettung

12. **Backend selbst einsetzen.** `CoreConfig.ready()` setzt das Backend an die erste Stelle von
    `AUTHENTICATION_BACKENDS`, wenn es dort nicht steht. Die Zusicherung gilt damit unter jedem Server.
13. **Fehlkonfiguration melden.** Ein Systemcheck meldet einen Fehler, wenn die konfigurierte Liste das Backend
    nicht an erster Stelle führt oder wenn `WorkspaceContextMiddleware` fehlt.
14. **REST ohne Kontext verweigern.** Die zentrale Workspace-Prüfung aller DRF-Views verweigert mit 403, wenn
    der Workspace der URL nicht der aktive Kontext ist. Superuser und Dienstkonto sind ausgenommen.
15. **Kein `get_user`.** Das Backend meldet niemanden an und bietet kein `get_user`; Django wählt es nie als
    Anmelde-Backend einer Session, auch nicht im Test-Client.

### D. Projektion und Gruppen

16. **Gruppenrechte sind Ausgabe.** Für jede Gruppe mit Rolle oder mit Präfix `koalixcrm:` oder `oidc:` setzt
    die Projektion genau die Vereinigung der Rechte aller ihrer Rollenzeilen. Sie entfernt jedes andere Recht
    und protokolliert es mit Gruppe und Codename.
17. **Auslöser.**

    | Ereignis | Wirkung, jeweils nach dem Commit |
    |---|---|
    | Rollenzeile gespeichert, gelöscht, per `bulk_create` oder `QuerySet.update` geschrieben | bisherige und neue Gruppe |
    | Gruppe mit Präfix gespeichert | diese Gruppe |
    | Workspace angelegt | Gruppen dieses Workspace |
    | `post_migrate` der letzten App | alle Gruppen |
    | `manage.py project_group_permissions [--dry-run]` | alle Gruppen; der Probelauf schreibt nichts |

18. **Reihenfolge nach `migrate`.** Der Empfänger läuft beim Signal der letzten App mit Modellen, legt die
    Permission-Zeilen aller koalixcrm-Apps selbst an (unabhängig von der Reihenfolge in `INSTALLED_APPS`),
    dann die Gruppen je Workspace, dann die Projektion. Solange eine koalixcrm-App
    offene Migrationen hat, tut er nichts.
19. **Eine Gruppe je Rolle.** Für jede Rolle, die in einem Workspace an keiner Gruppe hängt, entsteht
    `koalixcrm:<workspaceId>:<rolle>` mit ihrer Rollenzeile, ohne Mitglieder. Trägt eine bestehende Gruppe
    dieses Namens Mitglieder, bindet das System sie nicht und protokolliert eine Warnung: Es weist niemandem
    eine Rolle zu.
20. **Nur die Projektion schreibt.** Ein `m2m_changed`-Empfänger auf `Group.permissions` weist jedes Schreiben
    an einer Präfix-Gruppe ausserhalb der Projektion ab, aus beiden Richtungen der Beziehung. Das
    Gruppenformular sperrt das Feld und erklärt es.

### E. Dienstkonto und Plattformobjekte

21. **Dienstkonto aus SYSTEM.** Das Dienstkonto (`core.ServiceAccountGrant`) erhält seine Rechte direkt vom
    Backend, nie über eine Gruppe. Die Einstellung `M2M_MICROSERVICE_GROUP_NAME` besteht nicht.

    | Aufruf (REQ-0054 AC-6) | Codenames in `SYSTEM` |
    |---|---|
    | PDF-Auftrag lesen, ändern | `core.view_pdfexportprocess`, `core.change_pdfexportprocess` |
    | Vorlage samt Dateien, Benutzerprofil | `djangoUserExtension.view_documenttemplate`, `.view_userextension` |
    | Beleg verschachtelt | `contract_object_management.view_` je Belegart |
    | Beleganhang anlegen | `contract_object_management.add_commercialdocuments3media` |
    | Berichtsdaten | `accounting.view_accountingperiod`; `reporting.view_project`, `.view_reportingperiod`, `.view_humanresource`, `.view_resourceprice` |

22. **Konten nur durch Superuser.** Kein Rollenrecht betrifft ein Modell ausserhalb von koalixcrm. Die
    Admin-Klassen für Benutzer und Gruppen und die der Plattformobjekte verlangen zum Anlegen, Ändern und
    Löschen `is_superuser`, unabhängig von von Hand vergebenen Rechten.
23. **Gemeinsame Stammdaten.** `SHARED_MASTER_DATA` enthält auch die Status- und Typentabellen der App
    `reporting`.

### F. Regeln über das Modellrecht hinaus

24. **Ein Ort für Belegzeilen.** `contracts/document_access.py` beantwortet als einzige Stelle, welche
    Belegarten ein Benutzer liest oder ändert: je Art `has_perm('…view_<art>')` beziehungsweise `change_<art>`.
    Listenfilter, Objektprüfungen, Anlegen, Verschieben und Admin-Inlines verwenden sie.
25. **Modellrecht der Zeilen.** Die Policy von `contracts` leitet die Codenames der Zeilenmodelle aus den
    Rechten auf die Belegarten beziehungsweise den Vertrag ab. Das Modellrecht allein gewährt keine Zeile.

    | Prüfung | Regel |
    |---|---|
    | Liste, Detail | nur Zeilen, deren konkreter Beleg lesbar ist |
    | Anlegen, Ändern, Löschen | konkreter Beleg änderbar |
    | Verschieben | bisheriger und neuer Beleg änderbar |
    | Zeile ohne konkreten Beleg | für keine Rolle zugänglich |
    | Admin-Inline | fragt das Recht am Modell der übergeordneten Admin-Seite |
    | Dienstkonto | ausschliesslich `SYSTEM`, ohne Ableitung aus dem Beleg |

26. **Eigene Zeilen deklariert.** Eine Policy mit Stufe E bietet zusätzlich
    `own_rows_for_role(role) -> set[codename]` und je Modell den Weg zum Benutzer: `Work` über
    `human_resource__user__user`, `PDFExportProcess` über `triggered_by`.
27. **Breiteste Rolle gewinnt.** Die Einschränkung auf eigene Zeilen gilt je Recht und nur, wenn jede Rolle des
    Benutzers im Workspace, die dieses Recht gibt, es auf eigene Zeilen beschränkt. Eine Funktion in `core`
    liefert den gefilterten QuerySet; REST, Admin, Inlines, Aktionen und Zeiterfassungsmaske verwenden sie, auch
    für die Wahl und die Prüfung der `human_resource`.
28. **REST-Aktionen nennen Rechte.** Eine View führt je Aktion `action_permissions`; die genannten Codenames
    ersetzen die Zuordnung nach HTTP-Methode und gelten alle. Jede schreibende Aktion hat einen Eintrag. Jede
    View unter einer Workspace-Route verlangt ein Modellrecht.
29. **Admin-Aktionen nennen Rechte.** Jede Aktion trägt `required_permissions`; ein gemeinsames Admin-Mixin
    bietet sie nur an, wenn der Benutzer alle hat. Eine Aktion ohne Angabe sieht nur der Superuser. Djangos
    `permissions=` genügt nicht, weil es eine der genannten Berechtigungen ausreichen lässt.
30. **Ein Ort für PDF-Rechte.** Eine Zuordnung Quellmodell → Codenames (REQ-0053 AC-7) gilt für die
    Admin-Aktion «Create PDF» und für die `report-data`-Aktionen.
31. **Kosten einheitlich ausblenden.** Admin-Listen, Formulare und Serializer fragen
    `reporting.view_resourceprice`.
32. **Nachschlage-Endpunkte schliessen.** Die Nachschlage- und Autocomplete-Endpunkte des Admin-Frameworks
    liefern ausschliesslich Zeilen, die das Admin des Modells dem Benutzer zeigt. Die Prüfung `is_staff` allein
    genügt nicht. Filter aus der Anfrage gelten nur, wenn ein `limit_choices_to` sie vorgibt: Eine Antwort, die von einem
    frei gewählten Filter abhängt, verrät dessen Wert.

### G. Bestehende Datenbanken

33. **Rollenwerte migrieren.** Eine Datenmigration in `core` setzt `editor`, `commenter` und `line_manager` auf
    `viewer` und führt Dubletten in (Gruppe, Workspace, Rolle) zusammen.
34. **Upgrade ohne Zuweisung.** Der Pfad `sync_split_migrations`, `migrate` aus
    [ADR-0026](0026-safeguarded-upgrade-from-1-14.md) legt Permissions, Gruppen und Projektion über
    `post_migrate` an. Gruppen ohne Präfix behalten ihre Rechte; im Workspace wirken davon nur die, die eine
    Rolle des Benutzers deckt.

## Why

- Ein Backend, das wirft, erreicht alle Prüfungen von Django und DRF, ohne dass eine View oder Admin-Klasse es
  kennen muss (§6).
- Entziehen statt vergeben hält `Group.permissions` als einzige Quelle der Rechte von Personen; eine
  nachlaufende Projektion kann im Workspace nie mehr gewähren als die Rollenzeile (§6, §16).
- Selbst einsetzen und melden schützt auch den Einbetter, dessen Server keine Systemchecks ausführt (§12, §13).
- Die Policy je App legt eine Änderung der Rechte als Diff neben die Modelle (§1, §4).

## Consequences

- Good, because REST, Admin, Inlines, Menü und Aktionen dieselbe Antwort erhalten.
- Good, because eine entzogene Rolle ab dem nächsten Request wirkt.
- Good, because jedes neue Modell ohne Zeile auffällt und bis dahin niemandem ausser dem Superuser gehört.
- Bad, because nach einem Upgrade kein Benutzer ausser dem Superuser in einem Workspace Rechte hat, bis er
  Mitglied einer Rollengruppe ist. Die Betriebsanleitung nennt diesen Schritt.
- Bad, because `get_all_permissions()` die Vereinigung ohne Workspace liefert; Code prüft mit `has_perm`.
- Bad, because `has_perm(recht, obj)` für Nicht-Superuser immer `False` ergibt; Objektregeln stehen in §24 bis
  §27.
- Bad, because ausserhalb eines Workspace-Requests die Gruppenrechte über alle Workspaces gelten. Das betrifft
  Code ohne Benutzer-Request und Views eines Einbetters ohne Workspace im Pfad.
- Bad, because `ready()` eine Einstellung des Einbetters ergänzt. Mit einem zweiten Backend verlangt
  `login()` für einen Benutzer, der nicht aus `authenticate()` stammt, die Angabe des Backends.
- Bad, because rohes SQL, Fixtures und `group.workspace_roles.add()` keine Projektion auslösen; der nächste
  `migrate`-Lauf oder das Kommando gleicht aus.
- Bad, because ein Superuser die Rolle der leeren Standardgruppe nicht dauerhaft entziehen kann: §19 legt die
  Zeile wieder an.

## Confirmation

- Ein Test prüft je Rolle und Modell die Codenames gegen die Tabelle aus REQ-0053.
- Ein Test mit Viewer in A und Admin in B prüft REST, Admin-Seite, Inline, Menü und Aktion in A.
- Ein Test prüft jeden Fall der Tabelle in §7 und die Abfragezahl der Admin-Startseite bei der Rollenauflösung.
- Ein Test startet mit Einstellungen ohne Backend und ohne Middleware und prüft Check-Fehler und Verweigerung.
- Ein Test läuft über alle registrierten Admins und Views und meldet Aktionen ohne Rechteangabe sowie
  Workspace-Views ohne Modellrecht.
- Ein Test prüft die Projektion je Auslöser, ihre Idempotenz, den Probelauf und die Abweisung nach §20.
- Ein Test ruft als Dienstkonto jeden Aufruf aus §21 erfolgreich auf und erhält ausserhalb davon 403.

## More Information

- Abweichungen von ORG-BE-ADR-0013, gebunden in [ADR-0022](0022-backend-architecture-org-binding.md):

  | Punkt | KoalixCRM | Grund |
  |---|---|---|
  | Mechanismus der Einschränkung je Workspace | Auth-Backend statt DRF-Permission-Klasse | die Regel gilt auch im Django-Admin; ein werfendes erstes Backend entzieht Rechte |
  | Rechte des Dienstkontos | direkt aus `SYSTEM`, ohne Trägergruppe | eine mit Personen geteilte Gruppe gäbe ihnen `SYSTEM`-Rechte (REQ-0054 AC-6) |
  | erste Policy | eng, keine Blanko-Menge | die Rechte der Tabelle gelten ab der ersten Projektion |

- Verwandt: [ADR-0024](0024-master-data-governance-canonical-core-tenant-periphery.md) (Stammdaten),
  [ADR-0025](0025-federated-identity-authority-signals.md) (Gruppennamen, Dienstkonto).
