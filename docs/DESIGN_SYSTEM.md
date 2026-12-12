# Design system

The [original Stitch design system](../../design-reference/real_estate_management_saas_design_system.md) is the visual source of truth. Use the original token definitions and the [numbered exports](SCREEN_INVENTORY.md) for comparison.

## Reference tokens

| Area | Verified specification |
| --- | --- |
| Brand | Deep teal `#0F766E`, dark teal `#134E4A`, warm sand `#E8DCC8` |
| Surfaces | Canvas `#F8FAFC`, white surface `#FFFFFF`, subtle surface `#F1F5F9`, outline `#E2E8F0` |
| Text | Primary `#0F172A`, secondary `#64748B` |
| Semantics | Success `#16A34A`, warning `#D97706`, error `#DC2626`. Preserve the paired foreground and container values. |
| Type | Inter for UI, JetBrains Mono for identifiers, Lucide icons. Display 40px desktop and 30px mobile, headlines 28px and 22px, titles 18px and 15px, body 13–16px, mono 12px. |
| Layout | 1440px desktop reference, 1200px broad container, 440–760px auth and onboarding panels, and a 4px spacing base. |
| Shapes and motion | 8px controls, 12px cards, pill indicators, 1px borders, restrained shadows, and short state transitions. |

## Proposed implementation

- Carry semantic tokens into one Tailwind theme. Resolve the 20px spacing and 200ms surface-entry discrepancies between prose and token definitions.
- Share workspace shell, sidebar, mobile drawer, header, breadcrumbs, environment badge, page headers, filters, tables, status badges, KPI cards, fields, validation, steppers, dialogs, and feedback states. Keep lease editors, property cards, and pipeline boards in their features.
- The audit found missing sticker sheets, runtime CDN dependencies, and remote images with no bundled copies. Review approved variants against the HTML and use approved durable assets or fallbacks.
- Use flexible heights and responsive navigation. Prioritize essential table columns on mobile and make horizontal scrolling usable when necessary. Provide alternatives to drag-only interactions and textual alternatives for charts.
- Target WCAG 2.2 AA. Include skip navigation, visible focus, semantic labels, associated errors, announced status updates, and focus restoration. Verify contrast, keyboard operation, screen-reader behavior, zoom, and touch targets in the rendered app.
