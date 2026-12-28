# Access Control

## Summary

| Aspect | Status | Details |
|--------|--------|---------|
| Authentication Model | Implemented | OIDC Authorization Code Flow with PKCE (browser), OIDC access token Bearer JWT (REST API), OAuth 2.0 Client Credentials Grant (M2M), Django session, HTTP Basic |
| Authorization Model | Implemented | RBAC — role grants per workspace via `RoleInWorkspace`; the roles in the active workspace decide each model permission, over REST and in the Django admin ([ADR-0028](../09_architecture_decisions/0028-role-permissions-per-workspace.md)) |
| User Groups | N/A (configured at runtime) | Django auth `Group` objects; the RBAC substrate binds groups to workspaces, not individual users |
| Roles | 9 | `admin`, `sales`, `purchasing`, `warehouse`, `accounting`, `product_data`, `project_manager`, `employee`, `viewer` |
| Permissions | 4 (Django standard) | `add`, `change`, `delete`, `view` — Django model permissions; the permissions of role groups are derived from the roles |
| Multi-Tenancy | Yes | Shared-schema multi-tenancy; `Workspace` is the tenant root; `WorkspaceScopedModel` carries a mandatory `workspace` FK; automatic row-level filtering via `WorkspaceAwareManager` |

## Authentication Model

koalixCRM uses four authentication mechanisms in parallel. Each mechanism serves a distinct
caller type and is registered in a specific Django or DRF chain.

### OIDC Authorization Code Flow with PKCE — Browser Session

This is the primary authentication method for human users accessing the Django Admin interface.

- **Identity Provider**: Any Keycloak-compatible OIDC provider. Configured via
  `ADMIN_OIDC_ISSUER`, `ADMIN_OIDC_CLIENT_ID`, and `ADMIN_OIDC_CLIENT_SECRET`.
- **Library**: `authlib` (`OAuth`, `django_client`).
- **PKCE**: The `code_challenge_method = 'S256'` parameter is hard-coded, enforcing
  Proof Key for Code Exchange on all authorization requests.
- **Scope**: `openid profile email` (hard-coded).
- **Views**: `LoginSelectionView`, `OAuthLoginView`, `OAuthCallbackView`,
  `MultiProviderLogoutView` — all in `koalixcrm/auth/oidc_views.py`.
- **Backend**: `OIDCAuthenticationBackend` (`koalixcrm/auth/oidc_backend.py`) — called by
  `OAuthCallbackView` to find or create the Django user. Groups from the provider are
  additively merged into Django groups using three claim locations in priority order:
  `cognito:groups`, `groups`, `realm_access.roles`.
- **Session creation**: `django.contrib.auth.login()` creates a Django session after
  successful authentication.
- **Admin guard**: Non-staff users are logged out with HTTP 403 if they attempt to access
  a URL containing `/admin`.
- **Logout**: `MultiProviderLogoutView` calls `logout()` locally, then discovers the
  `end_session_endpoint` from the OIDC discovery document and redirects the browser there
  for federated single logout.
- **Fallback**: When `ADMIN_OIDC_ISSUER` is not configured (local development and test
  environments), `LoginSelectionView` renders Django's built-in admin login form and
  `ModelBackend` validates credentials.

### OIDC Access Token — REST API Bearer JWT

This is the primary authentication method for human users and front-end clients calling
the REST API.

- **Class**: `OIDCAccessTokenAuthentication` (`koalixcrm/auth/oidc_token_authentication.py`),
  registered as `DEFAULT_AUTHENTICATION_CLASSES` priority 2 in `base_settings.py`.
- **Token format**: JWT signed RS256; extracted from `Authorization: Bearer <token>`.
- **Validation**: JWKS fetched from the OIDC provider's `/.well-known/jwks.json` via
  `oidc_utils.get_jwks()`; key matched by `kid`; `jwt.decode` with `issuer` enforcement.
- **Issuer**: `OIDC_ISSUER` setting.
- **Audience**: `OIDC_ACCEPTED_AUDIENCES` — checked against `aud`, `client_id`, and `azp`
  claims. Empty list disables audience checking.
- **User mapping**: By email (`email` claim or fallback to the OIDC userinfo endpoint).
  Users are auto-provisioned on first login inside a `transaction.atomic()` block.
- **Token lifecycle**: Managed externally by the OIDC provider. Expired tokens receive
  `AuthenticationFailed` (→ HTTP 401). JWKS responses are cached for 3600 seconds.

### OAuth 2.0 Client Credentials Grant — M2M Authentication

This mechanism is used by automated service accounts: the Celery worker and the PDF Export
Service.

- **Class**: `CeleryWorkerM2MAuthentication` (`koalixcrm/auth/m2m_authentication.py`),
  registered as `DEFAULT_AUTHENTICATION_CLASSES` priority 1 in `base_settings.py`.
- **Token format**: JWT signed RS256 via Client Credentials Grant; extracted from
  `Authorization: Bearer <token>`.
- **Issuer**: `CELERY_WORKER_M2M_OIDC_ISSUER` (separate from user-facing OIDC issuer).
- **Client identity**: Verified by matching `azp` or `client_id` claim against
  `CELERY_WORKER_M2M_CLIENT_ID`.
- **Pre-check**: Unverified JWT decode is used first to cheaply check `iss` and
  `azp`/`client_id` before full cryptographic validation, preventing token confusion.
- **User mapping**: `client_id`/`azp` claim mapped to a Django `User` by `username`.
  Service users are auto-provisioned on first contact.
- **Workspace**: The `<workspace_id>` of the URL is the workspace of an M2M request, as for every
  caller. `WorkspaceContextMiddleware` activates it before the view runs. Only where the URL puts
  no workspace in force does `CeleryWorkerM2MAuthentication` set `request.active_workspace` to the
  first accessible workspace of the service user.
- **Cross-workspace reach**: A `core.ServiceAccountGrant` row, and nothing else, exempts the
  service user from the role check (ADR-0025). A valid token alone does not.

### Django Session Authentication and HTTP Basic Authentication

- **`SessionAuthentication`**: Registered as priority 3. Used by the Django Admin back-end
  for its own API calls and by the DRF browsable API during development. Session cookies are
  created by the browser login flow described above.
- **`BasicAuthentication`**: Registered as priority 4. Intended for development and testing
  only; should not be used in production deployments.

### Authentication Backend Chain

Django iterates `AUTHENTICATION_BACKENDS` in order:

1. `koalixcrm.core.auth_backends.WorkspaceRoleBackend` — authenticates nobody; removes permissions that
   the roles in the active workspace do not cover.
2. `koalixcrm.auth.oidc_backend.OIDCAuthenticationBackend` — handles OIDC callbacks.
3. `django.contrib.auth.backends.ModelBackend` — handles username/password fallback and grants the group
   permissions.

For REST API requests, DRF iterates `DEFAULT_AUTHENTICATION_CLASSES` in order:

1. `CeleryWorkerM2MAuthentication`
2. `OIDCAccessTokenAuthentication`
3. `SessionAuthentication`
4. `BasicAuthentication`

```mermaid
flowchart TD
    subgraph AuthFlow["Authentication — Request Entry Points"]
        B1["Browser request\n/auth/login/"]
        A1["REST API request\nAuthorization: Bearer token"]

        B1 --> OV["OAuthLoginView / OAuthCallbackView\n(authlib PKCE)"]
        OV --> AB["OIDCAuthenticationBackend\nfind-or-create user by email\nsync groups from provider claims"]
        AB --> SES["Django session created\nlogin(request, user)"]

        A1 --> DRF["DRF authentication chain"]
        DRF --> M2M["1. CeleryWorkerM2MAuthentication\nM2M Client Credentials JWT"]
        DRF --> OAT["2. OIDCAccessTokenAuthentication\nUser Bearer JWT"]
        DRF --> SA["3. SessionAuthentication"]
        DRF --> BA["4. BasicAuthentication"]
        M2M -->|pass| OAT
        OAT -->|pass| SA
        SA -->|pass| BA
    end
```

**Caption: Figure 1 — Authentication entry points and class chains for browser and REST API requests**

### Token and JWKS Caching

OIDC discovery documents and JWKS key sets are cached in Django's cache framework:

| Cached Item | Cache Key Pattern | TTL |
|-------------|-------------------|-----|
| OIDC discovery document | `oidc_discovery_{hash(issuer_url)}` | 3600 s |
| JWKS key set | `oidc_jwks_{hash(authority_url)}` | 3600 s |

Key rotation at the identity provider takes up to one hour to propagate.

## Authorization Model

The authorization model is **Role-Based Access Control (RBAC)** scoped to workspaces.

### Decision Points

1. **URL workspace** (`WorkspaceMembershipPermission`, installed for every DRF view by
   `koalixcrm/core/apps.py`): the caller holds at least one role in the `<workspace_id>` of the
   URL, or receives `403`. Superusers and the service account are exempt from the role
   requirement, not from the requirement that the workspace is active.
2. **Model permission** (`ModelPermissionsWithListView` on REST, the permission methods of the admin):
   both ask `user.has_perm()`.
3. **Workspace role** (`WorkspaceRoleBackend`): `has_perm()` is denied unless the roles of the caller in
   the active workspace cover the permission. The service account receives the `SYSTEM` permissions and
   nothing else; a superuser is not checked.
4. **Rules beyond the model permission**: rows of a document follow the document, the roles that are
   limited to own rows see only those, custom actions name their permissions, cost fields require
   `reporting.view_resourceprice`.

The rules are decided in [ADR-0028](../09_architecture_decisions/0028-role-permissions-per-workspace.md).

### Default Access Policy

The global default permission for all REST API endpoints is `IsAuthenticated`
(`DEFAULT_PERMISSION_CLASSES` in `base_settings.py`). Every view under a workspace route additionally
requires a model permission. Unauthenticated requests receive `401 Unauthorized`. Authenticated users
without the required permission receive `403 Forbidden`.

### Authorization Flow

```mermaid
flowchart TD
    subgraph AuthzFlow["Authorization Decision Flow"]
        R["Request"] --> AC{"Authenticated?"}
        AC -->|"no"| E1["401 Unauthorized"]
        AC -->|"yes"| RW{"Role in the\nactive workspace?"}
        RW -->|"no"| E3["403 Forbidden"]
        RW -->|"yes"| WR{"WorkspaceRoleBackend:\ndo the roles cover\nthe permission?"}
        WR -->|"no"| E2["403 Forbidden"]
        WR -->|"yes"| MP{"Group permission\npresent?"}
        MP -->|"no"| E2
        MP -->|"yes"| OBJ{"Document and\nown-row rules"}
        OBJ -->|"row not permitted"| E4["404 or 403"]
        OBJ -->|"permitted"| G["Access Granted"]
    end
```

**Caption: Figure 2 — Authorization decision flow: URL workspace, workspace role, group permission and row rules**

### Role-Permission Policy

Each app declares the permissions of its own models per role in `koalixcrm/<app>/permission_policy.py`
(`permissions_for_role(role) -> set[codename]`); `koalixcrm/core/role_policy.py` collects the modules. A
system check reports every model without exactly one row. The table itself is
[REQ-0053](../01_introduction_and_goals/requirements/REQ-0053.md).

The declaration is projected onto `Group.permissions` of every group with a role or with the prefix
`koalixcrm:` or `oidc:`, after each change of a role assignment and after `migrate`;
`manage.py project_group_permissions [--dry-run]` runs it on demand. Nothing else writes the permissions
of these groups ([REQ-0054](../01_introduction_and_goals/requirements/REQ-0054.md)).

### `effective_roles()` — Role Resolution

Defined in `koalixcrm/core/access.py` (CR-8 §8.5):

```python
effective_roles(user, obj) -> set[str]
```

Returns the set of `Role` codes the user holds on `obj`, derived by:
`user → user.groups → RoleInWorkspace rows → role codes` filtered by `obj.workspace`.

Special cases:
- Unauthenticated or `None` user: returns empty set.
- Superuser and service account: returns all `Role.values` for an active workspace.
- Object without `.workspace` attribute: returns empty set (guards against unscoped models).

`effective_roles()` delegates to `roles_in_workspace(user, workspace_id)`, the single resolution
point for the roles of a user in a workspace and the basis of the URL workspace check.
`is_unrestricted_actor(user)` names the actors exempt from the role requirement: superusers and
users with a `core.ServiceAccountGrant`.

## User Groups

User groups are standard Django `auth.Group` objects and the subject of `RoleInWorkspace` grants. Every
workspace has one group per role, `koalixcrm:<workspace id>:<role>`, created without members. Superusers
manage further groups and all memberships.

The name of a group decides where it can hold a role (`koalixcrm/core/group_namespace.py`,
[ADR-0025](../09_architecture_decisions/0025-federated-identity-authority-signals.md) section 3):

| Name | Can hold a role in |
|------|--------------------|
| `koalixcrm:<workspace id>:<name>` | this workspace only |
| `oidc:<tenant alias>:<name>` | the workspaces whose `oidc_tenant` has this alias |
| any other name | no workspace; its permissions take effect in a workspace only as far as a role of the user covers them |

A role with a group that does not fit is refused, and so is a later change that would break the
fit: a new group name, another tenant on the workspace, or another alias on the tenant.

A user gains workspace access by membership in one or more groups that have a
`RoleInWorkspace` entry linking that group to the target workspace. The same user can
hold different roles in different workspaces by belonging to different groups. Several roles in one
workspace add up.

Groups from the OIDC provider are additively merged into Django groups on each successful
login via `_sync_groups_from_provider()`. Existing Django group assignments are never removed
by the OIDC sync. They are named `oidc:<tenant alias>:<claim value>`, and only for an issuer that is
registered as `core.OidcTenant`.

## Roles

The roles are the values of the `Role` TextChoices enum in `koalixcrm/core/models/access.py`. Only
superusers assign them.

| Value | Label | Task |
|-------|-------|------|
| `admin` | Admin | Everything in the workspace |
| `sales` | Sales | Contacts, contracts, offers, orders, invoices, subscriptions |
| `purchasing` | Purchasing | Contacts, contracts, purchase orders |
| `warehouse` | Warehouse | Delivery notes, stock and stock movements |
| `accounting` | Accounting | Invoices, credit notes, reminders, payment terms |
| `product_data` | Product Data | Products, attributes, sales prices |
| `project_manager` | Project Management | Projects, tasks, work, estimations |
| `employee` | Employee | Own work entries, read access to projects |
| `viewer` | Viewer | Read access |

The service account of the own services is no role; its permissions are the `SYSTEM` entries of the
policies.

## Permissions

`ModelPermissionsWithListView` maps the HTTP method to a Django model permission; a custom action names its
permissions in `action_permissions`, and an admin action in `required_permissions`.

| HTTP Method | Required Permission |
|-------------|---------------------|
| `GET` | `<app_label>.view_<model_name>` |
| `POST` | `<app_label>.add_<model_name>` |
| `PUT` / `PATCH` | `<app_label>.change_<model_name>` |
| `DELETE` | `<app_label>.delete_<model_name>` |
| `OPTIONS` / `HEAD` | (no permission required) |

The role-entity table with all levels is in
[REQ-0053](../01_introduction_and_goals/requirements/REQ-0053.md).

## Multi-Tenancy and Workspace Isolation

koalixCRM implements **shared-schema multi-tenancy**. All tenants share a single database;
tenant ownership is expressed via a `workspace` ForeignKey column present on every
tenant-scoped table.

### Tenant Root: `Workspace`

`Workspace` (`koalixcrm/core/models/workspace.py`, table `crm_workspace`) is the tenant
root entity. Fields relevant to access control:

| Field | Purpose |
|-------|---------|
| `name` | Unique human-readable tenant identifier |
| `is_active` | Inactive workspaces are excluded from `user_workspaces()` and the session switcher |
| `color` | Hex accent color applied to the admin header to prevent workspace mix-ups |

### Tenant Scoping: `WorkspaceScopedModel`

Any model that inherits `WorkspaceScopedModel` (`koalixcrm/core/models/workspace_scoped.py`)
automatically receives:

- A non-nullable `workspace` ForeignKey with `on_delete=PROTECT`.
- The `WorkspaceAwareManager` as its `objects` manager.

### Automatic Row-Level Filtering: `WorkspaceAwareManager`

`WorkspaceAwareManager.get_queryset()` reads a per-task `ContextVar` (`_active_workspace`)
and transparently appends `.filter(workspace=active_workspace)` to every queryset. This
means application code does not need to pass the workspace explicitly on each ORM query.

The `ContextVar` is set and cleared around each request by `WorkspaceContextMiddleware`:

1. Middleware reads `session['active_workspace_id']`. A `workspace_id` in the URL takes precedence
   over the session value and does not change the session.
2. If the session key names an active workspace in which the user holds a role
   (`user_workspaces()`), it calls `activate_workspace(ws)`. The check runs on every request.
3. If there is no valid session key, it falls back to the first accessible workspace for the
   user (lowest PK) and writes it to the session.
4. After the response, `deactivate_workspace()` resets the `ContextVar`.

An authenticated user other than a superuser without any accessible workspace sees no
workspace-scoped record and holds no model permission of koalixcrm. M2M requests carry no session; their
workspace is that of the URL.

### Workspace Context Resolution

```mermaid
flowchart TD
    subgraph WCM["WorkspaceContextMiddleware"]
        R["Incoming Request"] --> AU{"user.is_authenticated?"}
        AU -->|No| NA["active_workspace = None"]
        AU -->|Yes| SK{"session has\nactive_workspace_id?"}
        SK -->|Yes| LW["Workspace.objects.get(pk=id, is_active=True)"]
        LW --> AW{"Workspace found\nand role held?"}
        AW -->|Yes| ACT["activate_workspace(ws)\nContextVar set"]
        AW -->|No| FB["Fall back: user_workspaces(user).first()"]
        SK -->|No| FB
        FB --> WS{"Any accessible\nworkspace?"}
        WS -->|Yes| SAVE["Write to session\nactivate_workspace(ws)"]
        WS -->|No| NA2["active_workspace = None\n(no workspace-scoped record,\nsuperuser: unscoped)"]
        ACT --> RESP["get_response(request)"]
        SAVE --> RESP
        NA --> RESP
        NA2 --> RESP
        RESP --> DA["deactivate_workspace()\nContextVar reset"]
    end
```

**Caption: Figure 3 — WorkspaceContextMiddleware workspace resolution flow**

### Tenant Isolation Scope

Models that are workspace-scoped (inherit `WorkspaceScopedModel`) span all business domains:
Contacts, Products, Contracts, Reporting, User Extensions, and Core (e.g. `PDFExportProcess`).

The `accounting` domain is **not workspace-scoped**: `Account`, `AccountingPeriod`, and
`Booking` are global records shared across all workspaces. The REST API for accounting
carries a `<workspace_id>` path segment for routing consistency, but that segment does not
filter the returned data.

### Separation Rules

| Rule | Requirement |
|------|-------------|
| A staff user without a role in any workspace sees no workspace-scoped record in the admin; a withdrawn role takes effect on the next request | [REQ-0028](../01_introduction_and_goals/requirements/REQ-0028.md) |
| A record of another workspace is not found on a detail route and is a field error in a write; the backend determines workspace and scope | [REQ-0052](../01_introduction_and_goals/requirements/REQ-0052.md) |
| Master data shared by all workspaces (units, taxes, currencies, classifications and nodes, movement reason codes, `GLOBAL` attribute definitions and groups) is readable with the model right and written only by superusers | [REQ-0051](../01_introduction_and_goals/requirements/REQ-0051.md) |
| Records that others rely on cannot be deleted; users and workspaces with data are deactivated | [REQ-0050](../01_introduction_and_goals/requirements/REQ-0050.md) |

## Access Control Influence on Use Cases

| Use Case | Required Role(s) | Required Permission(s) | Access Control Effect |
|----------|------------------|------------------------|----------------------|
| UC-WA-01 Login via OIDC | None (public) | None | Creates the authenticated identity; all downstream checks depend on the session established here |
| UC-WA-02 Logout | Any authenticated user | None | No workspace role required; any user may terminate their own session |
| UC-WA-03 Switch Active Workspace | Any role in target workspace | None (checked via `user_workspaces()`) | `user_workspaces(user)` filters the accessible workspace set; superusers and the service account bypass the check; HTTP 403 returned for inaccessible workspaces |
| UC-WA-04 Manage Workspaces (Admin CRUD) | Django Admin, superuser | `is_superuser` | Only superusers create or modify workspaces |
| UC-WA-05 Manage Role Assignments (Admin CRUD) | Django Admin, superuser | `is_superuser` | Changes take effect on the next request; the group permissions follow after the commit |
| UC-WA-06 Initialize Default Templates (Admin CLI) | System operator (OS access) | Database + filesystem write access | Management command; Django permission model does not apply |
| UC-WA-07 Set Display Timezone | Any authenticated user | None | No workspace role required; affects own session only |
| UC-WA-08 Authenticate via REST API | None (public) | None | Creates `request.user`; downstream ViewSet permissions gate further access |
| UC-CON-* Contacts (CRUD) | A role in the active workspace that covers the permission | `view` (GET), `add` (POST), `change` (PUT/PATCH), `delete` (DELETE) | Unauthenticated requests: 401; insufficient permission: 403; all queries scoped to active workspace |
| UC-CS-* Contracts and Sales (CRUD) | A role in the active workspace that covers the permission | `view` (GET), `add` (POST), `change` (PUT/PATCH), `delete` (DELETE) | Same pattern as Contacts; all models are `WorkspaceScopedModel` instances |
| UC-PP-* Products and Pricing (CRUD) | A role in the active workspace that covers the permission | `view`/`add`/`change`/`delete` per HTTP method via `ModelPermissionsWithListView` | Same scoping pattern |
| UC-REP-* Reporting and Export (CRUD) | A role in the active workspace that covers the permission | `view`/`add`/`change`/`delete` per HTTP method | Same scoping pattern; `TaskInlineAdminView` is read-only (no add/delete) |
| UC-ACC-* Accounting (CRUD) | Django Admin: `is_staff=True`; REST API: role in URL workspace | `view`/`add`/`change`/`delete` | Accounting models are global (not workspace-scoped); no role covers an accounting model, so only superusers and, for report data, the service account reach them |
| UC-UEX-* User Extensions (Admin) | Django Admin: `is_staff=True`, role `admin` | Standard model permissions | No REST write endpoints exist; all mutations are Admin-only; `WorkspaceScopedModelAdmin` scopes change-lists to active workspace |

## Access Control on Interfaces

| Interface | Endpoint / Channel | Auth Required | Role/Permission Required | Notes |
|-----------|-------------------|---------------|--------------------------|-------|
| REST API — all domains | `/<app>/api/v1/<workspace_id>/<resource>/` | Yes — Bearer JWT or Session | Role in the URL workspace; model permission covered by the role | Priority-ordered DRF auth chain; 401 for unauthenticated, 403 for insufficient permission |
| REST API — Accounting | `/koalixcrm_accounting/api/v1/<workspace_id>/accounts/`, `accounting-periods/`, `bookings/`, `product-categories/` | Yes | Superuser, or the service account for report data | Global models; workspace scoping not enforced at data level |
| REST API — pdf-export-processes | `/koalixcrm_core/api/v1/<workspace_id>/pdf-export-processes/` | Yes | Role in the URL workspace; model permission; GET and PATCH only | Creation only via admin action; `http_method_names` restricts to GET and PATCH |
| Django Admin | `/admin/` | Yes — OIDC session | `is_staff=True` | Non-staff users are logged out with HTTP 403 at callback; `WorkspaceScopedModelAdmin` adds workspace filtering |
| OIDC login | `/auth/login/`, `/auth/login/<provider>/`, `/auth/callback/<provider>/` | No (public entry points) | None | Redirect/callback flow; result is session creation |
| OIDC logout | `/auth/logout/` | Yes — active session | None (any authenticated user) | Clears local session; redirects to IdP `end_session_endpoint` if available |
| Workspace switch | `/admin/core/workspace/switch/` | Yes — active session | `RoleInWorkspace` in target workspace | 403 returned by `user_workspaces()` check for inaccessible workspaces |
| OpenAPI schema / Swagger UI | `/<app>/api/schema/v1/`, `/<app>/api/swagger/v1/` | No (schema serve excluded: `SERVE_INCLUDE_SCHEMA = False`) | None | Schema served without authentication; Swagger UI available without login |
| DRF browsable API auth | `/api-auth/` | No (development aid) | None | Session login/logout for DRF browsable API; development environments only |

## Access Control on Configuration and Settings

| Configuration / Setting | Access Restriction | Description |
|------------------------|-------------------|-------------|
| `ADMIN_OIDC_CLIENT_SECRET` | Server-side environment variable; never exposed to clients | Client secret for the admin OIDC application; must be protected at infrastructure level |
| `CELERY_WORKER_M2M_CLIENT_SECRET` | Server-side environment variable | Client secret for the M2M Client Credentials grant; must be protected at infrastructure level |
| `OIDC_ISSUER` / `ADMIN_OIDC_ISSUER` | Server-side environment variable | Trust anchor for JWT validation; tampered values would allow token forgery |
| `CELERY_WORKER_M2M_OIDC_ISSUER` | Server-side environment variable | Separate trust anchor for M2M tokens |
| `OIDC_ACCEPTED_AUDIENCES` | Server-side environment variable | Accepted audience values; empty list disables audience checking |
| `session['active_workspace_id']` (Settings) | User-owned session value; validated against `user_workspaces()` on every switch | The session value is only accepted when the referenced workspace is in the user's accessible set |
| `session['django_timezone']` (Settings) | User-owned session value | No privileged access required; any authenticated user may set their own session timezone |
| `RoleInWorkspace` records | Django Admin — superuser | Only superusers edit role grants; changes take effect on the next request |
| `Workspace.is_active` | Django Admin — superuser | Deactivating a workspace removes it from all user session switchers immediately |

## Access Control Architecture Diagram

```mermaid
flowchart TD
    subgraph Clients["Clients"]
        BR["Browser"]
        RC["REST Client / Celery Worker"]
    end

    subgraph AuthNLayer["Authentication Layer"]
        OIDCF["OIDC Authorization Code\n+ PKCE (browser)"]
        DRFAuth["DRF Auth Chain\n(M2M → OIDC Bearer → Session → Basic)"]
    end

    subgraph IdP["Identity Provider (OIDC)"]
        IDP["Keycloak-compatible IdP\nIssues tokens\nPublishes JWKS"]
    end

    subgraph AuthZLayer["Authorization Layer"]
        PERM["WorkspaceMembershipPermission\n+ ModelPermissionsWithListView\n+ WorkspaceRoleBackend"]
        WCM["WorkspaceContextMiddleware\nactivate_workspace(ContextVar)"]
        EFF["roles_in_workspace(user, workspace_id)"]
    end

    subgraph DataLayer["Data Access Layer"]
        WAM["WorkspaceAwareManager\nfilter(workspace=active)"]
        DB["PostgreSQL\n(shared schema, workspace FK)"]
    end

    subgraph RBAC["RBAC Substrate"]
        RIW["RoleInWorkspace\n(group, workspace, role)"]
        GRP["Django auth.Group\n(user membership)"]
    end

    BR --> OIDCF --> IDP
    IDP --> OIDCF
    OIDCF --> DRFAuth
    RC --> DRFAuth
    DRFAuth -->|"validate JWT via JWKS"| IDP
    DRFAuth --> WCM
    WCM --> PERM
    PERM --> EFF
    EFF --> RIW
    RIW --> GRP
    WCM --> WAM
    WAM --> DB
```

**Caption: Figure 4 — Access control architecture: authentication, authorization, and workspace isolation layers**

## Improvement Opportunities

| Finding | Current State | Recommended Improvement | Priority |
|---------|--------------|------------------------|----------|
| `BasicAuthentication` registered in production | `BasicAuthentication` is listed as priority 4 in `DEFAULT_AUTHENTICATION_CLASSES` and is active in production deployments | Remove `BasicAuthentication` from `DEFAULT_AUTHENTICATION_CLASSES` in all non-development settings; restrict it to a development-only settings file | High |
| No object-level grants (CR-10 deferred) | Only workspace-level grants (`RoleInWorkspace`) are implemented; per-object role grants (`RoleOnObject`) are explicitly deferred to CR-10 | Implement CR-10 object-level grants when fine-grained per-record access control is required; the `effective_roles()` function is already structured to support this extension | Medium |
| Accounting domain missing workspace data scoping | Accounting models (`Account`, `AccountingPeriod`, `Booking`) are global and not `WorkspaceScopedModel` instances; the REST URL carries a `workspace_id` segment that is not used for data filtering | Evaluate whether accounting data should be workspace-scoped; if not, remove the `workspace_id` segment from accounting API URLs or explicitly document that it is ignored | Low |
| JWKS cache invalidation on key rotation | JWKS and OIDC discovery documents are cached for 3600 seconds; provider key rotations take up to one hour to propagate | Add a manual cache invalidation mechanism or reduce cache TTL with a fallback re-fetch on `kid` not found | Low |
| Audit log for privileged admin operations | `WorkspaceSwitchEvent` provides an audit trail for workspace switches, but there is no audit log for `RoleInWorkspace` creation/modification/deletion | Add Django Admin log integration or a signal-based audit log for `RoleInWorkspace` changes to track privilege escalation events | Medium |

## References

- Role and `RoleInWorkspace` models: `koalixcrm/core/models/access.py`
- Access helper functions: `koalixcrm/core/access.py`
- Workspace role backend and role policy: `koalixcrm/core/auth_backends.py`, `koalixcrm/core/role_policy.py`, `koalixcrm/<app>/permission_policy.py`
- Workspace model: `koalixcrm/core/models/workspace.py`
- WorkspaceScopedModel: `koalixcrm/core/models/workspace_scoped.py`
- WorkspaceAwareManager and context helpers: `koalixcrm/core/managers/workspace_aware.py`
- WorkspaceContextMiddleware: `koalixcrm/core/middleware/workspace_context.py`
- OIDC token authentication: `koalixcrm/auth/oidc_token_authentication.py`
- M2M authentication: `koalixcrm/auth/m2m_authentication.py`
- OIDC browser flow: `koalixcrm/auth/oidc_views.py`
- OIDC backend: `koalixcrm/auth/oidc_backend.py`
- OIDC utilities: `koalixcrm/auth/oidc_utils.py`
- ModelPermissionsWithListView: `koalixcrm/shared/permissions.py`
- Base settings (auth configuration): `projectsettings/settings/base_settings.py`
- Auth package low-level documentation: [QQ_LL_Doc_Auth.md](../05_building_block_view/koalixcrm/auth/QQ_LL_Doc_Auth.md)
- Core models low-level documentation: [QQ_LL_Doc_Core_Models.md](../05_building_block_view/koalixcrm/core/QQ_LL_Doc_Core_Models.md)
- REST interface specifications: [QQ_SD_Interface_REST_Specifications.md](../03_system_scope_and_context/QQ_SD_Interface_REST_Specifications.md)
- Workspace & Authentication use cases: [QQ_SD_Use_Case_WorkspaceAuth.md](../06_runtime_view/QQ_SD_Use_Case_WorkspaceAuth.md)

## List of Figures

| Figure | Title |
|--------|-------|
| Figure 1 | Authentication entry points and class chains for browser and REST API requests |
| Figure 2 | Authorization decision flow: URL workspace, workspace role, group permission and row rules |
| Figure 3 | WorkspaceContextMiddleware workspace resolution flow |
| Figure 4 | Access control architecture: authentication, authorization, and workspace isolation layers |
