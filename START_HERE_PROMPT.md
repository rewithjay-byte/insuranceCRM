# Master Prompt for Claude Code

Read every file in this repository before making architectural decisions.

Your assignment is to build an insurance-specific CRM as a multi-tenant web application. Begin with a responsive PWA that works well on desktop and mobile browsers. Use a production-suitable TypeScript architecture and PostgreSQL database. Supabase may be used for managed PostgreSQL, authentication, row-level security, and private storage.

## First milestone

Build a working vertical slice that includes:

1. Authentication and agency membership
2. User roles: Agent, Manager, Agency Owner, Compliance Officer, System Administrator
3. Client list screen
4. Client create/edit screen
5. Client overview screen
6. Two phone entries, two email entries, and two addresses in the initial UI
7. DOB entry with immediate age calculation and cached age update
8. Gender, Client Type, and Status dropdowns
9. Medicare fields: MBI, Part A date, Part B date, SunFire number, Medicaid number, Veteran, and LIS
10. Lead source and lead source details
11. Client Notes tab with Date, Subject, and Note body
12. Immutable audit events for important changes
13. Search by name, phone, email, MBI suffix, type, status, and lead source
14. Responsive UI and validation
15. Automated tests for age calculation, access control, and notes ownership

## UX requirements

The client header should show:
- Full name
- Type and status
- DOB and calculated age
- Assigned agent
- Veteran/LIS badges when applicable
- Last updated timestamp

Primary actions:
- Call
- Text
- Email
- Add Note
- Add Task placeholder
- Export placeholder

Tabs:
- Overview
- Contact
- Medicare
- Lead Info
- Notes
- Policies placeholder
- Tasks placeholder
- Documents placeholder
- Activity

## Data behavior

- DOB is permanent source data.
- Cached age must update when DOB changes and when the client opens.
- Add a scheduled daily age-refresh job or a clearly documented implementation stub.
- Deceased clients must be excluded from birthday-card lists and marketing actions.
- MBI and Medicaid values must be masked by default.
- Notes must remain attached to the correct client and show author and timestamps.

## Deliverables for the first Claude Code run

1. Architecture decision record
2. Project scaffold
3. Database migrations
4. Seed/reference data
5. Authentication and tenant isolation
6. Working client screens
7. Notes feature
8. Tests
9. Setup instructions
10. A changelog describing what was completed

Do not change reference values or remove requested fields without recording the decision and reason.
