# 0022 — Backend Architecture: Org-Wide ADR Binding

- **Status:** Accepted
- **Date:** 2026-07-05
- **Updated:** 2027-01-01 (rejected writes in `products` and `stock`)

## Context

The KoalixCRM backend is governed by QuantalQ's **org-wide backend-architecture ADRs** (CRUD-REST
API style; Django as a CRUD-only provider with algorithms in workers; `*_api_py` inter-service
contracts; SQS messaging; async `*Process` orchestration; one-file-per-model code structure).
Those ADRs are maintained centrally in the internal `template-backend-dionysos` repository and are
**not reproduced here** — this repo is open source, and the ADR documents are internal QuantalQ
material. This binding is the small, public lookup table that maps the org ADRs' abstract terms to
the concrete names KoalixCRM uses, so the codebase stays self-describing without vendoring the
internal ADRs.

## Decision

KoalixCRM follows the org backend ADRs (0001–0013) as-written, except for the ORG-BE-ADR-0013 deviations listed under "Isolation & authorization layer status". It adopts sections 8 to 10 of ORG-BE-ADR-0014 (group origins, containment of role grants, projection as the only writer of group permissions) and ORG-BE-ADR-0015 (dependency vulnerability gate, org status *proposed*) with the terms below. The abstract terms in those ADRs
bind to the following KoalixCRM concretes:

| Abstract term (org ADR) | KoalixCRM concrete |
|-------------------------|--------------------|
| org SQS command-envelope package | `koalixcrm_mq_commands` (`envelope.py`, `BaseCommand`, command classes) |
| the product's microservice package | `koalixcrm_microservices` (Celery app + SQS poller) |
| the shared `BaseAPIClient` | `koalixcrm.shared.api_client.BaseAPIClient` |
| shared utils package | `koalixcrm_utils` |
| canonical DTO path | `{app}_api_py/dto/{m}.py` (**singular** `dto/`) |
| legacy factory path(s) | none — all factories migrated to `koalixcrm/{app}/tests/factories/{m}_factory.py` (QUAQ2-227) |
| legacy test path(s) | `tests/legacy_crm/` — holds `test_version_increase.py` only (a package-version meta-test asserting `koalixcrm.version.KOALIXCRM_VERSION` bumped; no single app owner). Root cross-cutting tiers `tests/e2e/`, `tests/integration/`, and `tests/test_fork_isolation.py` are ADR-0012 tiers, not legacy. |
| pytest import mode | `prepend` (pytest default) — every `{app}/tests/` and `{app}/tests/factories/` is a Python package (`__init__.py`), so module names stay unique and no `--import-mode=importlib` is needed |
| the group–role–workspace grant model | `koalixcrm.core.models.access.RoleInWorkspace` (`group`, `workspace`, `role`) |
| the group namespace prefixes (org ADR-0014 §8) | internal `koalixcrm:<workspaceId>:<name>`, external `oidc:<tenantAlias>:<name>`. No reserved prefix for the service-account group: every other name is refused for a role |
| the group-namespace module (org ADR-0014 §9) | `koalixcrm/core/group_namespace.py` |
| the issuer-to-tenant registry (org ADR-0014 §9) | `core.OidcTenant`, bound by `Workspace.oidc_tenant` |
| the canonical access module | `koalixcrm/core/access.py` — `roles_in_workspace()`, `is_unrestricted_actor()` (unrestricted-actor predicate), `effective_roles()`, `user_workspaces()` |
| the per-app role-policy module | `koalixcrm/{app}/permission_policy.py`, collected by `koalixcrm/core/role_policy.py` |
| the role-policy projection command | `manage.py project_group_permissions [--dry-run]` |
| the service-account signal | `core.ServiceAccountGrant` (ADR-0025) |
| the service-account permission carrier | none: the permissions come directly from the `SYSTEM` policy (ADR-0028) |
| the product's architect role | `dev-kxcrm-architect` |
| the product's Python QA role | `dev-kxcrm-python-qa-engineer` |
| the QA import-boundary gate | greps `koalixcrm_microservices/*` and `*_api_py/*` for forbidden Django imports |
| default branch | `develop` <!-- corrected main→develop 2026-07-08 (QUAQ2-227); this correction is pending product-owner confirmation --> — the GitHub repository setting still names `main`; see layer status row ORG-BE-ADR-0015 §8 |
| the shipped image(s) (ORG-BE-ADR-0015 §2, §7) | `ghcr.io/<owner>/koalixcrm_django` (`docker/prod/Dockerfile.django`) and `ghcr.io/<owner>/koalixcrm_celery` (`docker/prod/Dockerfile.celery`), both in the `koalixcrm` repository, both on `python:3.13` |
| the test image(s) (§2) | the two images CI builds from the development Dockerfiles through the system compose: the Django test image (`docker/dev/Dockerfile.django`; services `unit-django-runner` and `integration-runner`, also `backend` and `backend-integration`) and the Celery test image (`docker/dev/Dockerfile.celery`; services `unit-celery-runner`, also `celery`). The `pdf-service` image belongs to the `koalixcrm-fop-service` repository and is not a backend image. |
| the exception file (§4) | `.trivyignore.yaml` at the root of the `koalixcrm` repository |
| the central actions repo pin (§5) | `QuantalQ/quaq-tool-001-02-ci-workflows @ <commit SHA>`; the pin sits in the `uses:` lines of the `koalixcrm` workflow files |
| the local scan command (§6) | `make vuln-scan` at the root of the `koalixcrm` repository, no arguments; scans the locally built shipped and test images. The QA role runs it through the `docker-klx` sidecar. |
| the gate status-check name (§7) | `Dependency Vulnerability Gate` (the merge-gate job name in `koalixcrm/.github/workflows/`) |
| the integration branch (§7, §8) | `develop` (bound as the default branch; the repository setting is tracked in the §8 status row) |
| the release branch (§8) | `main` — receives commits only through `release.yml` |
| the Dependabot requirements directories (§8) | `/` (reads `setup.py`) and `/docker/requirements` (`django.txt`, `celery.txt`, `test.txt`); the `github-actions` ecosystem at `/` keeps the central-repo pin current |

## Rejected writes in `products` and `stock`

ORG-BE-ADR-0010 leaves the mapping of domain errors to status codes to the product. The REST write routes of the
apps `products` and `stock` answer every faulty write with HTTP 400 in DRF field-error form (REQ-0061). The shared
implementation lives in `koalixcrm/shared/` and is applied by their view sets and serializers:

1. **Uniqueness before the write.** The model constraints are validated with the server-set workspace; the error
   names the last client-settable field of the constraint.
2. **Uniqueness raced.** An `IntegrityError` rolls the write back and the same validation runs again; it names the
   field. The database message is not parsed, so SQLite and PostgreSQL answer alike. An `IntegrityError` that the
   validation does not explain is not swallowed.
3. **Unknown or read-only input.** An unknown field is refused; a read-only field is refused unless it carries the
   stored value.
4. **Unknown references.** The check of `koalixcrm/shared/workspace_guard.py` refuses them before serializers
   resolve `{"id": ...}`.
5. **Service errors.** A Django `ValidationError` of a posting or process service keeps its field keys at the top
   level of the body.

A refused deletion of a referenced record keeps 409 (REQ-0050), a write on a read-only resource answers 405.
The rule does not apply to other apps; the price fields of documents are governed by ADR-0027 §16.

## Isolation & authorization layer status (org ADR-0008 / ADR-0013)

Org ADR-0013 requires this status to be recorded rather than assumed.

| Layer | Status | Concrete / tracking |
|-------|--------|---------------------|
| ADR-0008 line 1 — scoped model | in force | `WorkspaceScopedModel` + `koalixcrm/core/managers/workspace_aware.py` |
| ADR-0008 line 2 — crypto binding | not applicable yet | no tenant-scoped credential store in this product |
| ADR-0008 line 3 — URL authorization (ADR-0013 layer 0) | in force | `koalixcrm/shared/permissions.py::WorkspaceMembershipPermission`, installed for every DRF view by `koalixcrm/core/apps.py`; a caller holds a role in the `<workspace_id>` of the URL or receives 403 (REQ-0028) |
| ADR-0008 line 4 — RLS | planned | no Postgres RLS policies |
| ADR-0008 line 5 — connection-bound outbound calls | planned | |
| ADR-0013 layer 1 — model permissions | in force | `koalixcrm/shared/permissions.py::ModelPermissionsWithListView`, and `ReadModelPermissions` for read-only lookups via POST |
| ADR-0013 layer 2 — workspace-scoped role narrowing | in force | `koalixcrm.core.auth_backends.WorkspaceRoleBackend`, [ADR-0028](0028-role-permissions-per-workspace.md) |
| ADR-0013 — role-policy projection | in force | `Group.permissions` of role groups is output of `permission_policy.py`, ADR-0028 |
| ADR-0013 — custom actions declare permissions | in force | `action_permissions` on views, `required_permissions` on admin actions |
| ADR-0014 §9 — containment of role grants | in force | `koalixcrm/core/group_namespace.py`, ADR-0025 section 3, REQ-0028 AC-15; tests in `koalixcrm/core/tests/test_group_namespace.py` |
| ADR-0014 §10 — projection as the only writer of an external group's permissions | in force | ADR-0028 §20 |
| ADR-0008 / ADR-0013 negative-test gate | in force | tenant isolation and role narrowing (REQ-0053, REQ-0054) |

Deviations from ORG-BE-ADR-0013, decided in [ADR-0028](0028-role-permissions-per-workspace.md):

| Org rule | KoalixCRM | Reason |
|----------|------------|--------|
| layer 2 is a DRF permission class | an authentication backend, first in `AUTHENTICATION_BACKENDS`, that only raises `PermissionDenied` | the rule also covers the Django admin; Django stops the backend chain on `PermissionDenied`, so a first backend removes rights |
| the service account has a permission-carrier group | permissions directly from `SYSTEM` | a group shared with people would give them `SYSTEM` rights |
| the first policy of an app is the blanket set | narrow from the first projection | the role table of REQ-0053 applies at once |

### Dependency vulnerability gate status (ORG-BE-ADR-0015)

All rows are `planned`; none is in force. The requirements REQ-0029 to REQ-0037 are the tracking
references until implementation issues exist.

| Layer | Status | Concrete / tracking |
|-------|--------|---------------------|
| §2–§4, §7 — merge gate on shipped and test images | planned | job `Dependency Vulnerability Gate` required on `develop`; REQ-0029 (blocking class), REQ-0030 (base-image findings reported), REQ-0031 (`.trivyignore.yaml`) |
| §5 — shared scan from the central repository | planned | pin by full commit SHA, kept current by Dependabot `github-actions`; REQ-0032 |
| §6 — local scan command | planned | `make vuln-scan`; REQ-0033 |
| §7 — weekly release-image scan | planned | workflow on `develop`, images `koalixcrm_django` and `koalixcrm_celery` at the latest release; REQ-0034 |
| §7 — no further gate at release, rebuild, snapshot or deploy | planned | `release.yml`, `docker-django.yml`, `docker-celery.yml` contain no scan step; REQ-0035 |
| §8 — default branch = integration branch | planned | default branch is `main` today; REQ-0036 |
| §8 — Dependabot security updates on | planned | `dependabot/pip/…` branches already exist; REQ-0037 |

### Role vocabulary

KoalixCRM stores roles as `models.TextChoices` (`koalixcrm/core/models/access.py`), not as a role table;
the projection works on the stored value.

| Value | Label |
|-------|-------|
| `admin` | Admin |
| `sales` | Sales |
| `purchasing` | Purchasing |
| `warehouse` | Warehouse |
| `accounting` | Accounting |
| `product_data` | Product Data |
| `project_manager` | Project Management |
| `employee` | Employee |
| `viewer` | Viewer |

The service account is no role: its permissions are declared under the policy constant `SYSTEM`.

## Notes

- Verified against the codebase: `BaseAPIClient` lives in `koalixcrm/shared/api_client.py`; the
  `*_api_py` clients subclass it (`KoalixCRMContactsAPIClient`, `KoalixCRMContractsAPIClient`,
  `KoalixCRMAccountingAPIClient`, …). `*_api_py` packages use a **singular** `dto/` directory
  (`contacts_api_py/dto/`, `products_api_py/dto/`, …). Factories now live per-app under
  `koalixcrm/{app}/tests/factories/{m}_factory.py`, and api_py contract tests under
  `koalixcrm/{app}_api_py/tests/`, per org ADR-0012 (test-code-structure & packaging)
  (migrated in QUAQ2-227; the former root `tests/factories/` tree is gone).
  `koalixcrm_mq_commands` holds `envelope.py` + command classes (its
  `koalixcrm_mq_commands/tests/` package holds the django-free contract test);
  `koalixcrm_microservices` holds `celery_app.py` + `sqs_poller.py`.
- KoalixCRM's DTO directory (`dto/`, singular) differs from other QuantalQ backends. The org ADR
  (code-structure) deliberately leaves the DTO path product-bound, so `dto/` is **canonical** for
  KoalixCRM — not "legacy". The factory/test layout is no longer product-bound: org ADR-0012 fixes
  it org-wide at `koalixcrm/{app}/tests/factories/` and `{app}/tests/`, and KoalixCRM now follows
  that (QUAQ2-227).
- The production Docker image and the public PyPI sdist/wheel exclude all `**/tests/` packages
  (`.dockerignore` + prod-Dockerfile prune step; `setup.py` `find_packages(exclude=…)` +
  `MANIFEST.in` prune), so `factory_boy`/`Faker` never enter the production import graph
  (ADR-0012 packaging rule). Test-only deps are available via `pip install koalix-crm[test]`.

## Consequences

- New backend work in this repo is reviewed against the org ADRs via `dev-kxcrm-architect` /
  `dev-kxcrm-python-qa-engineer`. When the org ADRs change, update only this table — the rules
  themselves are not duplicated here.
