# Supabase Setup (planned)

1. Create a dedicated Supabase project for Personal Vault. Do not reuse another product's project without an explicit decision.
2. Configure Auth providers and redirect URLs for local and production environments.
3. Apply versioned SQL migrations.
4. Enable RLS on all user-owned tables and verify owner-scoped policies.
5. Create private storage buckets and owner-scoped storage policies.
6. Add only the project URL and anon/publishable key to the local environment.
7. Keep service-role keys server-only; never commit them or expose them through `NEXT_PUBLIC_*`.
8. Test cross-user isolation before adding real data.

This repository does not contain production Supabase credentials.
