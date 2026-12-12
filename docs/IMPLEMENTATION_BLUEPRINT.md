# Implementation blueprint

The architecture and folder layouts below are **proposed**. See the [decision register](ARCHITECTURE_DECISIONS.md) for confirmed constraints and open questions.

## Modular monolith

Use React with Vite, Tailwind CSS, and React Router. Use one Express backend with business modules and MongoDB. Each module owns its rules and data access within one deployable backend. The team has one backend runtime to deploy and debug, with clear ownership of each feature.

| Proposed frontend location | Responsibility |
| --- | --- |
| `frontend/src/app/` | Entry point, providers, router, and route errors |
| `frontend/src/layouts/` | Signed-out, onboarding, workspace, platform, public, and portal layouts |
| `frontend/src/features/` | Feature pages, forms, validation, and API calls |
| `frontend/src/components/ui/` | Shared controls, tables, dialogs, and feedback |
| `frontend/src/lib/api/` | HTTP client, session handling, and API errors |
| `frontend/src/styles/`, `frontend/src/mocks/` | Tailwind theme and development fixtures |

| Proposed backend location | Responsibility |
| --- | --- |
| `backend/src/app/`, `backend/src/config/` | Express assembly and validated configuration |
| `backend/src/middleware/` | Authentication, membership, permissions, validation, and errors |
| `backend/src/modules/` | Routes, rules, and data access for auth, organizations, memberships, portfolio, occupants, leases, and dashboard |
| `backend/src/db/`, `backend/tests/` | MongoDB connection, indexes, and isolated integration tests |
| `backend/src/jobs/` | Future notifications, reconciliation, and reporting jobs |

## Route hierarchy and authorization

Use the [inventory](SCREEN_INVENTORY.md) as the route map. After authentication, resolve memberships and enter the selected workspace. Workspace navigation begins with Dashboard, Properties, Occupants, Leases, and Settings. Properties lead to property details and units. Settings lead to profile, team, and roles. Add later features when available. Keep the active organization visible, preserve deep links, and use URL query parameters for list filters and pagination.

| Role | Proposed access |
| --- | --- |
| Organization administrator | Manage profile, team, invitations, records, and leases. Preserve one active administrator. |
| Property manager | Manage portfolio, occupants, and leases. Activate leases and review occupancy. |
| Staff | View workspace records and perform explicitly authorized routine edits. Gate activations and team administration separately. |
| Future platform and delegated roles | Apply dedicated platform privileges, sales assignments, finance approvals, and maintenance duties. |
| Future renter, owner, technician, and visitor | Gate portal records by tenancy, ownership, or job assignment. Public listings expose approved published fields. |

Membership links a user to an organization and gives them a role there. The same user can hold different roles across organizations. The API verifies membership, action permissions, and record access on every protected request. Store organization IDs on owned records and scope queries, writes, links, and summaries to the verified organization. Partition browser caches by organization and discard stale responses on workspace switch.

## Entities and API dependencies

| Entities | Relationship and rule |
| --- | --- |
| User, Session, PasswordReset | One user can have multiple sessions. Reset credentials expire and are single use. |
| Organization, Membership, Invitation | Organizations and users link through memberships. Enforce unique workspace slugs and one membership per user and organization. Bind invitations to the intended recipient and role. |
| Property, Unit | Each property belongs to an organization and each unit belongs to a property in the same organization. Scope unit codes to the property. |
| Occupant, Lease | An occupant belongs to an organization. A lease links an occupant and unit within that organization. An occupant may later link to a portal user. |
| AuditEvent | Capture actor, organization, target, action, and timestamp for sensitive changes. The dedicated UI follows later. |

Authentication and membership precede all protected endpoints. Properties, units, and occupants feed leases. Derive occupancy and expiry summaries from effective leases and rentable units on the server. Ensure concurrent lease activations cannot create prohibited overlaps. Contract versioned REST resources for session, workspaces, memberships, properties, units, occupants, leases, and dashboard summaries. Agree on pagination, filters, date formats, field errors, and conflict responses.

| Future area | Entities and prerequisite |
| --- | --- |
| Portfolio expansion | Branches, ownership links, documents, media, and listings use the core portfolio. |
| CRM and deals | Leads, clients, stages, viewings, deals, agreements, and commissions use properties and staff assignments. |
| Finance | Schedules, invoices, payments, deposits, ledger entries, and payouts depend on leases and billing configuration. Platform subscriptions have their own lifecycle. |
| Maintenance | Requests, vendors, assignments, work orders, and inspections use properties, units, and optionally linked occupants. |
| External surfaces | Public listings use published data. Portals use linked renters, owners, agents, or jobs. Analytics and reporting use verified operational and financial records. |

## Mock data

Use fictional fixtures for two organizations with similar record names, a user with different roles across organizations, an empty workspace, and active, future, expiring, and conflicting leases. Freeze the reference date. Match mock HTTP responses and test fixtures to the REST contract. Keep demo names and KPIs in development fixtures and source application values from the API.

See the [roadmap](DEVELOPMENT_ROADMAP.md) for the first workflow and acceptance criteria.
