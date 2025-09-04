# The Dumpster App - CLAUDE.md

## Project Overview
A BYOS (Bring Your Own Service) application for universal web content ingestion, processing, and organization into Google Drive using AI-powered summarization and categorization.

## Core Architecture

### Tech Stack (Multi-Platform Unified)
- **API Layer**: Node.js/TypeScript REST API + Supabase Realtime
- **Database**: Supabase (PostgreSQL + Realtime + Storage + Edge Functions)
- **Web Scraping**: ScrapingBee API (cloud-based) + Browserless.io fallback
- **Task Queue**: Supabase Edge Functions + Redis for processing
- **AI Processing**: BYO-LLM with unified REST API adapter
- **Storage**: Google Drive API + Supabase Storage for temp files
- **Cross-Platform**: React + React Native + Chrome Extension (shared components)
- **Shared Core**: TypeScript monorepo with 80% shared business logic
- **Real-time**: Supabase Realtime for all platforms
- **Frontend**: Next.js (web) + React Native (mobile) + Chrome Extension

### Key Components
1. **URL Ingestion API** - Accept any web URL
2. **Content Extractor** - Universal web scraper with fallback strategies
3. **AI Processor** - Summarization and keyword extraction
4. **Google Drive Integration** - File creation and organization
5. **Configuration Management** - Environment-based setup

## Development Workflow

### Quick Start Commands
```bash
# Install dependencies
npm install

# Start development servers
npm run dev        # Concurrent frontend + backend
npm run dev:api    # Backend only (port 3001)
npm run dev:web    # Frontend only (port 3000)

# Database setup
npm run db:reset   # Reset Supabase local
npm run db:types   # Generate TypeScript types from Supabase

# Run tests
npm run test
npm run test:e2e

# Linting
npm run lint
npm run type-check
```

### Environment Variables Required
```bash
# Supabase
SUPABASE_URL=your_supabase_project_url
SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_key

# Google Drive
GOOGLE_CLIENT_ID=your_client_id
GOOGLE_CLIENT_SECRET=your_client_secret
GOOGLE_REFRESH_TOKEN=your_refresh_token

# BYO-LLM Configuration
AI_API_KEY=your_ai_service_key
AI_BASE_URL=https://api.openai.com/v1  # or local LLM endpoint
AI_MODEL=gpt-3.5-turbo  # or local model name

# Redis (for task queue)
REDIS_URL=redis://localhost:6379

# Application Settings
OUTPUT_FOLDER=Dumpster-Content
MAX_FILE_SIZE=10MB
PROCESSING_TIMEOUT=300
```

## Project Structure (Multi-Platform Monorepo)
```
dumpster/
├── packages/
│   ├── shared/                   # 100% shared business logic
│   │   ├── src/
│   │   │   ├── types/
│   │   │   │   ├── api.ts        # API types
│   │   │   │   ├── models.ts     # Data models
│   │   │   │   └── scraping.ts   # Scraping types
│   │   │   ├── services/
│   │   │   │   ├── api.ts        # Shared API client
│   │   │   │   ├── storage.ts    # Storage abstraction
│   │   │   │   └── ai.ts         # AI service adapter
│   │   │   └── utils/
│   │   │       ├── validation.ts
│   │   │       └── formatting.ts
│   │   └── package.json
│   ├── api/                      # Node.js API
│   │   ├── src/
│   │   │   ├── index.ts          # Express server
│   │   │   ├── graphql/          # GraphQL schema
│   │   │   ├── rest/             # REST endpoints
│   │   │   └── webhooks/         # Webhook handlers
│   │   └── package.json
│   ├── mobile/                   # React Native (Expo)
│   │   ├── src/
│   │   │   ├── App.tsx
│   │   │   ├── screens/
│   │   │   └── hooks/
│   │   └── package.json
│   ├── web/                      # React web app
│   │   ├── src/
│   │   │   ├── App.tsx
│   │   │   ├── components/
│   │   │   └── pages/
│   │   └── package.json
│   └── extension/                # Chrome Extension
│       ├── src/
│       │   ├── background.ts
│       │   ├── content.ts
│       │   └── popup/
│       └── manifest.json
├── supabase/                     # Supabase config
│   ├── migrations/
│   ├── functions/                # Edge Functions
│   └── config.toml
├── apps/
│   └── api/                      # Deployable API
└── tooling/
    ├── typescript/               # Shared TS config
    └── eslint/                   # Shared linting
```

## Processing Pipeline (Unified Across Platforms)

### 1. URL Submission (All Platforms)
- **REST API**: POST /api/v1/jobs
- **Web Extension**: Context menu + popup submission
- **Mobile**: Share sheet integration
- **Realtime**: Supabase Realtime subscription for updates

### 2. Cloud-Based Content Extraction
- **Primary**: ScrapingBee API (handles JS, anti-bot, rate limiting)
- **Fallback**: Browserless.io for complex sites
- **Edge Functions**: Supabase Edge Functions for lightweight processing

### 3. Processing Pipeline
- **Queue**: Supabase Edge Functions + Redis
- **AI**: BYO-LLM with REST API adapter
- **Real-time**: Supabase Realtime updates to all platforms

### 4. Multi-Platform Storage Strategy
- **Primary**: Google Drive organized content
- **Cache**: Supabase Storage for temporary files
- **Sync**: Real-time sync across all client platforms
- **Offline**: Local storage with sync when online

## Database Schema (Supabase - Multi-Platform)
```sql
-- Users table (for multi-platform auth)
CREATE TABLE users (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  email TEXT UNIQUE,
  google_drive_token JSONB,
  ai_provider_config JSONB,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Jobs table for processing queue
CREATE TABLE jobs (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES users(id),
  url TEXT NOT NULL,
  source_platform TEXT CHECK (source_platform IN ('web', 'mobile', 'extension', 'api')),
  status TEXT CHECK (status IN ('pending', 'processing', 'completed', 'failed')),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  result JSONB,
  error TEXT,
  metadata JSONB
);

-- Content table for processed results
CREATE TABLE content (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  job_id UUID REFERENCES jobs(id),
  title TEXT,
  summary TEXT,
  keywords TEXT[],
  original_url TEXT,
  google_drive_file_id TEXT,
  file_url TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Platform-specific metadata
CREATE TABLE user_preferences (
  user_id UUID REFERENCES users(id),
  platform TEXT,
  preferences JSONB,
  PRIMARY KEY (user_id, platform)
);
```

## Testing Strategy
- Unit tests for each component
- Integration tests for full pipeline
- Mock Google Drive API for CI/CD
- Test with various content types:
  - News articles
  - Blog posts
  - Academic papers
  - Social media posts

## Deployment Options

### Development (No Docker)
```bash
# Install dependencies
npm install

# Start services
npm run dev        # Frontend + Backend + Redis
npm run db:start   # Start Supabase local
npm run redis      # Start Redis server

# Production build
npm run build
npm run start
```

### Production Considerations
- Node.js process with PM2
- Redis server (local or cloud)
- Supabase project (cloud-hosted)
- Environment variable management
- Process monitoring with PM2

## Configuration Priority
1. Environment variables
2. .env file
3. Default values in config.py

## Monitoring & Logging
- Structured JSON logging
- Processing success/failure metrics
- API endpoint health checks
- Resource usage monitoring

## Future Enhancement Hooks
- Plugin system for custom scrapers
- Webhook notifications
- Batch processing API
- Advanced categorization rules
- Content deduplication

## Security Considerations
- No credential storage in app
- Rate limiting on API endpoints
- Input validation for URLs
- Secure header configuration
- Docker security best practices

## Multi-Platform Strategy Benefits

### Write Once, Run Everywhere
- **100% shared business logic** across all platforms
- **Unified API client** for all platforms
- **Shared type definitions** prevent platform-specific bugs
- **Expo/React Native** for iOS/Android with web compatibility
- **Chrome Extension** shares same API client as mobile/web

### Platform-Specific Optimizations
- **Web**: Full-featured React app
- **Mobile**: Native performance with React Native
- **Extension**: Context menu + popup with minimal bundle
- **API**: Direct integration for power users
- **Real-time**: Instant sync across all platforms

## Development Questions for Multi-Platform

### Core Architecture
> **Cross-Platform Framework**: Expo (React Native + Web) or separate React Native + React Web?

> **Web Scraping Service**: ScrapingBee API (paid but reliable) or Browserless.io (self-hosted)?

> **Authentication**: Supabase Auth for all platforms or platform-specific (Google OAuth, Apple Sign-In)?

### Platform-Specific
> **Mobile Features**: Share sheet integration, push notifications, offline sync priority?

> **Extension Features**: Context menu, popup UI, keyboard shortcuts, background processing?

> **Web Features**: PWA capabilities, desktop notifications, file drag-drop?

### Technical Decisions
> **State Management**: Zustand (lightweight) or Redux Toolkit for shared state?

> **UI Framework**: Tamagui (cross-platform) or React Native Elements + Tailwind?

> **Real-time Strategy**: Supabase Realtime or custom WebSocket solution?

> **Offline Strategy**: React Query + local storage or custom sync engine?

### Development Workflow
> **Monorepo Tool**: Turborepo (recommended) for multi-platform management

> **Deployment**: Vercel for web, Expo for mobile, Chrome Web Store for extension

> **Testing Strategy**: Jest for shared logic + React Testing Library for UI