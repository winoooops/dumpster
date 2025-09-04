# Dumpster App Database Schema Design

## Context
- **App one-liner**: Universal content ingestion system that processes URLs, PDFs, audio, and text into Google Drive using AI summarization
- **Tenancy**: Single DB, multi-tenant by user (user_id)
- **Auth**: Supabase Auth; map auth.users.id -> users.id
- **Data sensitivity**: User content, processing metadata, OAuth tokens
- **Throughput**: ~100 RPS, need cursor pagination

## 1. Entity List

### Core Entities
- **users** - User accounts and profiles
- **organizations** - Optional org support for future team features
- **dumps** - Content processing requests (your "dumpies")
- **dump_content** - Processed content results
- **processing_jobs** - Async job queue and status tracking
- **oauth_tokens** - Third-party authentication tokens
- **user_preferences** - User settings and configuration
- **storage_locations** - External storage (Google Drive, etc.)

### Supporting Entities
- **collectors** - Hierarchical categorization system (bins and collectors)
- **collector_membership** - Hierarchical relationships between collectors
- **dump_collectors** - Many-to-many relationship between dumps and collectors
- **tags** - Content categorization
- **dump_tags** - Many-to-many relationship between dumps and tags
- **processing_logs** - Detailed job execution logs
- **api_keys** - API access management
- **webhooks** - Webhook configuration and delivery

## 2. ERD

![ERD](/resources/ERD.png)

```mermaid
erDiagram
    users ||--o{ dumps : "creates"
    users ||--o{ processing_jobs : "owns"
    users ||--o{ oauth_tokens : "has"
    users ||--o{ user_preferences : "has"
    users ||--o{ api_keys : "has"
    users ||--o{ webhooks : "configures"
    users ||--o{ collectors : "organizes"
    
    dumps ||--|| processing_jobs : "processes"
    dumps ||--o{ dump_tags : "has"
    dumps ||--|| dump_content : "contains"
    dumps ||--o{ dump_collectors : "categorized_in"
    
    dump_content ||--o{ storage_locations : "stored_in"
    
    tags ||--o{ dump_tags : "used_in"
    
    collectors ||--o{ collector_membership : "has_children"
    collectors ||--o{ dump_collectors : "contains_dumps"
    
    processing_jobs ||--o{ processing_logs : "generates"

    users {
        uuid id PK
        text email UK
        text name
        text avatar_url
        text provider
        jsonb provider_metadata
        timestamptz created_at
        timestamptz updated_at
        timestamptz deleted_at
    }
    
    dumps {
        uuid id PK
        uuid user_id FK
        text title
        text source_type
        text source_url
        text source_content_hash
        jsonb source_metadata
        text status
        timestamptz created_at
        timestamptz updated_at
        timestamptz deleted_at
    }
    
    processing_jobs {
        uuid id PK
        uuid dump_id FK
        text job_type
        text status
        jsonb job_config
        jsonb job_result
        int8 progress_percent
        timestamptz started_at
        timestamptz completed_at
        timestamptz created_at
        timestamptz updated_at
    }
    
    dump_content {
        uuid id PK
        uuid dump_id FK
        text title
        text summary
        text[] keywords
        text extracted_text
        jsonb content_metadata
        uuid storage_location_id FK
        timestamptz created_at
        timestamptz updated_at
    }
    
    collectors {
        uuid id PK
        uuid user_id FK
        uuid parent_id FK
        text name
        text description
        text type
        text color
        jsonb metadata
        int4 sort_order
        timestamptz created_at
        timestamptz updated_at
        timestamptz deleted_at
    }
    
    collector_membership {
        uuid id PK
        uuid parent_id FK
        uuid child_id FK
        text relationship_type
        timestamptz created_at
        timestamptz updated_at
    }
    
    dump_collectors {
        uuid id PK
        uuid dump_id FK
        uuid collector_id FK
        timestamptz created_at
    }
```

## 3. Postgres 15 DDL

```sql
-- Enable required extensions
create extension if not exists pgcrypto;
create extension if not exists "uuid-ossp";

-- Create enum types
create type dump_status as enum ('pending', 'processing', 'completed', 'failed', 'cancelled');
create type job_status as enum ('queued', 'processing', 'completed', 'failed', 'retry');
create type job_type as enum ('scraping', 'ai_processing', 'storage', 'notification');
create type source_type as enum ('url', 'pdf', 'audio', 'text');
create type storage_provider as enum ('google_drive', 's3', 'local');
create type collector_type as enum ('bin', 'collector');
create type collector_relationship as enum ('parent_child', 'related');

-- Create functions
create or replace function update_updated_at_column()
returns trigger as $$
begin
    new.updated_at = now();
    return new;
end;
$$ language 'plpgsql';

create or replace function generate_dump_id()
returns trigger as $$
begin
    new.id = 'dump_' || substring(gen_random_uuid()::text, 1, 8);
    return new;
end;
$$ language 'plpgsql';

-- Automatic collector assignment based on content analysis
create or replace function assign_collectors_on_content_completion()
returns trigger as $$
declare
    v_content_text text;
    v_keywords text[];
    v_ai_keywords text[] := array['ai', 'artificial intelligence', 'machine learning', 'deep learning', 'neural network', 'llm', 'gpt'];
    v_coding_keywords text[] := array['code', 'programming', 'development', 'software', 'api', 'algorithm', 'data structure'];
    v_web_keywords text[] := array['web', 'frontend', 'backend', 'javascript', 'react', 'html', 'css', 'node.js'];
    v_ml_keywords text[] := array['machine learning', 'ml', 'training', 'model', 'dataset', 'supervised', 'unsupervised'];
    v_system_keywords text[] := array['system', 'architecture', 'design', 'scalability', 'distributed', 'microservice'];
begin
    -- Get content text and keywords from the completed dump
    select dc.extracted_text, dc.keywords
    into v_content_text, v_keywords
    from dump_content dc
    where dc.dump_id = new.dump_id;
    
    if v_content_text is not null then
        -- Assign to AI & Coding collector if content matches AI/ML keywords
        if exists (
            select 1 from unnest(v_ai_keywords || v_coding_keywords) as kw
            where lower(v_content_text) like '%' || kw || '%'
        ) then
            insert into dump_collectors (dump_id, collector_id, is_primary)
            select new.dump_id, c.id, true
            from collectors c
            where c.user_id = (select user_id from dumps where id = new.dump_id)
            and c.name = 'AI & Coding'
            and c.type = 'collector'
            and not exists (
                select 1 from dump_collectors dc2 
                where dc2.dump_id = new.dump_id and dc2.collector_id = c.id
            );
        end if;
        
        -- Assign to Machine Learning collector if content matches ML keywords
        if exists (
            select 1 from unnest(v_ml_keywords) as kw
            where lower(v_content_text) like '%' || kw || '%'
        ) then
            insert into dump_collectors (dump_id, collector_id, is_primary)
            select new.dump_id, c.id, true
            from collectors c
            where c.user_id = (select user_id from dumps where id = new.dump_id)
            and c.name = 'Machine Learning'
            and c.type = 'collector'
            and not exists (
                select 1 from dump_collectors dc2 
                where dc2.dump_id = new.dump_id and dc2.collector_id = c.id
            );
        end if;
        
        -- Assign to Web Development collector if content matches web keywords
        if exists (
            select 1 from unnest(v_web_keywords) as kw
            where lower(v_content_text) like '%' || kw || '%'
        ) then
            insert into dump_collectors (dump_id, collector_id, is_primary)
            select new.dump_id, c.id, true
            from collectors c
            where c.user_id = (select user_id from dumps where id = new.dump_id)
            and c.name = 'Web Development'
            and c.type = 'collector'
            and not exists (
                select 1 from dump_collectors dc2 
                where dc2.dump_id = new.dump_id and dc2.collector_id = c.id
            );
        end if;
        
        -- Assign to System Design collector if content matches system keywords
        if exists (
            select 1 from unnest(v_system_keywords) as kw
            where lower(v_content_text) like '%' || kw || '%'
        ) then
            insert into dump_collectors (dump_id, collector_id, is_primary)
            select new.dump_id, c.id, true
            from collectors c
            where c.user_id = (select user_id from dumps where id = new.dump_id)
            and c.name = 'System Design'
            and c.type = 'collector'
            and not exists (
                select 1 from dump_collectors dc2 
                where dc2.dump_id = new.dump_id and dc2.collector_id = c.id
            );
        end if;
    end if;
    
    return new;
end;
$$ language 'plpgsql';

-- Core tables
create table users (
    id uuid primary key default gen_random_uuid(),
    email text not null unique,
    name text,
    avatar_url text,
    provider text not null default 'google',
    provider_metadata jsonb default '{}',
    created_at timestamptz not null default now(),
    updated_at timestamptz not null default now(),
    deleted_at timestamptz
);

-- Enable RLS on users
alter table users enable row level security;

-- Create trigger for updated_at
create trigger update_users_updated_at
    before update on users
    for each row
    execute function update_updated_at_column();

-- Organizations (for future team features)
create table organizations (
    id uuid primary key default gen_random_uuid(),
    name text not null,
    slug text not null unique,
    description text,
    settings jsonb default '{}',
    created_at timestamptz not null default now(),
    updated_at timestamptz not null default now(),
    deleted_at timestamptz
);

alter table organizations enable row level security;

-- Organization membership (for future)
create table organization_members (
    id uuid primary key default gen_random_uuid(),
    organization_id uuid not null references organizations(id) on delete cascade,
    user_id uuid not null references users(id) on delete cascade,
    role text not null default 'member' check (role in ('owner', 'admin', 'member')),
    joined_at timestamptz not null default now(),
    unique(organization_id, user_id)
);

alter table organization_members enable row level security;

-- Dumps (main content processing requests)
create table dumps (
    id uuid primary key default gen_random_uuid(),
    user_id uuid not null references users(id) on delete cascade,
    title text,
    source_type source_type not null,
    source_url text,
    source_content_hash text,
    source_metadata jsonb default '{}',
    status dump_status not null default 'pending',
    error_message text,
    priority int default 0,
    estimated_duration int, -- in seconds
    created_at timestamptz not null default now(),
    updated_at timestamptz not null default now(),
    deleted_at timestamptz,
    
    -- Constraints
    check (source_url is not null or source_content_hash is not null)
);

alter table dumps enable row level security;

-- Create indexes for dumps
create index idx_dumps_user_id on dumps(user_id);
create index idx_dumps_status on dumps(status);
create index idx_dumps_created_at on dumps(created_at desc);
create index idx_dumps_source_type on dumps(source_type);
create index idx_dumps_source_content_hash on dumps(source_content_hash) where source_content_hash is not null;
create index idx_dumps_user_status_created on dumps(user_id, status, created_at desc);

-- Processing jobs
create table processing_jobs (
    id uuid primary key default gen_random_uuid(),
    dump_id uuid not null unique references dumps(id) on delete cascade,
    job_type job_type not null,
    status job_status not null default 'queued',
    job_config jsonb not null default '{}',
    job_result jsonb,
    progress_percent int default 0 check (progress_percent >= 0 and progress_percent <= 100),
    error_message text,
    retry_count int default 0,
    max_retries int default 3,
    started_at timestamptz,
    completed_at timestamptz,
    created_at timestamptz not null default now(),
    updated_at timestamptz not null default now()
);

alter table processing_jobs enable row level security;

-- Create indexes for processing_jobs
create index idx_processing_jobs_dump_id on processing_jobs(dump_id);
create index idx_processing_jobs_status on processing_jobs(status);
create index idx_processing_jobs_created_at on processing_jobs(created_at);
create index idx_processing_jobs_job_type on processing_jobs(job_type);

-- Processed content results
create table dump_content (
    id uuid primary key default gen_random_uuid(),
    dump_id uuid not null unique references dumps(id) on delete cascade,
    title text,
    summary text,
    keywords text[] default '{}',
    extracted_text text,
    content_metadata jsonb default '{}',
    word_count int,
    reading_time int, -- in minutes
    storage_location_id uuid,
    created_at timestamptz not null default now(),
    updated_at timestamptz not null default now()
);

alter table dump_content enable row level security;

-- Create indexes for dump_content
create index idx_dump_content_dump_id on dump_content(dump_id);
create index idx_dump_content_keywords on dump_content using gin(keywords) where keywords is not null;
create index idx_dump_content_created_at on dump_content(created_at desc);

-- Storage locations
create table storage_locations (
    id uuid primary key default gen_random_uuid(),
    user_id uuid not null references users(id) on delete cascade,
    provider storage_provider not null,
    external_id text not null, -- Google Drive file ID, S3 key, etc.
    external_url text,
    metadata jsonb default '{}',
    created_at timestamptz not null default now(),
    updated_at timestamptz not null default now(),
    deleted_at timestamptz,
    
    unique(user_id, provider, external_id)
);

alter table storage_locations enable row level security;

-- Add foreign key constraint for dump_content.storage_location_id
alter table dump_content 
add constraint fk_dump_content_storage_location 
foreign key (storage_location_id) references storage_locations(id) on delete set null;

-- Tags for content categorization
create table tags (
    id uuid primary key default gen_random_uuid(),
    user_id uuid not null references users(id) on delete cascade,
    name text not null,
    color text default '#3B82F6',
    description text,
    created_at timestamptz not null default now(),
    updated_at timestamptz not null default now(),
    deleted_at timestamptz,
    
    unique(user_id, name)
);

alter table tags enable row level security;

-- Many-to-many relationship between dumps and tags
create table dump_tags (
    id uuid primary key default gen_random_uuid(),
    dump_id uuid not null references dumps(id) on delete cascade,
    tag_id uuid not null references tags(id) on delete cascade,
    created_at timestamptz not null default now(),
    
    unique(dump_id, tag_id)
);

alter table dump_tags enable row level security;

-- Collectors (hierarchical categorization system)
create table collectors (
    id uuid primary key default gen_random_uuid(),
    user_id uuid not null references users(id) on delete cascade,
    parent_id uuid references collectors(id) on delete cascade,
    name text not null,
    description text,
    type collector_type not null default 'collector',
    color text default '#3B82F6',
    icon text,
    metadata jsonb default '{}',
    sort_order int default 0,
    is_system boolean not null default false,
    is_active boolean not null default true,
    created_at timestamptz not null default now(),
    updated_at timestamptz not null default now(),
    deleted_at timestamptz,
    
    unique(user_id, name, parent_id)
);

alter table collectors enable row level security;

-- Hierarchical relationships between collectors
create table collector_membership (
    id uuid primary key default gen_random_uuid(),
    parent_id uuid not null references collectors(id) on delete cascade,
    child_id uuid not null references collectors(id) on delete cascade,
    relationship_type collector_relationship not null default 'parent_child',
    depth_level int not null default 0,
    sort_order int default 0,
    created_at timestamptz not null default now(),
    updated_at timestamptz not null default now(),
    
    unique(parent_id, child_id, relationship_type)
);

alter table collector_membership enable row level security;

-- Many-to-many relationship between dumps and collectors
create table dump_collectors (
    id uuid primary key default gen_random_uuid(),
    dump_id uuid not null references dumps(id) on delete cascade,
    collector_id uuid not null references collectors(id) on delete cascade,
    is_primary boolean not null default false,
    created_at timestamptz not null default now(),
    
    unique(dump_id, collector_id)
);

alter table dump_collectors enable row level security;

-- OAuth tokens for third-party services
create table oauth_tokens (
    id uuid primary key default gen_random_uuid(),
    user_id uuid not null references users(id) on delete cascade,
    provider text not null, -- 'google', 'apple', 'wechat'
    access_token text not null,
    refresh_token text,
    expires_at timestamptz,
    scope text,
    metadata jsonb default '{}',
    created_at timestamptz not null default now(),
    updated_at timestamptz not null default now(),
    
    unique(user_id, provider)
);

alter table oauth_tokens enable row level security;

-- User preferences and settings
create table user_preferences (
    id uuid primary key default gen_random_uuid(),
    user_id uuid not null unique references users(id) on delete cascade,
    ai_model_config jsonb default '{}',
    processing_preferences jsonb default '{}',
    notification_settings jsonb default '{}',
    ui_preferences jsonb default '{}',
    created_at timestamptz not null default now(),
    updated_at timestamptz not null default now()
);

alter table user_preferences enable row level security;

-- API keys for programmatic access
create table api_keys (
    id uuid primary key default gen_random_uuid(),
    user_id uuid not null references users(id) on delete cascade,
    name text not null,
    key_hash text not null unique, -- hashed API key
    last_used_at timestamptz,
    expires_at timestamptz,
    is_active boolean not null default true,
    permissions jsonb default '["read", "write"]',
    created_at timestamptz not null default now(),
    updated_at timestamptz not null default now(),
    deleted_at timestamptz
);

alter table api_keys enable row level security;

-- Webhook configurations
create table webhooks (
    id uuid primary key default gen_random_uuid(),
    user_id uuid not null references users(id) on delete cascade,
    url text not null,
    events text[] not null default '{}', -- ['dump.completed', 'dump.failed']
    secret text, -- for webhook signature verification
    is_active boolean not null default true,
    last_triggered_at timestamptz,
    failure_count int default 0,
    created_at timestamptz not null default now(),
    updated_at timestamptz not null default now(),
    deleted_at timestamptz
);

alter table webhooks enable row level security;

-- Processing logs for debugging
create table processing_logs (
    id uuid primary key default gen_random_uuid(),
    job_id uuid not null references processing_jobs(id) on delete cascade,
    level text not null default 'info' check (level in ('debug', 'info', 'warn', 'error')),
    message text not null,
    metadata jsonb default '{}',
    created_at timestamptz not null default now()
);

alter table processing_logs enable row level security;

-- Create indexes for processing_logs
create index idx_processing_logs_job_id on processing_logs(job_id);
create index idx_processing_logs_created_at on processing_logs(created_at);
create index idx_processing_logs_level on processing_logs(level);

-- Create indexes for collectors
create index idx_collectors_user_id on collectors(user_id);
create index idx_collectors_parent_id on collectors(parent_id) where parent_id is not null;
create index idx_collectors_type on collectors(type);
create index idx_collectors_created_at on collectors(created_at);
create index idx_collectors_user_parent_type on collectors(user_id, parent_id, type);
create index idx_collectors_active on collectors(is_active) where is_active = true;

-- Create indexes for collector_membership
create index idx_collector_membership_parent_id on collector_membership(parent_id);
create index idx_collector_membership_child_id on collector_membership(child_id);
create index idx_collector_membership_depth on collector_membership(depth_level);

-- Create indexes for dump_collectors
create index idx_dump_collectors_dump_id on dump_collectors(dump_id);
create index idx_dump_collectors_collector_id on dump_collectors(collector_id);
create index idx_dump_collectors_primary on dump_collectors(is_primary) where is_primary = true;

-- Create updated_at triggers
create trigger update_processing_jobs_updated_at
    before update on processing_jobs
    for each row
    execute function update_updated_at_column();

create trigger update_dump_content_updated_at
    before update on dump_content
    for each row
    execute function update_updated_at_column();

create trigger update_storage_locations_updated_at
    before update on storage_locations
    for each row
    execute function update_updated_at_column();

create trigger update_tags_updated_at
    before update on tags
    for each row
    execute function update_updated_at_column();

create trigger update_oauth_tokens_updated_at
    before update on oauth_tokens
    for each row
    execute function update_updated_at_column();

create trigger update_user_preferences_updated_at
    before update on user_preferences
    for each row
    execute function update_updated_at_column();

create trigger update_api_keys_updated_at
    before update on api_keys
    for each row
    execute function update_updated_at_column();

create trigger update_webhooks_updated_at
    before update on webhooks
    for each row
    execute function update_updated_at_column();

-- Create trigger for automatic collector assignment
create trigger assign_collectors_on_dump_content_insert
    after insert on dump_content
    for each row
    execute function assign_collectors_on_content_completion();
```

## 4. Row Level Security (RLS) Policies

```sql
-- Users table policies
create policy "Users can view own profile" on users
    for select using (auth.uid()::text = id::text);

create policy "Users can update own profile" on users
    for update using (auth.uid()::text = id::text);

-- Dumps table policies
create policy "Users can view own dumps" on dumps
    for select using (auth.uid()::text = user_id::text);

create policy "Users can create own dumps" on dumps
    for insert with check (auth.uid()::text = user_id::text);

create policy "Users can update own dumps" on dumps
    for update using (auth.uid()::text = user_id::text);

create policy "Users can delete own dumps" on dumps
    for delete using (auth.uid()::text = user_id::text);

-- Processing jobs table policies
create policy "Users can view own processing jobs" on processing_jobs
    for select using (
        exists (
            select 1 from dumps 
            where dumps.id = processing_jobs.dump_id 
            and dumps.user_id::text = auth.uid()::text
        )
    );

-- Dump content table policies
create policy "Users can view own dump content" on dump_content
    for select using (
        exists (
            select 1 from dumps 
            where dumps.id = dump_content.dump_id 
            and dumps.user_id::text = auth.uid()::text
        )
    );

-- Storage locations table policies
create policy "Users can view own storage locations" on storage_locations
    for select using (auth.uid()::text = user_id::text);

create policy "Users can create own storage locations" on storage_locations
    for insert with check (auth.uid()::text = user_id::text);

-- Tags table policies
create policy "Users can view own tags" on tags
    for select using (auth.uid()::text = user_id::text);

create policy "Users can create own tags" on tags
    for insert with check (auth.uid()::text = user_id::text);

create policy "Users can update own tags" on tags
    for update using (auth.uid()::text = user_id::text);

create policy "Users can delete own tags" on tags
    for delete using (auth.uid()::text = user_id::text);

-- OAuth tokens table policies
create policy "Users can view own oauth tokens" on oauth_tokens
    for select using (auth.uid()::text = user_id::text);

create policy "Users can create own oauth tokens" on oauth_tokens
    for insert with check (auth.uid()::text = user_id::text);

-- User preferences table policies
create policy "Users can view own preferences" on user_preferences
    for select using (auth.uid()::text = user_id::text);

create policy "Users can update own preferences" on user_preferences
    for update using (auth.uid()::text = user_id::text);

-- API keys table policies
create policy "Users can view own api keys" on api_keys
    for select using (auth.uid()::text = user_id::text);

create policy "Users can create own api keys" on api_keys
    for insert with check (auth.uid()::text = user_id::text);

create policy "Users can update own api keys" on api_keys
    for update using (auth.uid()::text = user_id::text);

create policy "Users can delete own api keys" on api_keys
    for delete using (auth.uid()::text = user_id::text);

-- Webhooks table policies
create policy "Users can view own webhooks" on webhooks
    for select using (auth.uid()::text = user_id::text);

create policy "Users can create own webhooks" on webhooks
    for insert with check (auth.uid()::text = user_id::text);

create policy "Users can update own webhooks" on webhooks
    for update using (auth.uid()::text = user_id::text);

create policy "Users can delete own webhooks" on webhooks
    for delete using (auth.uid()::text = user_id::text);

-- Collectors table policies
create policy "Users can view own collectors" on collectors
    for select using (auth.uid()::text = user_id::text);

create policy "Users can create own collectors" on collectors
    for insert with check (auth.uid()::text = user_id::text);

create policy "Users can update own collectors" on collectors
    for update using (auth.uid()::text = user_id::text);

create policy "Users can delete own collectors" on collectors
    for delete using (auth.uid()::text = user_id::text);

-- Collector membership table policies
create policy "Users can view own collector memberships" on collector_membership
    for select using (
        exists (
            select 1 from collectors 
            where collectors.id = collector_membership.parent_id 
            and collectors.user_id::text = auth.uid()::text
        )
    );

-- Dump collectors table policies
create policy "Users can view own dump collectors" on dump_collectors
    for select using (
        exists (
            select 1 from dumps 
            where dumps.id = dump_collectors.dump_id 
            and dumps.user_id::text = auth.uid()::text
        )
    );

create policy "Users can create own dump collectors" on dump_collectors
    for insert with check (
        exists (
            select 1 from dumps 
            where dumps.id = dump_collectors.dump_id 
            and dumps.user_id::text = auth.uid()::text
        )
    );

create policy "Users can update own dump collectors" on dump_collectors
    for update using (
        exists (
            select 1 from dumps 
            where dumps.id = dump_collectors.dump_id 
            and dumps.user_id::text = auth.uid()::text
        )
    );

create policy "Users can delete own dump collectors" on dump_collectors
    for delete using (
        exists (
            select 1 from dumps 
            where dumps.id = dump_collectors.dump_id 
            and dumps.user_id::text = auth.uid()::text
        )
    );
```

## 5. Seed Data Script

```sql
-- Create test user
insert into users (id, email, name, provider, provider_metadata) values
('00000000-0000-0000-0000-000000000001', 'test@example.com', 'Test User', 'google', '{"sub": "123456789", "email": "test@example.com", "name": "Test User"}');

-- Create second test user
insert into users (id, email, name, provider, provider_metadata) values
('00000000-0000-0000-0000-000000000002', 'alice@example.com', 'Alice Smith', 'google', '{"sub": "987654321", "email": "alice@example.com", "name": "Alice Smith"}');

-- Create user preferences
insert into user_preferences (user_id, ai_model_config, processing_preferences) values
('00000000-0000-0000-0000-000000000001', '{"model": "gpt-3.5-turbo", "max_tokens": 1000}', '{"auto_categorize": true, "extract_keywords": true}');

-- Create sample tags
insert into tags (id, user_id, name, color, description) values
('10000000-0000-0000-0000-000000000001', '00000000-0000-0000-0000-000000000001', 'Research', '#3B82F6', 'Research articles and papers'),
('10000000-0000-0000-0000-000000000002', '00000000-0000-0000-0000-000000000001', 'Tutorial', '#10B981', 'Tutorial content and guides'),
('10000000-0000-0000-0000-000000000003', '00000000-0000-0000-0000-000000000001', 'News', '#F59E0B', 'News articles and updates');

-- Create collector bins (top-level categories)
insert into collectors (id, user_id, name, type, description, color, sort_order, is_system) values
('90000000-0000-0000-0000-000000000001', '00000000-0000-0000-0000-000000000001', 'Life', 'bin', 'Personal life and activities', '#10B981', 1, true),
('90000000-0000-0000-0000-000000000002', '00000000-0000-0000-0000-000000000001', 'Career', 'bin', 'Professional and career-related content', '#3B82F6', 2, true),
('90000000-0000-0000-0000-000000000003', '00000000-0000-0000-0000-000000000001', 'Thoughts', 'bin', 'Personal thoughts and reflections', '#8B5CF6', 3, true),
('90000000-0000-0000-0000-000000000004', '00000000-0000-0000-0000-000000000001', 'Projects', 'bin', 'Project-related content and resources', '#F59E0B', 4, true);

-- Create collector sub-categories
insert into collectors (id, user_id, parent_id, name, type, description, color, sort_order) values
('90000000-0000-0000-0000-000000000005', '00000000-0000-0000-0000-000000000001', 'AI & Coding', 'collector', 'AI and programming related content', '#EF4444', 1),
('90000000-0000-0000-0000-000000000006', '00000000-0000-0000-0000-000000000001', 'Machine Learning', 'collector', 'ML algorithms and research', '#F97316', 2),
('90000000-0000-0000-0000-000000000007', '00000000-0000-0000-0000-000000000001', 'Web Development', 'collector', 'Frontend and backend development', '#06B6D4', 3),
('90000000-0000-0000-0000-000000000008', '00000000-0000-0000-0000-000000000001', 'System Design', 'collector', 'Architecture and system design', '#84CC16', 4);

-- Create collector hierarchy relationships
insert into collector_membership (parent_id, child_id, relationship_type, depth_level, sort_order) values
('90000000-0000-0000-0000-000000000002', '90000000-0000-0000-0000-000000000005', 'parent_child', 1, 1),
('90000000-0000-0000-0000-000000000002', '90000000-0000-0000-0000-000000000006', 'parent_child', 1, 2),
('90000000-0000-0000-0000-000000000002', '90000000-0000-0000-0000-000000000007', 'parent_child', 1, 3),
('90000000-0000-0000-0000-000000000002', '90000000-0000-0000-0000-000000000008', 'parent_child', 1, 4);

-- Create sample dumps
insert into dumps (id, user_id, title, source_type, source_url, source_metadata, status, priority) values
('20000000-0000-0000-0000-000000000001', '00000000-0000-0000-0000-000000000001', 'Introduction to AI', 'url', 'https://example.com/ai-intro', '{"domain": "example.com", "content_type": "article"}', 'completed', 1),
('20000000-0000-0000-0000-000000000002', '00000000-0000-0000-0000-000000000001', 'Machine Learning Basics', 'pdf', null, '{"filename": "ml-basics.pdf", "size": 2048576}', 'processing', 2),
('20000000-0000-0000-0000-000000000003', '00000000-0000-0000-0000-000000000001', 'Team Meeting Notes', 'audio', null, '{"filename": "meeting.mp3", "duration": 1800}', 'pending', 0);

-- Create processing jobs
insert into processing_jobs (id, dump_id, job_type, status, job_config, progress_percent, started_at) values
('30000000-0000-0000-0000-000000000001', '20000000-0000-0000-0000-000000000001', 'scraping', 'completed', '{"url": "https://example.com/ai-intro"}', 100, now() - interval '5 minutes'),
('30000000-0000-0000-0000-000000000002', '20000000-0000-0000-0000-000000000002', 'ai_processing', 'processing', '{"model": "gpt-3.5-turbo", "max_tokens": 1000}', 60, now() - interval '2 minutes'),
('30000000-0000-0000-0000-000000000003', '20000000-0000-0000-0000-000000000003', 'scraping', 'queued', '{"audio_file": "meeting.mp3"}', 0, null);

-- Create dump content
insert into dump_content (id, dump_id, title, summary, keywords, extracted_text, word_count, reading_time) values
('40000000-0000-0000-0000-000000000001', '20000000-0000-0000-0000-000000000001', 'Introduction to AI', 'This article provides a comprehensive introduction to artificial intelligence, covering fundamental concepts and applications.', '{AI, "Machine Learning", "Introduction"}', 'Artificial Intelligence (AI) is a rapidly growing field that focuses on creating intelligent machines...', 1500, 7);

-- Create storage locations
insert into storage_locations (id, user_id, provider, external_id, external_url, metadata) values
('50000000-0000-0000-0000-000000000001', '00000000-0000-0000-0000-000000000001', 'google_drive', '1ABC2DEF3GHI4JKL5MNO', 'https://drive.google.com/file/d/1ABC2DEF3GHI4JKL5MNO/view', '{"mime_type": "application/pdf", "size": 2048576}');

-- Create dump-tags relationships
insert into dump_tags (dump_id, tag_id) values
('20000000-0000-0000-0000-000000000001', '10000000-0000-0000-0000-000000000001'),
('20000000-0000-0000-0000-000000000001', '10000000-0000-0000-0000-000000000002');

-- Create dump-collector relationships (demonstrating hierarchical categorization)
insert into dump_collectors (dump_id, collector_id, is_primary) values
('20000000-0000-0000-0000-000000000001', '90000000-0000-0000-0000-000000000005', true),  -- AI Intro -> AI & Coding collector
('20000000-0000-0000-0000-000000000002', '90000000-0000-0000-0000-000000000006', true),  -- ML Basics -> Machine Learning collector
('20000000-0000-0000-0000-000000000001', '90000000-0000-0000-0000-000000000001', false); -- AI Intro also in Life bin (cross-categorization)

-- Create OAuth tokens
insert into oauth_tokens (id, user_id, provider, access_token, expires_at, scope) values
('60000000-0000-0000-0000-000000000001', '00000000-0000-0000-0000-000000000001', 'google', 'ya29.a0AfH6SMBEXAMPLE', now() + interval '1 hour', 'profile email drive.file');

-- Create API key
insert into api_keys (id, user_id, name, key_hash, permissions) values
('70000000-0000-0000-0000-000000000001', '00000000-0000-0000-0000-000000000001', 'Development Key', crypt('sk-dumpster-test-key-123', gen_salt('bf')), '["read", "write"]');

-- Create webhook
insert into webhooks (id, user_id, url, events, secret) values
('80000000-0000-0000-0000-000000000001', '00000000-0000-0000-0000-000000000001', 'https://webhook.example.com/dumpster', '{dump.completed, dump.failed}', 'whsec_123456789');
```

## 6. Example Queries

### Query 1: Create and Process a New Dump with Auto-Categorization
```sql
-- Create a new dump (URL)
insert into dumps (
    user_id, source_type, source_url, title, status
) values (
    '00000000-0000-0000-0000-000000000001',
    'url',
    'https://example.com/article',
    'Interesting Article About AI',
    'pending'
)
returning *;

-- Simulate processing completion with automatic collector assignment
update dumps set 
    status = 'completed',
    source_metadata = '{"domain": "example.com", "content_type": "article"}'
where id = 'new-dump-id';

-- Auto-assign to collectors based on content analysis
insert into dump_collectors (dump_id, collector_id, is_primary)
select 
    'new-dump-id',
    c.id,
    true
from collectors c
where c.user_id = '00000000-0000-0000-0000-000000000001'
and c.name = 'AI & Coding'
and c.type = 'collector';
```

### Query 2: Retrieve Dumps by Collector Hierarchy
```sql
-- Get all dumps in a specific collector (AI & Coding)
with recursive collector_hierarchy as (
    -- Base case: specific collector
    select id, name, type, parent_id
    from collectors
    where user_id = '00000000-0000-0000-0000-000000000001'
    and name = 'AI & Coding'
    
    union all
    
    -- Recursive case: include child collectors
    select c.id, c.name, c.type, c.parent_id
    from collectors c
    join collector_hierarchy ch on c.parent_id = ch.id
)
select 
    d.*,
    c.name as collector_name,
    dc.is_primary
from dumps d
join dump_collectors dc on d.id = dc.dump_id
join collector_hierarchy c on dc.collector_id = c.id
where d.user_id = '00000000-0000-0000-0000-000000000001'
and d.status = 'completed'
and d.deleted_at is null
order by d.created_at desc
limit 20;

-- Get all dumps in a bin (Career) including all sub-collectors
with recursive bin_hierarchy as (
    select id, name, type, parent_id
    from collectors
    where user_id = '00000000-0000-0000-0000-000000000001'
    and name = 'Career' and type = 'bin'
    
    union all
    
    select c.id, c.name, c.type, c.parent_id
    from collectors c
    join bin_hierarchy bh on c.parent_id = bh.id
)
select 
    d.*,
    c.name as collector_name,
    c.type as collector_type,
    dc.is_primary
from dumps d
join dump_collectors dc on d.id = dc.dump_id
join bin_hierarchy c on dc.collector_id = c.id
where d.user_id = '00000000-0000-0000-0000-000000000001'
and d.status = 'completed'
and d.deleted_at is null
order by c.type, c.name, d.created_at desc;
```

### Query 3: Search Within Specific Collectors
```sql
-- Search within Career bin collectors only
with career_collectors as (
    with recursive hierarchy as (
        select id from collectors
        where user_id = '00000000-0000-0000-0000-000000000001'
        and name = 'Career' and type = 'bin'
        
        union all
        
        select c.id from collectors c
        join hierarchy h on c.parent_id = h.id
    )
    select id from hierarchy
)
select 
    d.*,
    c.name as collector_name,
    dc.summary
from dumps d
join dump_collectors dc on d.id = dc.dump_id
join career_collectors cc on dc.collector_id = cc.id
join collectors c on dc.collector_id = c.id
join dump_content dc_content on d.id = dc_content.dump_id
where d.user_id = '00000000-0000-0000-0000-000000000001'
and d.status = 'completed'
and d.deleted_at is null
and (
    d.title ilike '%development workflow%'
    or dc_content.summary ilike '%development workflow%'
    or dc_content.keywords @> array['development']
)
order by d.created_at desc
limit 20;
```

### Query 4: Collector Management and Organization
```sql
-- Get collector statistics
select 
    c.name,
    c.type,
    c.parent_id,
    count(dc.dump_id) as dump_count,
    count(case when dc.is_primary = true then 1 end) as primary_dumps
from collectors c
left join dump_collectors dc on c.id = dc.collector_id
where c.user_id = '00000000-0000-0000-0000-000000000001'
group by c.id, c.name, c.type, c.parent_id
order by c.type, c.name;

-- Create a new collector under a bin
insert into collectors (
    user_id, parent_id, name, type, description, color, sort_order
) values (
    '00000000-0000-0000-0000-000000000001',
    (select id from collectors where user_id = '00000000-0000-0000-0000-000000000001' and name = 'Career'),
    'React Native',
    'collector',
    'Mobile development with React Native',
    '#61DAFB',
    5
)
returning *;

-- Manually assign a dump to multiple collectors
insert into dump_collectors (dump_id, collector_id, is_primary)
values 
    ('20000000-0000-0000-0000-000000000001', (select id from collectors where name = 'AI & Coding'), true),
    ('20000000-0000-0000-0000-000000000001', (select id from collectors where name = 'Research'), false);
```

### Query 5: Advanced Collector Analytics
```sql
-- Collector usage over time
select 
    date_trunc('month', d.created_at) as month,
    c.name as collector_name,
    c.type as collector_type,
    count(*) as dumps_added,
    avg(dc_content.word_count)::int as avg_word_count
from dumps d
join dump_collectors dc on d.id = dc.dump_id
join collectors c on dc.collector_id = c.id
join dump_content dc_content on d.id = dc_content.dump_id
where d.user_id = '00000000-0000-0000-0000-000000000001'
and d.status = 'completed'
and d.created_at >= '2024-01-01'
group by date_trunc('month', d.created_at), c.id, c.name, c.type
order by month desc, dumps_added desc;

-- Most active collectors (by content volume)
select 
    c.name,
    c.type,
    count(dc.dump_id) as dump_count,
    sum(coalesce(dc_content.word_count, 0)) as total_words,
    avg(coalesce(dc_content.reading_time, 0))::int as avg_read_time,
    max(d.created_at) as latest_activity
from collectors c
left join dump_collectors dc on c.id = dc.collector_id
left join dumps d on dc.dump_id = d.id
left join dump_content dc_content on d.id = dc_content.dump_id
where c.user_id = '00000000-0000-0000-0000-000000000001'
and (d.status = 'completed' or d.id is null)
group by c.id, c.name, c.type
order by total_words desc nulls last
limit 10;

-- Collector overlap analysis (dumps in multiple collectors)
select 
    c1.name as collector_1,
    c2.name as collector_2,
    count(*) as shared_dumps
from dump_collectors dc1
join dump_collectors dc2 on dc1.dump_id = dc2.dump_id and dc1.collector_id < dc2.collector_id
join collectors c1 on dc1.collector_id = c1.id
join collectors c2 on dc2.collector_id = c2.id
where c1.user_id = '00000000-0000-0000-0000-000000000001'
and c2.user_id = '00000000-0000-0000-0000-000000000001'
group by c1.name, c2.name
having count(*) > 1
order by shared_dumps desc;
```

## 7. Open Questions + Risky Assumptions

### Open Questions
1. **Content deduplication**: Should we implement automatic content deduplication based on source_content_hash?
2. **Processing retry strategy**: What should be the maximum retry count and backoff strategy for failed jobs?
3. **Storage limits**: Should we implement user storage quotas and how to manage them?
4. **Data retention**: How long should we keep processing logs and deleted data?
5. **Performance monitoring**: What metrics should we track for processing performance?
6. **Multi-tenancy**: Should we support organization-level data isolation in the future?
7. **Export functionality**: Should users be able to export their data and how?

### Risky Assumptions
1. **Supabase RLS**: Assumes RLS policies are sufficient for data security without additional application-layer checks
2. **Processing reliability**: Assumes external services (scraping, AI) will be available and reliable
3. **Storage capacity**: Assumes Google Drive has sufficient storage for all user content
4. **User volume**: Assumes the schema can handle the expected user load without performance issues
5. **Content types**: Assumes all content types (URL, PDF, audio, text) can be processed with the same pipeline
6. **Token security**: Assumes OAuth tokens can be stored securely in the database
7. **Indexing strategy**: Assumes the chosen indexes will provide adequate query performance

### Migration Considerations
1. **Schema evolution**: The schema should support adding new features without breaking existing functionality
2. **Data migration**: Should have strategies for migrating data when schema changes are needed
3. **Backward compatibility**: API changes should maintain backward compatibility where possible
4. **Performance testing**: Should test the schema with realistic data volumes before production
5. **Backup strategy**: Should implement regular database backups and disaster recovery procedures