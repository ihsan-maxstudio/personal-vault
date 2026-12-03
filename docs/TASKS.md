# Implementation Tasks

## Foundation
- [ ] Initialize Next.js App Router + TypeScript + Tailwind.
- [ ] Add linting, formatting, and type-check scripts.
- [ ] Add environment validation and safe example variables.
- [ ] Establish Supabase client boundaries.
- [ ] Document local setup.

## Database
- [ ] Write versioned migrations.
- [ ] Add owner-scoped RLS policies to every user-owned table.
- [ ] Test cross-user access denial.
- [ ] Configure private storage policies.

## Product
- [ ] Build Projects landing page.
- [ ] Build project CRUD and cover upload.
- [ ] Build service taxonomy and account CRUD.
- [ ] Add many-to-many project links.
- [ ] Add resource/document metadata management.

## Security
- [ ] Implement client-side Argon2id key derivation.
- [ ] Implement AES-256-GCM encryption with unique nonces.
- [ ] Implement versioned encryption metadata.
- [ ] Implement master password and recovery key flows.
- [ ] Implement lock timeout and re-authentication.
- [ ] Verify no plaintext secret reaches server/logs.
- [ ] Complete threat-model and security review.
