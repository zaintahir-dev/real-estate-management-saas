# Real Estate Management System

A multi-tenant B2B SaaS project for the Big Brains internship. The system will help real estate agencies and property management firms manage their portfolios and day-to-day operations in a shared service. Each organization will have its own workspace and access to its own records.

## Objectives

- Centralize property, unit, and lease records so teams can find current information in one place.
- Make occupancy and lease activity visible to managers.
- Protect organization data while allowing team members to collaborate according to their roles.

## Intended users

- Organization administrators who manage team membership and permissions.
- Property managers who oversee portfolios, units, and leases.
- Agency staff who update listings and maintain occupant and lease records.

## Proposed features

- Organization workspaces, team invitations, and role management.
- Property and unit records with listing and occupancy status.
- Occupant and lease records with start, end, and renewal dates.
- A dashboard for occupancy, available units, and upcoming lease expirations.

## Recommended technology stack

| Layer | Proposed technology |
| --- | --- |
| Frontend | React, Vite, Tailwind CSS, and React Router |
| Backend | Node.js and Express for a REST API |
| Database | MongoDB for organization-scoped records |

## Folder structure

```text
real-estate-management-saas/
├── frontend/
│   └── README.md
├── backend/
│   └── README.md
├── README.md
└── .gitignore
```

See the [frontend plan](frontend/README.md) and [backend plan](backend/README.md) for component responsibilities.

## Current development status

Project planning and documentation are in place. The technology choices and features above are proposals. Framework setup and application implementation have yet to begin.
