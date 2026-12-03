# Product Requirements — Personal Vault

## 1. Purpose
A personal workspace to organize digital projects, accounts, login references, documents, and encrypted credentials in one place.

## 2. Product principles
- Personal scope, not a multi-tenant team product in the first release.
- Mobile-first, minimal interface.
- Projects are the first landing page.
- A service provider can have multiple separate accounts.
- Accounts and resources can be linked to multiple projects.
- Security must precede real credential entry.

## 3. Core entities
- Project: name, description, status, cover, tags.
- Service: provider identity, category, subcategory, official URL.
- Account: service reference, account label, email, username, login URL, login method, notes, recovery reference.
- Credential: encrypted secret payload only; never plaintext.
- Resource: URL, note, document metadata, or reference.
- Project links: many-to-many relationships among projects, accounts, and resources.

## 4. Login methods
`email_password`, `username_password`, `google_oauth`, `apple_oauth`, `phone_otp`, `passkey`, `other`.

OAuth accounts must not be represented as if they have a provider-specific password. A Google OAuth login uses the Google account's authentication.

## 5. Service taxonomy
Social Media is its own top-level category. Suggested subcategories: Social Network, Photo & Video, Video Platform, Short Video, Professional, Messaging, Microblogging, Community. Developer and infrastructure services remain separate.

## 6. Login shortcut
A user may copy an explicitly selected email, username, or secret and open the saved login URL. Do not promise cross-origin autofill. Never place credentials in a URL or query parameter.

## 7. Non-goals for initial release
- Shared/team vaults
- Browser extension or cross-origin autofill
- Automatic credential scraping
- Password synchronization from third-party services

## 8. Acceptance criteria
- Users can create and organize projects.
- Accounts support multiple login methods and multiple accounts per service.
- Projects can link to multiple accounts/resources and vice versa.
- Secret values remain encrypted client-side before persistence.
- RLS prevents users from reading or changing another user's records.
- Recovery and lock behavior are tested before production credential use.
