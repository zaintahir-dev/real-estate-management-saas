# Architecture decisions

## Confirmed constraints

| ID | Decision |
| --- | --- |
| A01 | Preserve all 100 Stitch references and the original visual system. The first release is one milestone. |
| A02 | Organization isolation and role-based permissions are product requirements. |
| A03 | Use the modular monolith as the blueprint baseline. Its implementation and deployment details remain proposed. |

## Proposed decisions

| ID | Proposal | Reason |
| --- | --- | --- |
| A04 | React, Vite, Tailwind, React Router, Express REST, and MongoDB | Matches the README stack with one frontend and one modular backend. |
| A05 | API-enforced membership scope and record permissions | A user can belong to multiple organizations with different authority. |
| A06 | Compute occupancy from leases and rentable units. Guard activation against concurrent overlaps. | Dashboard and operational views share one set of occupancy rules. |
| A07 | Provision initial organizations operationally and use predefined roles. | Supports the first milestone while platform onboarding and custom permissions are developed. |
| A08 | Separate route layouts for workspace, platform, public, and portal audiences. | Navigation and record access differ across audiences. |

## Pending decisions

| ID | Decision needed | Resolve by |
| --- | --- | --- |
| A09 | Identity provider, session strategy, recovery and invitation delivery | Stage 1 |
| A10 | Staff capabilities, last-admin transfer, branch scope, and delegated access | Before affected roles ship |
| A11 | Lease date inclusivity and timezones, joint occupants, future leases, concurrency strategy, expiry window, and occupancy denominator | Stage 2 |
| A12 | REST version, identifiers, pagination, field errors, and update conflicts | Before first API contracts |
| A13 | Workspace picker, invitations, and editors as routes or dialogs | Before affected flows |
| A14 | Token discrepancies, asset rights and hosting, font packaging, and responsive variants | Before design sign-off |
| A15 | Deployment, production and sandbox separation, retention, recovery, and audit policy | Before production release |
| A16 | Portal identity links, payment and signature providers, and platform-owned integrations | Before dependent expansion |
