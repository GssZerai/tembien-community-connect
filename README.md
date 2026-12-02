# Welcome to your Lovable project

## Project info

**URL**: https://lovable.dev/projects/0fe090fd-7935-4bc2-b4cd-aa3756afab12

## Getting started

Install dependencies and run the Vite development server:

```sh
npm install
npm run dev
```

This project uses Vite, TypeScript, React, shadcn-ui, and Tailwind CSS.

## Restore a Supabase database backup locally

This repository already includes `supabase/config.toml`, so you do not need to run `supabase init` unless you are setting up a fresh project directory without the `supabase/` folder. You will need Docker and the [Supabase CLI](https://supabase.com/docs/guides/cli) installed, plus the backup file supplied for your project.

1. Place `db_cluster.backup` in the repository root. Do not commit the backup; it may contain private or production data.
2. Set the local Postgres version to the version used by the backup and start the database:

   ```sh
   mkdir -p supabase/.temp
   echo '15.6.1.115' > supabase/.temp/postgres-version
   supabase db start --from-backup db_cluster.backup
   ```

3. Verify that the restored data is available:

   ```sh
   psql 'postgresql://postgres:postgres@localhost:54322/postgres'
   ```

To use local Auth, Storage, and Studio alongside the restored database, restart the local development stack:

```sh
supabase stop
supabase start
```

Local restore requires Supabase Postgres version 15.1.0.55 or later. Backups from earlier hosted Postgres versions may fail to restore. If the restore fails, inspect and attach the logs from the `supabase_db_*` Docker container when seeking support.

A database started with the Supabase CLI is for local development only; it is not production-ready and must not be used outside local development.

## Editing the project

- Use [Lovable](https://lovable.dev/projects/0fe090fd-7935-4bc2-b4cd-aa3756afab12) to make changes that sync automatically to this repository.
- Or clone the repository, install dependencies, and run the development server as described above. Pushed changes are reflected in Lovable.

## Deployment

Open the project in Lovable and select **Share → Publish**. For a custom domain, see [Lovable's custom domain guide](https://docs.lovable.dev/features/custom-domain#custom-domain).
