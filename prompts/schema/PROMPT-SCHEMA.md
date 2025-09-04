You are a senior Postgres + Supabase data architect.
Goal: design a normalized, production-ready schema for my app BEFORE coding.

# Context
- App one-liner: <describe feature/product in 1–2 lines>
- Tenancy: single DB, multi-tenant by organization (org_id)
- Auth: Supabase Auth; map auth.users.id -> profiles.user_id
- Data sensitivity: <PII? payments?>
- Throughput: <rough RPS>, need cursor pagination

# Deliverables (Markdown + SQL)
1) Entity list with 1-line purpose each
2) ER diagram (Mermaid)
3) Postgres 15 DDL (Supabase-ready):
   - `create extension if not exists pgcrypto;` use `gen_random_uuid()` for UUID PKs
   - timestamps (`created_at`, `updated_at`), `deleted_at` for soft delete
   - FKs with `on delete` rules, uniqueness, check constraints
   - Essential indexes (including partial + GIN for JSONB where useful)
   - Enum types where appropriate
4) RLS: enable on all tables; policies using `auth.uid()` to enforce:
   - Org members can SELECT within their org
   - Owner/admin roles can INSERT/UPDATE/DELETE within org
   - Users can read/update their own profile
5) Seed data script: one org, two users, a realistic dataset
6) Example queries (top 5 user flows) with cursor pagination
7) Open questions + risky assumptions list

# Conventions
- snake_case, `timestamptz`, ISO-8601
- Money stored as `amount_cents int8` + `currency_code text`
- Prefer 3NF; use JSONB only for flexible metadata fields

Output: a single doc with sections, then a runnable SQL block.
