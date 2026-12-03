# Security Requirements

**Status: mandatory design requirements; implementation and independent review are still pending.**

## Encryption
- Derive vault encryption key using Argon2id with unique per-vault salt and persisted parameters.
- Encrypt secret payloads using AES-256-GCM.
- Generate a cryptographically secure unique nonce for every encryption operation.
- Store ciphertext, nonce, KDF salt/parameters, algorithm identifier, and schema/version metadata.
- Authenticate metadata as additional authenticated data where appropriate.
- Never persist plaintext secrets or derived keys.

## Master password and recovery
- Master password is distinct from the application sign-in password.
- Provide a high-entropy recovery key shown once and safely exportable by the user.
- Explain clearly: losing both master password and recovery key can make the vault permanently unrecoverable.
- Never implement a hidden server-side master key or recovery backdoor.

## Session safety
- Lock after configurable inactivity.
- Require re-authentication before revealing or copying sensitive values.
- Clear in-memory key material on lock where technically feasible.
- Avoid clipboard persistence; provide a clear-copy action and user warning.

## Data and infrastructure
- Enable RLS on every user-owned table.
- Use owner predicates such as `auth.uid() = user_id`; UPDATE policies require both USING and WITH CHECK.
- Keep Supabase service-role keys server-only.
- Never expose secrets in `NEXT_PUBLIC_*` variables.
- Private storage buckets require owner-scoped access policies.
- Do not log request bodies containing secrets.

## Release gate
No real credentials until encryption, recovery, lock behavior, RLS, backup/restore, and threat-model review have been tested.
