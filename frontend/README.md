# Frontend

The frontend will provide the browser interface for staff at real estate agencies and property management firms. Users will work within an organization workspace and see actions appropriate to their role.

## Responsibilities

- Render application screens, navigation, and forms.
- Call the backend REST API and handle loading, empty, success, and error states.
- Validate form input for immediate feedback while relying on the API for authoritative validation and access control.
- Display the active organization and guide users to screens available to their role. The API will enforce permissions for every protected action.

## Proposed stack

| Technology | Role |
| --- | --- |
| React | Build reusable interface components and manage screen state. |
| Vite | Provide the development server and production build tooling. |
| Tailwind CSS | Style responsive layouts and components consistently. |
| React Router | Map URLs to screens and coordinate signed-in navigation. |

## Planned interfaces

- Sign-in and workspace selection for users who belong to multiple organizations.
- An organization dashboard showing occupancy, available units, and upcoming lease expirations.
- Property and unit lists, details, and editing forms.
- Occupant and lease records with status and renewal dates.
- Organization settings for managing team members and assigning roles.
