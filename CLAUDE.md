# CLAUDE.md — Insurance CRM Build Instructions

## Mission

Build a production-quality, multi-tenant insurance CRM for independent agents and agencies. The first release must prioritize speed, simple data entry, accurate client records, Smart Lists, reliable import/export, auditability, and secure handling of sensitive information.

## Product principles

1. Do not create a generic contact manager. Every screen must reflect insurance-agent workflows.
2. Keep the client screen fast and uncluttered.
3. Date of birth is the source of truth for age.
4. Smart Lists store rules, not copied result sets.
5. Users own their data and must be able to import and export it safely.
6. Sensitive identifiers are masked by default.
7. Every important change must create an audit event.
8. Never silently overwrite imported records.
9. Enforce tenant isolation at the database layer, not only in the UI.
10. Prefer simple, maintainable architecture over premature complexity.

## Recommended stack

- Web/PWA: Next.js, React, TypeScript
- UI: accessible component library and responsive layout
- API: protected server routes or a dedicated TypeScript API
- Database: PostgreSQL
- Initial managed platform: Supabase is acceptable
- Files: private object storage with expiring signed links
- Background jobs: durable queue for imports, exports, reminders, and scheduled recalculations
- Mobile later: Expo React Native

Do not hard-code obsolete package versions. Select current stable versions at implementation time and document them.

## Required Phase 1 scope

- Agency creation
- Authentication
- User profile
- Roles and permissions
- Client create/read/update/archive
- Client contact methods
- Client addresses
- Client notes
- Age calculation and caching
- Audit history
- Client search
- Responsive desktop and mobile layout

## Required Phase 2 scope

- Smart List Builder
- Static lists
- Dynamic saved lists
- AND/OR and grouped rules
- User-selectable result columns
- Bulk selection
- CSV and Excel export
- Export audit history

## Required Phase 3 scope

- CSV and Excel import
- Field mapping
- Saved mappings
- Validation preview
- Duplicate detection
- Skip, update, merge, create-new, or review duplicate choices
- Import job history and downloadable error report

## Client field requirements

Use `docs/02_CLIENT_PROFILE.md` and `app-spec/client-fields.json` as the authoritative specification.

## Required reference values

Client Type:
- Prospect
- Client
- X-Prospect
- X-Client
- Lead
- ACA
- X-ACA

Status:
- App Submitted
- Cancelled
- Enrolled
- Deceased

Gender:
- M
- F

## Age behavior

- Recalculate immediately when DOB is entered or changed.
- Recalculate whenever a client record is opened.
- Persist a cached age and timestamp for filtering/reporting.
- Run a scheduled daily recalculation.
- Birthday lists must use month/day from DOB rather than cached age.
- Suppress birthday-card actions when status is Deceased.

## Notes behavior

Each note belongs to exactly one client and includes:
- Note date/time
- Subject
- Body
- Created by
- Created at
- Updated by
- Updated at
- Optional note type
- Optional attachment
- Optional private flag

Edits must preserve history in the audit log. Avoid hard deletion. Use soft deletion or immutable revisions where appropriate.

## Import/export behavior

- All imports must use a staged workflow: upload, map, validate, preview, resolve duplicates, commit, report.
- Never silently overwrite existing data.
- Exports must allow selected records, all matching records, and selected columns.
- Every export must log who exported, what filters/list was used, which fields were included, record count, format, and time.
- Sensitive fields require explicit permission and an additional confirmation step.

## Smart Lists

- Store the filter definition as JSON plus normalized metadata.
- Support static and dynamic lists.
- Support nested AND/OR groups.
- Use an allowlist of fields and operators.
- Validate every rule server-side.
- Query only records inside the current agency.
- Results must be exportable using the visible or selected columns.

## Security requirements

- Multi-tenant agency isolation
- Row-level security or equivalent server-enforced isolation
- MFA-ready authentication
- Role-based permissions
- Private file storage
- Encryption in transit and at rest
- Field-level encryption for MBI and Medicaid identifiers where practical
- Mask sensitive identifiers by default
- Audit viewing and changes to sensitive fields
- Expiring export links
- Export and import history
- Rate limiting and session expiration
- Backups and restore procedures

## Engineering quality

- Use strict TypeScript.
- Validate input at API boundaries.
- Write database migrations.
- Add unit tests for age logic, Smart List rule parsing, duplicate matching, and permission checks.
- Add integration tests for client creation, notes, import preview, export generation, and tenant isolation.
- Do not log full MBI, Medicaid number, access tokens, passwords, or raw uploaded sensitive files.
- Use accessible labels and keyboard navigation.

## Before coding each phase

1. Read the relevant specification files.
2. Produce a short implementation plan.
3. Identify schema changes.
4. List acceptance criteria.
5. Build the smallest complete vertical slice.
6. Run tests and document remaining gaps.

## Do not build yet

Unless explicitly requested, do not start with:
- Carrier quoting integrations
- Telephony platform
- Automated plan recommendations
- Payroll or accounting
- Full commission reconciliation
- Native mobile application
- Consumer-facing marketplace
