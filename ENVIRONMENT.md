# Environment setup and deployment

1. Install dependencies with `npm ci`.
2. Copy `.env.example` to `.env.local` and configure a development Firebase project.
3. Run `npm run dev` and use synthetic data only.
4. Set the required variables in the deployment environment before running `npm run build` or merging this cleanup.

Vite exposes `VITE_*` variables to the client bundle. Never place server credentials, service-account keys, database passwords, or Supabase service-role keys in these variables. Firebase client configuration and Supabase anonymous/public keys must be protected by appropriately scoped security rules and row-level security. Review historical values and rotate any privileged credentials exposed in repository history. This change does not rewrite history or alter live services.

Generated build output and installed dependencies are not source code; rebuild them locally or in CI.
