# Development roadmap

This proposed sequence delivers the [100-screen inventory](SCREEN_INVENTORY.md). Stages 1–3 form the initial milestone.

| Stage | Deliverable | Exit criterion |
| --- | --- | --- |
| 0 · Handoff | Confirm scope, routes, missing states, permissions, and API rules. | Initial screens and failure paths are reviewed. |
| 1 · Workspace access | Shell, sign-in, recovery, workspace selection, and membership enforcement. | Authorized organization switching works and unauthorized direct access is denied. |
| 2 · Portfolio and leasing | Property, unit, occupant, lease, and dashboard workflow through the live API. | Lease activation updates occupancy. Conflicts and cross-organization links are rejected. |
| 3 · Initial release | Organization profile, invitations, roles, responsive states, and release verification. | All three initial roles pass acceptance checks. |
| 4 · Agency operations | Branches, publishing controls, CRM, sales, expanded rentals, maintenance, and accounting. | Each module integrates with the core API and passes permission and data-integrity tests. |
| 5 · Extended surfaces | Onboarding, platform administration, public search, portals, reporting, communications, and governance. | Each surface has permitted data exposure and complete success and failure flows. |

Stages 4 and 5 can overlap as prerequisites mature. Renter payments require leases, invoices, and processing. Public search requires a publication workflow and a published-data contract.

## First end-to-end workflow

1. Sign in as a property manager and select an authorized organization.
2. Create a property, a unit, and an occupant.
3. Create and activate a lease linking the unit and occupant.
4. Verify occupancy and expiry on the dashboard, then refresh and reopen the record directly.
5. Switch workspaces and check that records and permissions reflect the selected organization.

## Testing and acceptance

| Level | Acceptance criteria |
| --- | --- |
| Business rules | Validate fields, lease date boundaries, status transitions, out-of-service units, overlaps, and dashboard totals at a fixed date. |
| API and database | Reject unauthorized reads, writes, and linked IDs across organizations. Concurrent conflicting activations cannot both succeed. Reject expired or reused credentials and prohibited role actions. |
| End to end | Run the workflow through React Router, Express, and MongoDB. Verify refresh, direct links, workspace switching, empty states, retry, and conflict feedback. |
| Accessibility and responsive | Test phone, tablet, desktop, and zoom. Check keyboard order, drawer and dialog focus, labels, errors, contrast, and screen-reader announcements. |
| Design and scope | Use approved Stitch tokens and variants. Each visible action in scope works or has an approved unavailable state. Verify all 100 screen IDs remain traceable. |
