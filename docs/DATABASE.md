# Database Design (planned)

All user-owned records include `user_id uuid not null references auth.users(id)`. Enable RLS on every table and scope reads/writes to `auth.uid() = user_id`.

## Tables
- `profiles`: user preferences and display settings.
- `projects`: project metadata.
- `services`: provider catalog and taxonomy; may be global read-only seed data or user-owned extensions.
- `accounts`: one row per distinct account at a service; includes login method and non-secret identifiers.
- `project_accounts`: many-to-many project/account relation.
- `resources`: URLs, notes, and document metadata.
- `project_resources`: many-to-many project/resource relation.
- `vault_items`: encrypted secret payload and encryption metadata only.
- `activity_events`: non-sensitive audit events; never store secret values.

## Account login_method
Allowed values: `email_password`, `username_password`, `google_oauth`, `apple_oauth`, `phone_otp`, `passkey`, `other`.

## Encrypted vault item fields
- `ciphertext`
- `nonce`
- `kdf_algorithm`
- `kdf_salt`
- `kdf_parameters` (JSON)
- `encryption_algorithm`
- `format_version`
- timestamps and owner identifier

Do not store plaintext password, recovery code, API key, or private key in ordinary account columns.

## Relationships
Projects and accounts are many-to-many. Projects and resources are many-to-many. One service can have many account records.
