# Insurance CRM — Claude Code Starter Package

This repository is a build specification and starter package for a cloud-based CRM designed for independent health, Medicare, ACA, and life insurance agents.

## What this package contains

- A Claude Code operating file (`CLAUDE.md`)
- A master build prompt (`START_HERE_PROMPT.md`)
- Product and client-screen requirements
- Smart List Builder requirements
- Import and export requirements
- Recommended architecture and security model
- PostgreSQL/Supabase starter schema
- Seed data for dropdowns and reference values
- JSON specifications for fields, permissions, and Smart List operators
- TypeScript examples for age calculations and client reference values
- Acceptance criteria and phased build roadmap

## Recommended build order

1. Authentication, agencies, users, roles, and permissions
2. Client profile, contact records, notes, and audit history
3. Search, filtering, and Smart Lists
4. CSV/Excel import and export
5. Policies, applications, tasks, renewals, and documents
6. Compliance and commission modules
7. Mobile application

## Start in Claude Code

1. Extract this folder.
2. Open the folder in VS Code or a terminal.
3. Start Claude Code in the repository root.
4. Tell Claude Code:

   `Read CLAUDE.md and START_HERE_PROMPT.md. Then begin Phase 1 without changing the approved requirements.`

## Important product rule

The date of birth is the source of truth. Age is recalculated when DOB changes, whenever a client record opens, and by a scheduled maintenance job. The cached age is for searching and reporting only.

## Security rule

MBI, Medicaid identifiers, and other sensitive values must be encrypted, masked by default, permission controlled, and included in audit logs when viewed or changed.
