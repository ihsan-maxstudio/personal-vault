# Architecture

## Stack
- Next.js App Router + TypeScript
- Tailwind CSS
- Supabase Auth, PostgreSQL, Storage
- Vercel

## Application boundaries
1. Presentation layer: mobile-first pages and components.
2. Domain layer: projects, services, accounts, resources, vault state.
3. Security layer: client-side key derivation, encryption/decryption, lock state.
4. Persistence layer: Supabase client for authenticated data and encrypted payloads.
5. Storage layer: private Supabase buckets with owner-scoped policies.

## Data flow
- Authenticate the user with Supabase Auth.
- Unlock the vault locally using a separate master password.
- Derive a key with Argon2id using a unique salt and stored KDF parameters.
- Encrypt secret payloads using AES-256-GCM and a fresh unique nonce.
- Persist ciphertext, nonce, salt/KDF metadata, and format version only.
- Decrypt only in the user's client session after successful unlock.

## Deployment
Vercel hosts the Next.js application. Supabase is a separate backend. Environment variables must be classified and documented; service-role keys are server-only and must never be exposed to the browser.

## Design constraints
- Do not put secret values in URLs, logs, analytics, error messages, or client-visible environment variables.
- Do not claim login autofill across origins.
- All database access is authenticated and protected by RLS.
- No production deployment with real credentials until security review is complete.
