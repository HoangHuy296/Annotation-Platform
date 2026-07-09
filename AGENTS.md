<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your
training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code.
Heed deprecation notices.

<!-- END:nextjs-agent-rules -->
# Package Manager

Always use `pnpm`. Never use `npm` or `yarn`.
# AGENTS.md

# Agent Rules for Annotation Platform

You are implementing a browser-based multi-modal data annotation platform.

## Architecture Rules

- PostgreSQL Job is the source of truth.
- BullMQ / Redis is queue transport only.
- MinIO stores binary files.
- PostgreSQL stores metadata only.
- Next.js Backend API validates requests, writes metadata, creates Job records, and enqueues BullMQ jobs.
- Private Worker handles long-running processing.
- Dataset is the central entity.
- Asset.modality selects the workspace engine.
- Annotation.geometry is the canonical geometry payload.
- Annotation.version prevents stale autosave overwrites.

## Must Not Do

- Do not create a Project model.
- Do not create ImportJob, ExportJob, or RepositorySyncJob models.
- Do not let the Backend API clone repositories.
- Do not store binary files in PostgreSQL.
- Do not expose MinIO credentials.
- Do not expose provider tokens.
- Do not use Redis as source of truth.
- Do not store full Job.input in Redis.
- Do not create separate workspace routes per modality.
- Do not skip phases.
- Do not implement later phases early.

## Phase Workflow

For each phase, follow:

1. Spec
2. Plan
3. Tasks
4. Implement
5. Review

Stop after review. Do not continue to the next phase without explicit instruction.

## After Each Phase, Report

- Files created
- Files modified
- Commands to run
- Environment variables needed
- Database migration changes
- Known limitations
- Acceptance criteria status
- Next recommended phase