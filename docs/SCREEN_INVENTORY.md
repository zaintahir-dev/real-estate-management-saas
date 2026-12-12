# Screen inventory

IDs and titles come from the original Stitch exports. Routes, roles, and stages are proposed. Listed roles describe audiences. Action and record permissions still apply.

| Prefix | Route |
| --- | --- |
| W | `/workspaces/:workspaceSlug` |
| P | `/platform` |
| L | `/listings/:agencySlug` |
| R | `/portal/:workspaceSlug` |

Stages 1–3 form the initial release. Stages 4–5 deliver the remaining scope. See the [roadmap](DEVELOPMENT_ROADMAP.md).

## Entry and authentication

| ID | Stitch screen | Proposed route | Proposed roles | Stage |
| --- | --- | --- | --- | --- |
| [01](../../design-reference/01._platform_welcome/code.html) | Platform Welcome | `/` | Visitor | 5 |
| [02](../../design-reference/02._environment_selection/code.html) | Environment Selection | `/environments` | Visitor | 5 |
| [03](../../design-reference/03._super_admin_login/code.html) | Super Admin Login | `P/sign-in` | Platform administrator, signed out | 5 |
| [04](../../design-reference/04._agency_admin_login/code.html) | Agency Admin Login | `/sign-in` | Organization user, signed out | 1 |
| [05](../../design-reference/05._forgot_password/code.html) | Forgot Password | `/forgot-password` | Visitor | 1 |
| [06](../../design-reference/06._reset_password/code.html) | Reset Password | `/reset-password` | Visitor | 1 |

## Agency onboarding

| ID | Stitch screen | Proposed route | Proposed roles | Stage |
| --- | --- | --- | --- | --- |
| [07](../../design-reference/07._agency_registration_step_1/code.html) | Agency Registration — Step 1 | `/register/agency/details` | Agency applicant | 5 |
| [08](../../design-reference/08._agency_registration_step_2/code.html) | Agency Registration — Step 2 | `/register/agency/workspace` | Agency applicant | 5 |
| [09](../../design-reference/09._agency_registration_review/code.html) | Agency Registration Review | `/register/agency/review` | Agency applicant | 5 |
| [10](../../design-reference/10._registration_success_pending_approval/code.html) | Registration Success / Pending Approval | `/register/agency/pending` | Agency applicant | 5 |

## Platform administration

| ID | Stitch screen | Proposed route | Proposed roles | Stage |
| --- | --- | --- | --- | --- |
| [11](../../design-reference/11._super_admin_dashboard/code.html) | Super Admin Dashboard | `P` | Platform administrator | 5 |
| [12](../../design-reference/12._agencies_management/code.html) | Agencies Management | `P/agencies` | Platform administrator | 5 |
| [13](../../design-reference/13._agency_details/code.html) | Agency Details | `P/agencies/:agencyId` | Platform administrator | 5 |
| [14](../../design-reference/14._add_edit_agency/code.html) | Add / Edit Agency | `P/agencies/new`, `P/agencies/:agencyId/edit` | Platform administrator | 5 |
| [15](../../design-reference/15._subscription_management/code.html) | Subscription Management | `P/subscriptions` | Platform administrator | 5 |
| [16](../../design-reference/16._subscription_plans_management/code.html) | Subscription Plans Management | `P/plans` | Platform administrator | 5 |
| [17](../../design-reference/17._billing_invoices/code.html) | Billing & Invoices | `P/invoices` | Platform administrator | 5 |
| [18](../../design-reference/18._transactions_management/code.html) | Transactions Management | `P/transactions` | Platform administrator | 5 |
| [19](../../design-reference/19._platform_users_management/code.html) | Platform Users Management | `P/users` | Platform administrator | 5 |
| [20](../../design-reference/20._roles_permissions_management/code.html) | Roles & Permissions Management | `P/roles` | Platform administrator | 5 |

## Agency administration

| ID | Stitch screen | Proposed route | Proposed roles | Stage |
| --- | --- | --- | --- | --- |
| [21](../../design-reference/21._agency_admin_dashboard/code.html) | Agency Admin Dashboard | `W` | Administrator, property manager, authorized staff | 2 |
| [22](../../design-reference/22._agency_profile_branding/code.html) | Agency Profile & Branding | `W/settings/profile` | Organization administrator | 3 |
| [23](../../design-reference/23._branches_management/code.html) | Branches Management | `W/branches` | Organization administrator | 4 |
| [24](../../design-reference/24._branch_details/code.html) | Branch Details | `W/branches/:branchId` | Organization administrator | 4 |
| [25](../../design-reference/25._locations_areas_property_types_setup/code.html) | Locations, Areas & Property Types Setup | `W/settings/property-configuration` | Organization administrator | 4 |
| [26](../../design-reference/26._commission_fees_tax_settings/code.html) | Commission, Fees & Tax Settings | `W/settings/fees` | Organization administrator | 4 |
| [27](../../design-reference/27._lead_sources_pipeline_configuration/code.html) | Lead Sources & Pipeline Configuration | `W/settings/pipeline` | Organization administrator | 4 |
| [28](../../design-reference/28._lease_payment_document_settings/code.html) | Lease, Payment & Document Settings | `W/settings/leases` | Organization administrator | 4 |
| [29](../../design-reference/29._agency_staff_management/code.html) | Agency Staff Management | `W/settings/team` | Organization administrator | 3 |
| [30](../../design-reference/30._agency_roles_permissions/code.html) | Agency Roles & Permissions | `W/settings/roles` | Organization administrator | 3 |

## Property and unit management

| ID | Stitch screen | Proposed route | Proposed roles | Stage |
| --- | --- | --- | --- | --- |
| [31](../../design-reference/31._properties_dashboard/code.html) | Properties Dashboard | `W/properties/overview` | Administrator, property manager, authorized staff | 4 |
| [32](../../design-reference/32._properties_listing/code.html) | Properties Listing | `W/properties` | Administrator, property manager, authorized staff | 2 |
| [33](../../design-reference/33._add_edit_property/code.html) | Add / Edit Property | `W/properties/new`, `W/properties/:propertyId/edit` | Administrator, property manager, authorized staff | 2 |
| [34](../../design-reference/34._property_details/code.html) | Property Details | `W/properties/:propertyId` | Administrator, property manager, authorized staff | 2 |
| [35](../../design-reference/35._buildings_units_management/code.html) | Buildings & Units Management | `W/properties/:propertyId/units` | Administrator, property manager, authorized staff | 2 |
| [36](../../design-reference/36._property_owners/code.html) | Property Owners | `W/property-owners` | Administrator, property manager | 4 |
| [37](../../design-reference/37._listing_publishing_public_listing_management/code.html) | Listing Publishing & Public Listing Management | `W/listing-publication` | Authorized listing publisher | 4 |
| [38](../../design-reference/38._property_media_documents/code.html) | Property Media & Documents | `W/properties/:propertyId/media` | Administrator, property manager, authorized staff | 4 |
| [39](../../design-reference/39._valuation_price_history/code.html) | Valuation & Price History | `W/properties/:propertyId/valuation` | Administrator, property manager | 4 |
| [40](../../design-reference/40._import_export_listing_performance/code.html) | Import / Export & Listing Performance | `W/properties/tools` | Administrator, authorized property manager | 4 |

## CRM and viewings

| ID | Stitch screen | Proposed route | Proposed roles | Stage |
| --- | --- | --- | --- | --- |
| [41](../../design-reference/41._leads_dashboard/code.html) | Leads Dashboard | `W/leads/overview` | Administrator, assigned sales agent or staff | 4 |
| [42](../../design-reference/42._leads_listing/code.html) | Leads Listing | `W/leads` | Administrator, assigned sales agent or staff | 4 |
| [43](../../design-reference/43._add_edit_lead/code.html) | Add / Edit Lead | `W/leads/new`, `W/leads/:leadId/edit` | Administrator, assigned sales agent or staff | 4 |
| [44](../../design-reference/44._lead_details_activity_timeline/code.html) | Lead Details & Activity Timeline | `W/leads/:leadId` | Administrator, assigned sales agent or staff | 4 |
| [45](../../design-reference/45._sales_pipeline_board/code.html) | Sales Pipeline Board | `W/pipeline` | Administrator, assigned sales agent or staff | 4 |
| [46](../../design-reference/46._property_matching_recommendations/code.html) | Property Matching & Recommendations | `W/leads/:leadId/matches` | Administrator, assigned sales agent or staff | 4 |
| [47](../../design-reference/47._viewings_calendar_scheduling/code.html) | Viewings Calendar & Scheduling | `W/viewings` | Administrator, assigned sales agent or staff | 4 |
| [48](../../design-reference/48._viewing_details_feedback/code.html) | Viewing Details & Feedback | `W/viewings/:viewingId` | Administrator, assigned sales agent or staff | 4 |
| [49](../../design-reference/49._clients_directory/code.html) | Clients Directory | `W/clients` | Administrator, assigned sales agent or staff | 4 |
| [50](../../design-reference/50._follow_ups_tasks_reminders/code.html) | Follow-ups, Tasks & Reminders | `W/tasks` | Administrator, assigned sales agent or staff | 4 |

## Deals and sales

| ID | Stitch screen | Proposed route | Proposed roles | Stage |
| --- | --- | --- | --- | --- |
| [51](../../design-reference/51._deals_dashboard/code.html) | Deals Dashboard | `W/deals/overview` | Administrator, assigned sales agent or staff | 4 |
| [52](../../design-reference/52._deals_listing/code.html) | Deals Listing | `W/deals` | Administrator, assigned sales agent or staff | 4 |
| [53](../../design-reference/53._new_deal_offer/code.html) | New Deal / Offer | `W/deals/new` | Administrator, assigned sales agent or staff | 4 |
| [54](../../design-reference/54._deal_details_negotiation_history/code.html) | Deal Details & Negotiation History | `W/deals/:dealId` | Administrator, assigned sales agent or staff | 4 |
| [55](../../design-reference/55._agreements_document_generation/code.html) | Agreements & Document Generation | `W/deals/:dealId/agreements` | Administrator, assigned sales agent or staff | 4 |
| [56](../../design-reference/56._booking_installment_plans/code.html) | Booking & Installment Plans | `W/deals/:dealId/installments` | Administrator, assigned sales agent or staff | 4 |
| [57](../../design-reference/57._commission_management/code.html) | Commission Management | `W/sales/commissions` | Administrator, delegated sales manager | 4 |
| [58](../../design-reference/58._agent_performance_targets/code.html) | Agent Performance & Targets | `W/sales/performance` | Administrator, delegated sales manager | 4 |
| [59](../../design-reference/59._closing_checklist_property_handover/code.html) | Closing Checklist & Property Handover | `W/deals/:dealId/closing` | Administrator, assigned sales agent or staff | 4 |
| [60](../../design-reference/60._sales_reports_forecast/code.html) | Sales Reports & Forecast | `W/sales/reports` | Administrator, delegated sales manager | 4 |

## Occupants and leases

| ID | Stitch screen | Proposed route | Proposed roles | Stage |
| --- | --- | --- | --- | --- |
| [61](../../design-reference/61._rental_dashboard/code.html) | Rental Dashboard | `W/rentals` | Administrator, property manager, authorized staff | 4 |
| [62](../../design-reference/62._tenants_directory/code.html) | Tenants Directory | `W/occupants` | Administrator, property manager, authorized staff | 2 |
| [63](../../design-reference/63._tenant_profile/code.html) | Tenant Profile | `W/occupants/:occupantId` | Administrator, property manager, authorized staff | 2 |
| [64](../../design-reference/64._leases_management/code.html) | Leases Management | `W/leases` | Administrator, property manager, authorized staff | 2 |
| [65](../../design-reference/65._create_edit_lease/code.html) | Create / Edit Lease | `W/leases/new`, `W/leases/:leaseId/edit` | Administrator, property manager, authorized staff | 2 |
| [66](../../design-reference/66._lease_renewals_terminations/code.html) | Lease Renewals & Terminations | `W/lease-events` | Administrator, property manager | 4 |

## Rental finance

| ID | Stitch screen | Proposed route | Proposed roles | Stage |
| --- | --- | --- | --- | --- |
| [67](../../design-reference/67._rent_invoices_schedules/code.html) | Rent Invoices & Schedules | `W/rentals/invoices` | Administrator, authorized rental or finance staff | 4 |
| [68](../../design-reference/68._rent_collection_payments/code.html) | Rent Collection & Payments | `W/rentals/payments` | Administrator, authorized rental or finance staff | 4 |
| [69](../../design-reference/69._security_deposits_inspections/code.html) | Security Deposits & Inspections | `W/rentals/deposits` | Administrator, authorized rental or finance staff | 4 |
| [70](../../design-reference/70._owner_statements_payouts/code.html) | Owner Statements & Payouts | `W/rentals/owner-payouts` | Administrator, authorized rental or finance staff | 4 |

## Maintenance

| ID | Stitch screen | Proposed route | Proposed roles | Stage |
| --- | --- | --- | --- | --- |
| [71](../../design-reference/71._maintenance_dashboard/code.html) | Maintenance Dashboard | `W/maintenance` | Administrator, property manager, authorized maintenance staff | 4 |
| [72](../../design-reference/72._maintenance_requests_listing/code.html) | Maintenance Requests Listing | `W/maintenance/requests` | Administrator, property manager, authorized maintenance staff | 4 |
| [73](../../design-reference/73._request_details_timeline/code.html) | Request Details & Timeline | `W/maintenance/requests/:requestId` | Administrator, property manager, authorized maintenance staff | 4 |
| [74](../../design-reference/74._work_orders_scheduling/code.html) | Work Orders & Scheduling | `W/maintenance/work-orders` | Administrator, property manager, authorized maintenance staff | 4 |
| [75](../../design-reference/75._vendors_technicians_directory/code.html) | Vendors & Technicians Directory | `W/maintenance/vendors` | Administrator, property manager, authorized maintenance staff | 4 |
| [76](../../design-reference/76._cost_estimates_approvals/code.html) | Cost Estimates & Approvals | `W/maintenance/estimates` | Administrator, property manager, authorized maintenance staff | 4 |
| [77](../../design-reference/77._inspections_preventive_maintenance/code.html) | Inspections & Preventive Maintenance | `W/maintenance/inspections` | Administrator, property manager, authorized maintenance staff | 4 |

## Agency accounting

| ID | Stitch screen | Proposed route | Proposed roles | Stage |
| --- | --- | --- | --- | --- |
| [78](../../design-reference/78._agency_accounting_income_expenses/code.html) | Agency Accounting – Income & Expenses | `W/accounting` | Administrator, delegated finance staff | 4 |
| [79](../../design-reference/79._invoices_receipts/code.html) | Invoices & Receipts | `W/accounting/invoices` | Administrator, delegated finance staff | 4 |
| [80](../../design-reference/80._financial_reports_month_end_closing/code.html) | Financial Reports & Month-End Closing | `W/accounting/close` | Administrator, delegated finance staff | 4 |

## Public listings

| ID | Stitch screen | Proposed route | Proposed roles | Stage |
| --- | --- | --- | --- | --- |
| [81](../../design-reference/81._public_property_search_listings/code.html) | Public Property Search & Listings | `L` | Public visitor | 5 |
| [82](../../design-reference/82._property_details_inquiry/code.html) | Property Details & Inquiry | `L/:listingSlug` | Public visitor | 5 |

## Role portals

| ID | Stitch screen | Proposed route | Proposed roles | Stage |
| --- | --- | --- | --- | --- |
| [83](../../design-reference/83._tenant_dashboard_rent_payments/code.html) | Tenant Dashboard & Rent Payments | `R/tenant` | Renter with linked tenancy | 5 |
| [84](../../design-reference/84._tenant_maintenance_requests/code.html) | Tenant Maintenance Requests | `R/tenant/maintenance` | Renter with linked tenancy | 5 |
| [85](../../design-reference/85._owner_dashboard_portfolio/code.html) | Owner Dashboard & Portfolio | `R/owner` | Owner with linked properties | 5 |
| [86](../../design-reference/86._owner_statements_approvals_payouts/code.html) | Owner Statements, Approvals & Payouts | `R/owner/statements` | Owner with linked properties | 5 |
| [87](../../design-reference/87._agent_dashboard/code.html) | Agent Dashboard | `R/agent` | Assigned agent | 5 |
| [88](../../design-reference/88._agent_leads_viewings/code.html) | Agent Leads & Viewings | `R/agent/assignments` | Assigned agent | 5 |
| [89](../../design-reference/89._maintenance_technician_dashboard/code.html) | Maintenance Technician Dashboard | `R/technician` | Assigned technician | 5 |
| [90](../../design-reference/90._technician_job_details/code.html) | Technician Job Details | `R/technician/jobs/:jobId` | Assigned technician | 5 |

## Reporting and communications

| ID | Stitch screen | Proposed route | Proposed roles | Stage |
| --- | --- | --- | --- | --- |
| [91](../../design-reference/91._real_estate_analytics_reports/code.html) | Real Estate Analytics & Reports | `W/reports` | Administrator, staff with feature permission | 5 |
| [92](../../design-reference/92._report_builder/code.html) | Report Builder | `W/reports/builder` | Administrator, staff with feature permission | 5 |
| [93](../../design-reference/93._communication_center/code.html) | Communication Center | `W/communications` | Administrator, staff with feature permission | 5 |
| [94](../../design-reference/94._marketing_campaigns/code.html) | Marketing & Campaigns | `W/marketing` | Administrator, staff with feature permission | 5 |
| [95](../../design-reference/95._notifications_management/code.html) | Notifications Management | `W/settings/notifications` | Administrator, staff with feature permission | 5 |

## Governance and integrations

| ID | Stitch screen | Proposed route | Proposed roles | Stage |
| --- | --- | --- | --- | --- |
| [96](../../design-reference/96._client_feedback_reviews/code.html) | Client Feedback & Reviews | `W/feedback` | Administrator, delegated staff | 5 |
| [97](../../design-reference/97._licenses_contracts_documents/code.html) | Licenses, Contracts & Documents | `W/documents` | Administrator, delegated staff | 5 |
| [98](../../design-reference/98._audit_logs_activity_history/code.html) | Audit Logs & Activity History | `W/settings/audit` | Organization administrator | 5 |
| [99](../../design-reference/99._integrations_system_configuration/code.html) | Integrations & System Configuration | `W/settings/integrations` | Organization administrator | 5 |
| [100](../../design-reference/100._agency_settings_security/code.html) | Agency Settings & Security | `W/settings/security` | Organization administrator | 5 |
