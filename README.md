# Personal Vault

A private, personal workspace for organizing digital projects, accounts, credentials, and important resources.

> **Security status: planning / scaffold stage. Do not store real passwords, recovery codes, API keys, or other secrets in this repository or in an unreviewed deployment.**

## Product direction

Personal Vault is designed as a mobile-first personal digital asset vault. The first landing view is **Projects**. A project can connect to multiple accounts and resources; one account may also be linked to multiple projects.

### Planned areas

- **Projects** — organize websites, products, clients, and personal initiatives.
- **Accounts** — keep service/account records, including multiple accounts at the same provider.
- **Login methods** — email/password, username/password, Google OAuth, Apple OAuth, phone OTP, passkey, and other.
- **Resources** — URLs, notes, documents, and supporting references.
- **Credential center** — encrypted secrets with explicit reveal/copy controls and a login shortcut.

Social media is a distinct service category, separate from developer and infrastructure services. Planned subcategories include social networks, photo & video, video platforms, short video, professional networks, messaging, microblogging, and communities.

## Intended stack

- Next.js App Router + TypeScript
- Tailwind CSS
- Supabase Auth, PostgreSQL, and Storage
- Vercel deployment

## Security principles

Credential storage is not considered ready until client-side encryption and recovery behavior have been implemented and independently reviewed.

The intended design includes:
- Argon2id key derivation from a separate master password
- AES-256-GCM authenticated encryption with a unique nonce per encryption
- Versioned encryption metadata
- A recovery key and a clear recovery-loss warning
- Automatic lock timeout and re-authentication before revealing/copying secrets
- No plaintext secrets sent to application servers
- No secrets in URLs, query strings, logs, analytics, or `NEXT_PUBLIC_*` variables
- Row Level Security on every user-owned database table

Google OAuth credentials belong to the user's Google account; do not create or store a separate third-party password for a Google OAuth login. Login shortcuts may copy user-approved fields and open the service login URL, but must not claim to autofill cross-origin forms.

**If both the master password and recovery key are lost, encrypted data may be permanently unrecoverable.**

## Development status

This repository is being initialized. Authentication, database schema, encryption, recovery, and deployment are not yet production-ready.

See:
- [Product requirements](./docs/PRD.md)
- [Architecture](./docs/ARCHITECTURE.md)
- [Database design](./docs/DATABASE.md)
- [Security requirements](./docs/SECURITY.md)
- [UI specification](./docs/UI-SPEC.md)
- [Roadmap](./docs/ROADMAP.md)

## License

MIT. See [LICENSE](./LICENSE).
