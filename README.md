# The Dumpster App

A cross-platform content ingestion system that automatically extracts, processes, and organizes web content into your Google Drive using AI-powered summarization.

## 🚀 Features

### Multi-Platform Support
- **Web App** - Full-featured React application
- **iOS App** - Native React Native app
- **Android App** - Native React Native app  
- **Chrome Extension** - One-click content saving
- **REST API** - Direct integration for power users

### Core Functionality
- **Universal URL Processing** - Works with any website
- **AI-Powered Summarization** - Bring your own LLM
- **Smart Organization** - Auto-categorized Google Drive storage
- **Real-time Updates** - Live status across all platforms
- **Offline Support** - Sync when reconnected

## 🏗️ Architecture

### Tech Stack
- **Backend**: Node.js/TypeScript with REST API
- **Database**: Supabase (PostgreSQL + Realtime + Storage)
- **Scraping**: ScrapingBee API + Browserless.io fallback
- **AI**: BYO-LLM compatible with any OpenAI endpoint
- **Storage**: Google Drive + Supabase Storage
- **Frontend**: React + React Native + Chrome Extension
- **Deployment**: Vercel (web) + Expo (mobile) + Chrome Web Store

### Project Structure
```
dumpster/
├── packages/shared/          # 80% shared business logic
├── apps/web/                # Next.js web app
├── apps/mobile/             # React Native (Expo)
├── apps/extension/          # Chrome Extension
├── apps/api/                # Node.js API
└── supabase/                # Database & Edge Functions
```

## 🚦 Quick Start

### Prerequisites
- Node.js 18+
- Supabase CLI
- Redis (local or cloud)
- Google Cloud credentials
- ScrapingBee/Browserless API key

### 1. Clone & Install
```bash
git clone <repo-url>
cd dumpster
npm install
```

### 2. Environment Setup
```bash
# Copy environment template
cp .env.example .env.local

# Fill in your credentials:
# SUPABASE_URL=your_supabase_url
# SUPABASE_ANON_KEY=your_supabase_key
# GOOGLE_CLIENT_ID=your_google_client_id
# GOOGLE_CLIENT_SECRET=your_google_client_secret
# SCRAPINGBEE_API_KEY=your_scrapingbee_key
# AI_API_KEY=your_llm_key
```

### 3. Start Development
```bash
# Start all services
npm run dev

# Or start specific platforms:
npm run dev:web      # Next.js web app
npm run dev:mobile   # React Native
npm run dev:api      # Node.js API
npm run dev:ext      # Chrome Extension
```

### 4. Database Setup
```bash
# Start Supabase locally
npm run db:start

# Apply migrations
npm run db:reset

# Generate TypeScript types
npm run db:types
```

## 📱 Platform Usage

### Web App
- Navigate to `http://localhost:3000`
- Drag-drop URLs or use the URL input
- Real-time job status updates

### Mobile App (Expo)
```bash
cd apps/mobile
npm start
# Scan QR code with Expo Go app
```

### Chrome Extension
```bash
# Load unpacked extension
# Go to chrome://extensions/
# Enable Developer mode
# Load apps/extension/build/
```

### API Usage
```bash
# Submit URL
curl -X POST http://localhost:3001/api/v1/jobs \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com/article"}'

# Get job status
curl http://localhost:3001/api/v1/jobs/{job-id}
```

## 🔄 Development Workflow

### Adding Features
All new features should be added to `/packages/shared/` first, then platform-specific implementations as needed:

```typescript
// packages/shared/src/services/scraper.ts
export class ContentScraper {
  async scrapeUrl(url: string): Promise<ScrapedContent> {
    // Shared scraping logic
  }
}

// Used in web, mobile, and extension
```

### Testing
```bash
# Run all tests
npm test

# Test specific platform
npm run test:web
npm run test:mobile
npm run test:shared
```

### Building
```bash
# Build all platforms
npm run build

# Build specific platform
npm run build:web
npm run build:mobile
npm run build:extension
```

## 🚀 Deployment

### Web (Vercel)
```bash
npm run deploy:web
# Deploys to Vercel with automatic CI/CD
```

### Mobile (Expo)
```bash
cd apps/mobile
npm run deploy:ios    # Build for iOS
npm run deploy:android # Build for Android
```

### Chrome Extension
```bash
npm run build:extension
# Upload build to Chrome Web Store
```

## 🔧 Configuration

### Environment Variables
| Variable | Description | Required |
|----------|-------------|----------|
| `SUPABASE_URL` | Supabase project URL | ✅ |
| `SUPABASE_ANON_KEY` | Supabase anon key | ✅ |
| `GOOGLE_CLIENT_ID` | Google OAuth client ID | ✅ |
| `GOOGLE_CLIENT_SECRET` | Google OAuth client secret | ✅ |
| `SCRAPINGBEE_API_KEY` | ScrapingBee API key | ✅ |
| `BROWSERLESS_API_KEY` | Browserless.io API key (fallback) | ❌ |
| `AI_API_KEY` | Your LLM provider API key | ✅ |
| `AI_BASE_URL` | LLM base URL (for local LLMs) | ❌ |
| `REDIS_URL` | Redis connection string | ✅ |

### BYO-LLM Setup
Supports any OpenAI-compatible endpoint:

```bash
# OpenAI
AI_API_KEY=sk-your-openai-key
AI_BASE_URL=https://api.openai.com/v1

# Local LLM (Ollama)
AI_API_KEY=ollama
AI_BASE_URL=http://localhost:11434/v1

# Anthropic
AI_API_KEY=your-anthropic-key
AI_BASE_URL=https://api.anthropic.com
```

## 📊 Monitoring

### Development
- **Supabase Dashboard**: Database and Edge Functions
- **Vercel Dashboard**: Web app analytics
- **Expo Dashboard**: Mobile app insights

### Production
- **Sentry**: Error tracking across all platforms
- **Supabase Logs**: Database queries and performance
- **Redis Monitoring**: Queue health and processing times

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit changes: `git commit -m 'Add amazing feature'`
4. Push to branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

- **Issues**: [GitHub Issues](https://github.com/your-org/dumpster/issues)
- **Discussions**: [GitHub Discussions](https://github.com/your-org/dumpster/discussions)
- **Discord**: [Community Discord](https://discord.gg/dumpster)

## 🔮 Roadmap

- [ ] Firefox extension support
- [ ] Safari extension support
- [ ] Desktop apps (macOS/Windows/Linux)
- [ ] Advanced content categorization
- [ ] Team collaboration features
- [ ] Advanced search across saved content
- [ ] Plugin system for custom processors