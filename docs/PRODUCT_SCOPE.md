# Product scope

## Confirmed direction

Deliver the complete 100-screen multi-tenant B2B real estate management SaaS for agencies and property management firms. Each organization has its own workspace and role-based access to its records. Keep all Stitch references and the visual design system. The initial release is one implementation milestone within the complete product plan.

The [project README](../README.md), [frontend README](../frontend/README.md), and [backend README](../backend/README.md) establish the planned core and proposed stack.

## Proposed initial release

- Sign-in and password recovery, workspace selection, and a dashboard for occupancy, available units, and upcoming lease expirations.
- Property and unit records, occupant records, and lease creation, editing, and activation.
- Basic organization profile, team invitations, and predefined organization administrator, property manager, and staff roles. Use operationally provisioned organizations for the milestone, pending approval.

## Full product roadmap

Retain agency setup and branches, property ownership and publishing, CRM and viewings, deals and commissions, rental finance, maintenance, accounting, platform onboarding and billing, public listings, renter and owner experiences, agent and technician portals, analytics, communications, marketing, documents, feedback, audit history, and integrations. The [inventory](SCREEN_INVENTORY.md) maps all 100 original references to delivery stages.

## Missing designs and states

| Priority | Gap |
| --- | --- |
| Initial | Signed-in workspace picker and no-membership state. Stitch #02 selects an environment. |
| Initial | Invitation acceptance with expired and already-used states, plus session-expired recovery. |
| Initial | Unit and occupant create/edit, and a lease detail view. Confirm which editors require a URL and which can use a dialog. |
| Initial | Loading, first-use empty state, empty results, field validation, access denied, not found, failed request and retry, lease conflict, and unsaved changes. |
| Future | Publication confirmation, unavailable listings, upload failure, external approvals, payment and reconciliation exceptions, and portal accounts without linked records. |

Add approved supplements without renumbering the original designs.
