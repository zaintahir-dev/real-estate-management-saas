# Backend

The backend will expose a REST API for the real estate management system. It will enforce business rules, authenticate users, authorize actions, and persist records within each organization workspace.

## Responsibilities

- Validate API requests and return consistent responses and errors.
- Manage organization memberships, properties, units, occupants, and leases.
- Enforce rules that span records, such as associating a lease only with a unit and occupant from the same organization.
- Provide organization-scoped data for dashboard summaries.

## Proposed stack

| Technology | Role |
| --- | --- |
| Node.js | Run the API service. |
| Express | Define REST routes and middleware for request handling. |
| MongoDB | Store users, organization memberships, and organization-scoped records. |

## Planned REST API

The API will expose resources for organizations, memberships, properties, units, occupants, and leases. List endpoints will support pagination and relevant filters. Resource endpoints will use standard HTTP methods and status codes.

## Authentication and role-based access control

Authentication will establish the identity of the caller. For protected requests, the API will verify the caller's membership in the requested organization and check that the assigned role permits the action. Proposed roles include organization administrator, property manager, and staff. Role assignments will be scoped to an organization so the same user can hold different permissions in different workspaces.

## Multi-tenant data isolation

Each organization represents a SaaS tenant. The backend will establish the tenant context from a verified organization membership. Organization-owned records will carry an organization identifier, and queries for reads, writes, lists, and summaries will be scoped to that identifier. The API will also verify that linked records belong to the same organization before saving changes.
