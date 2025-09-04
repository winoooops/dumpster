# Dumpster API v1 - Pre-API Definition Document

## Table of Contents
1. [Executive Summary](#1-executive-summary)
2. [Personas & Top User Stories](#2-personas--top-user-stories)
3. [Domain & Resource Model](#3-domain--resource-model)
4. [Endpoint Inventory](#4-endpoint-inventory)
5. [Request/Response Schemas](#5-requestresponse-schemas)
6. [Error Model & Reliability](#6-error-model--reliability)
7. [AuthN/Z & Multi-Tenancy](#7-authnz--multi-tenancy)
8. [Events & Webhooks](#8-events--webhooks)
9. [Conventions & Compatibility](#9-conventions--compatibility)
10. [Performance & Quotas](#10-performance--quotas)
11. [Observability](#11-observability)
12. [Testing, Mocking, and DX](#12-testing-mocking-and-dx)
13. [SDK Guidance](#13-sdk-guidance)
14. [Security & Compliance](#14-security--compliance)
15. [Roadmap & Out-of-Scope](#15-roadmap--out-of-scope)
16. [Assumptions & Open Questions](#16-assumptions--open-questions)

---

## 1. Executive Summary

The Dumpster API provides a universal content ingestion and processing service that accepts URLs, PDFs, audio recordings, and plaintext content. It processes this content using AI-powered summarization and categorization, then stores the results in the user's Google Drive.

**Problem Solved**: Automates the chaotic process of capturing, processing, and organizing web content across multiple input types.

**Intentionally Out of Scope**:
- User authentication (delegated to Supabase Auth)
- File storage (delegated to Google Drive)
- AI model hosting (BYO-LLM model)
- Real-time content editing
- Collaborative features

**Success Metrics for v1**:
- 95% success rate for URL processing
- < 30 second average processing time
- 99% API availability
- < 1% error rate for valid inputs

---

## 2. Personas & Top User Stories

### Personas
- **Content Consumer**: Researchers, students, professionals who collect content
- **Developer**: Users integrating with other tools via API
- **Power User**: Advanced users with high-volume processing needs

### User Stories
1. As a Content Consumer, I want to submit URLs so that I can save articles for later reading
2. As a Content Consumer, I want to upload PDFs so that I can process documents without internet access
3. As a Content Consumer, I want to record audio notes so that I can capture thoughts on the go
4. As a Content Consumer, I want to paste plaintext so that I can save quick notes and ideas
5. As a Developer, I want to track processing status so that I can integrate with my workflow
6. As a Developer, I want to retrieve processed content so that I can build custom tools
7. As a Power User, I want to batch process content so that I can handle large volumes efficiently
8. As a Power User, I want to organize content with tags so that I can find items later
9. As a Content Consumer, I want to see processing history so that I can track what I've saved
10. As a Developer, I want webhooks so that I can automate workflows

---

## 3. Domain & Resource Model

### Core Resources
- **Dumpie**: Universal unique content processing job (UUID-based)
- **Job**: Processing task with status tracking
- **Content**: Processed result with summary and metadata
- **User**: Account with preferences and permissions
- **ProcessingResult**: AI-generated content and categorization

### Relationships
```
User 1--* Dumpie (owns)
Dumpie 1--1 Job (creates)
Job 1--1 Content (produces)
Job 1--1 ProcessingResult (contains)
```

### Resource Descriptions
- **Dumpie**: Unique identifier for each content processing request, scoped to user
- **Job**: Tracks processing state (pending, processing, completed, failed)
- **Content**: Final processed content with metadata and storage location
- **User**: Account settings, preferences, and external service connections
- **ProcessingResult**: AI-generated summary, keywords, and categorization data

---

## 4. Endpoint Inventory

| Verb | Path | Purpose | Auth Scope/Role | Idempotency | Pagination | Filters/Sort | Notes |
|------|------|---------|----------------|-------------|------------|--------------|-------|
| POST | `/api/v1/dumpies` | Create new dumpie from any input type | `dumpie:write` | Yes (via idempotency key) | No | No | Accepts URL, PDF, audio, or plaintext |
| GET | `/api/v1/dumpies` | List user's dumpies | `dumpie:read` | No | Yes (cursor) | status, created_at, type | Supports filtering and sorting |
| GET | `/api/v1/dumpies/{id}` | Get specific dumpie | `dumpie:read` | No | No | No | Includes full processing status |
| GET | `/api/v1/dumpies/{id}/content` | Get processed content | `dumpie:read` | No | No | No | Returns AI-processed result |
| DELETE | `/api/v1/dumpies/{id}` | Delete dumpie and content | `dumpie:write` | No | No | No | Also removes from Google Drive |
| POST | `/api/v1/dumpies/batch` | Create multiple dumpies | `dumpie:write` | Yes | No | No | Bulk processing support |
| GET | `/api/v1/jobs` | List processing jobs | `job:read` | No | Yes (cursor) | status, created_at | System-wide visibility |
| GET | `/api/v1/jobs/{id}` | Get job status | `job:read` | No | No | No | Real-time processing updates |

### Pagination Pattern
- **Cursor-based**: `?cursor=uuid&limit=50`
- **Response includes**: `next_cursor`, `has_more`
- **Max limit**: 100 items per page

### Filtering Syntax
- **Status filter**: `?status=pending,processing`
- **Date range**: `?created_after=2024-01-01T00:00:00Z`
- **Type filter**: `?type=url,pdf`
- **Sorting**: `?sort=-created_at` (descending), `?sort=created_at` (ascending)

---

## 5. Request/Response Schemas

### Create Dumpie (POST /api/v1/dumpies)

#### Request Body (URL input)
```json
{
  "type": "url",
  "content": "https://example.com/article",
  "metadata": {
    "title": "Optional custom title",
    "tags": ["research", "article"]
  }
}
```

#### Request Body (PDF upload)
```json
{
  "type": "pdf",
  "content": "base64-encoded-pdf-data",
  "filename": "research-paper.pdf",
  "metadata": {
    "title": "Research Paper Summary",
    "tags": ["academic", "pdf"]
  }
}
```

#### Request Body (Audio input)
```json
{
  "type": "audio",
  "content": "base64-encoded-audio-data",
  "filename": "meeting-notes.mp3",
  "metadata": {
    "title": "Meeting Notes",
    "tags": ["meeting", "audio"]
  }
}
```

#### Request Body (Plaintext)
```json
{
  "type": "text",
  "content": "This is my plaintext content to process...",
  "metadata": {
    "title": "Quick Note",
    "tags": ["note", "text"]
  }
}
```

#### Success Response (201 Created)
```json
{
  "status": "success",
  "code": 201,
  "data": {
    "id": "dmp_1234567890abcdef",
    "user_id": "usr_1234567890abcdef",
    "type": "url",
    "status": "pending",
    "input_metadata": {
      "url": "https://example.com/article",
      "title": "Optional custom title",
      "tags": ["research", "article"]
    },
    "created_at": "2024-01-15T10:30:00Z",
    "updated_at": "2024-01-15T10:30:00Z",
    "processing_job": {
      "id": "job_1234567890abcdef",
      "status": "pending"
    }
  }
}
```

### Type Tables

#### Dumpie Request Fields
| Field | Type | Required | Rules | Example |
|-------|------|----------|-------|---------|
| type | string | Yes | Must be: url, pdf, audio, text | "url" |
| content | string | Yes | URL string, base64 data, or plaintext | "https://example.com" |
| filename | string | No | Required for pdf/audio types | "document.pdf" |
| metadata | object | No | Additional metadata | {"title": "My Content"} |

#### Dumpie Response Fields
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| id | string | Yes | UUID-based dumpie identifier |
| user_id | string | Yes | User who created the dumpie |
| type | string | Yes | Input type (url, pdf, audio, text) |
| status | string | Yes | pending, processing, completed, failed |
| input_metadata | object | Yes | Original input metadata |
| created_at | string | Yes | ISO-8601 timestamp |
| updated_at | string | Yes | ISO-8601 timestamp |
| processing_job | object | Yes | Associated job information |

### Canonical Formats
- **Timestamps**: ISO-8601 (YYYY-MM-DDTHH:mm:ssZ)
- **IDs**: UUID format with prefixes (dmp_, usr_, job_)
- **Enums**: lowercase strings with underscores
- **Base64**: Standard base64 encoding without line breaks

---

## 6. Error Model & Reliability

### Unified Error Envelope
```json
{
  "status": "error",
  "code": "VALIDATION_ERROR",
  "message": "Invalid input data",
  "details": {
    "field": "type",
    "issues": ["Type must be one of: url, pdf, audio, text"]
  },
  "correlation_id": "req_1234567890abcdef",
  "timestamp": "2024-01-15T10:30:00Z"
}
```

### Error Code Catalogue
| Code | HTTP Status | Description | Remediation |
|------|-------------|-------------|-------------|
| VALIDATION_ERROR | 400 | Invalid request data | Check request format and required fields |
| AUTH_REQUIRED | 401 | Authentication required | Provide valid auth token |
| FORBIDDEN | 403 | Insufficient permissions | Check user permissions |
| NOT_FOUND | 404 | Resource not found | Verify dumpie ID exists |
| RATE_LIMITED | 429 | Too many requests | Wait and retry with backoff |
| PROCESSING_ERROR | 500 | Content processing failed | Check input format and retry |
| STORAGE_ERROR | 503 | External storage failure | Check Google Drive connection |

### Retry & Backoff
- **Idempotency**: Use `Idempotency-Key: <uuid>` header for create operations
- **Retry**: Exponential backoff for 5xx errors (1s, 2s, 4s, 8s, 16s)
- **Max retries**: 3 attempts for transient errors
- **No retry**: 4xx errors (client errors)

---

## 7. AuthN/Z & Multi-Tenancy

### Auth Flow
- **Primary**: Supabase Auth JWT tokens
- **Supported Providers**: Google OAuth, Apple Sign-In, WeChat OAuth
- **Token format**: Bearer token in Authorization header
- **Token lifetime**: 1 hour (refresh tokens available)
- **Validation**: JWT signature verification with Supabase public key

### Authentication Endpoints
| Method | Path | Purpose | Description |
|--------|------|---------|-------------|
| POST | `/api/v1/auth/google` | Initiate Google OAuth | Redirects to Google OAuth flow |
| GET | `/api/v1/auth/google/callback` | Google OAuth callback | Exchanges code for JWT token |
| POST | `/api/v1/auth/apple` | Initiate Apple Sign-In | Starts Apple authentication flow |
| GET | `/api/v1/auth/apple/callback` | Apple callback | Exchanges Apple token for JWT |
| POST | `/api/v1/auth/wechat` | Initiate WeChat OAuth | Starts WeChat authentication |
| GET | `/api/v1/auth/wechat/callback` | WeChat callback | Exchanges WeChat code for JWT |
| POST | `/api/v1/auth/refresh` | Refresh JWT token | Issues new access token |
| POST | `/api/v1/auth/logout` | Invalidate session | Revokes current tokens |

### Authentication Flow Examples

#### Google OAuth Flow (Supabase Auth)
```javascript
// 1. Initiate Google OAuth using Supabase
import { createClient } from '@supabase/supabase-js'

const supabase = createClient(supabaseUrl, supabaseAnonKey)

async function signInWithGoogle() {
  const { data, error } = await supabase.auth.signInWithOAuth({
    provider: 'google',
    options: {
      scopes: 'profile email drive.file',
      redirectTo: `${window.location.origin}/auth/callback`,
      queryParams: {
        access_type: 'offline',
        prompt: 'consent',
      },
    },
  })
  
  if (error) {
    console.error('Error signing in with Google:', error)
    return
  }
  
  // Supabase will handle the redirect automatically
  window.location.href = data.url
}

// 2. Handle callback (Supabase manages this automatically)
// The callback page just needs to check for the session
async function handleAuthCallback() {
  const { data: { session }, error } = await supabase.auth.getSession()
  
  if (error) {
    console.error('Error getting session:', error)
    return
  }
  
  if (session) {
    // User is authenticated, store session or redirect
    const { user, access_token, refresh_token } = session
    console.log('Authenticated user:', user)
    
    // Redirect to dashboard
    window.location.href = '/dashboard'
  }
}

// 3. Check current user session
async function getCurrentUser() {
  const { data: { user }, error } = await supabase.auth.getUser()
  
  if (error) {
    console.error('Error getting user:', error)
    return null
  }
  
  return user
}

// 4. Sign out
async function signOut() {
  const { error } = await supabase.auth.signOut()
  
  if (error) {
    console.error('Error signing out:', error)
    return
  }
  
  // Redirect to login page
  window.location.href = '/login'
}
```

#### Apple Sign-In Flow
```javascript
// 1. Initiate Apple Sign-In
async function signInWithApple() {
  const response = await fetch('/api/v1/auth/apple', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ 
      redirect_uri: 'https://your-app.com/auth/apple/callback'
    })
  });
  
  const { authorization_url } = await response.json();
  window.location.href = authorization_url;
}

// 2. Handle Apple callback
async function handleAppleCallback(code, identity_token) {
  const response = await fetch('/api/v1/auth/apple/callback', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ 
      code, 
      identity_token,
      user: JSON.stringify(appleUser) // Apple user info
    })
  });
  
  const { access_token, refresh_token, user } = await response.json();
}
```

#### WeChat OAuth Flow
```javascript
// 1. Initiate WeChat OAuth
async function signInWithWeChat() {
  const response = await fetch('/api/v1/auth/wechat', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ 
      redirect_uri: 'https://your-app.com/auth/wechat/callback'
    })
  });
  
  const { authorization_url } = await response.json();
  window.location.href = authorization_url;
}

// 2. Handle WeChat callback
async function handleWeChatCallback(code, state) {
  const response = await fetch('/api/v1/auth/wechat/callback', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ code, state })
  });
  
  const { access_token, refresh_token, user } = await response.json();
}
```

### Token Response Format
```json
{
  "status": "success",
  "code": 200,
  "data": {
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "expires_in": 3600,
    "token_type": "Bearer",
    "user": {
      "id": "usr_1234567890abcdef",
      "email": "user@example.com",
      "name": "John Doe",
      "avatar": "https://example.com/avatar.jpg",
      "provider": "google",
      "created_at": "2024-01-15T10:30:00Z",
      "last_sign_in_at": "2024-01-15T10:30:00Z"
    }
  }
}
```

### Scopes/Roles Matrix
| Scope | Description | Required Endpoints |
|-------|-------------|-------------------|
| `dumpie:read` | Read dumpies and content | GET /api/v1/dumpies/* |
| `dumpie:write` | Create/delete dumpies | POST/DELETE /api/v1/dumpies |
| `job:read` | Monitor job status | GET /api/v1/jobs |
| `auth:refresh` | Refresh authentication tokens | POST /api/v1/auth/refresh |

### Tenant Isolation
- **Strategy**: User-based isolation via JWT sub claim
- **Request routing**: User ID extracted from JWT
- **Data isolation**: All queries filtered by user_id
- **Required headers**: `Authorization: Bearer <token>`

### Provider-Specific Considerations

#### Google OAuth
- **Scopes required**: `profile`, `email`, `drive.file` (for Google Drive)
- **Token exchange**: OAuth 2.0 authorization code flow
- **User info**: Email, name, profile picture

#### Apple Sign-In
- **Scopes required**: `name`, `email`
- **Token validation**: JWT identity token validation
- **User info**: Name, email (may be hidden by user)

#### WeChat OAuth
- **Scopes required**: `snsapi_login`, `snsapi_userinfo`
- **Token exchange**: OAuth 2.0 authorization code flow
- **User info**: WeChat OpenID, nickname, avatar
- **Regional considerations**: China-specific OAuth endpoints

### Multi-Provider User Management
- **Account linking**: Users can link multiple providers to single account
- **Provider switching**: Seamless switching between auth methods
- **Provider-specific data**: Store provider tokens for future API calls
- **Fallback strategies**: Graceful handling when provider is unavailable

### Security Considerations
- **CSRF protection**: State parameter validation for OAuth flows
- **Token binding**: Associate tokens with specific user sessions
- **Provider validation**: Validate tokens with provider endpoints
- **Rate limiting**: Per-provider rate limiting to prevent abuse

---

## 8. Events & Webhooks

### Event Types
- **dumpie.created**: New dumpie created
- **dumpie.processing**: Processing started
- **dumpie.completed**: Processing successful
- **dumpie.failed**: Processing failed

### Event Payload Example
```json
{
  "event": "dumpie.completed",
  "dumpie_id": "dmp_1234567890abcdef",
  "user_id": "usr_1234567890abcdef",
  "timestamp": "2024-01-15T10:30:00Z",
  "data": {
    "content_id": "cnt_1234567890abcdef",
    "google_drive_url": "https://drive.google.com/...",
    "processing_time_ms": 15234
  }
}
```

### Webhook Delivery
- **Guarantee**: At-least-once delivery
- **Retries**: 3 attempts with exponential backoff
- **Signature**: HMAC-SHA256 with user webhook secret
- **Verification**: `X-Webhook-Signature: sha256=<signature>`

---

## 9. Conventions & Compatibility

### Naming Conventions
- **JSON keys**: snake_case
- **URL paths**: kebab-case
- **Query parameters**: snake_case
- **Header names**: Capitalized-Words (HTTP standard)

### Versioning Strategy
- **URL versioning**: `/api/v1/`
- **Deprecation**: 6-month notice period
- **Backward compatibility**: Maintained within major versions

### Response Format
- **Success**: `{"status": "success", "code": 2xx, "data": {}}`
- **Error**: `{"status": "error", "code": "ERROR_CODE", "message": "", "details": {}}`

---

## 10. Performance & Quotas

### Service Level Objectives
- **p95 latency**: < 500ms for read operations
- **p95 latency**: < 2s for create operations
- **Availability**: 99.9%
- **Processing time**: < 30s average per dumpie

### Rate Limits
- **Default**: 100 requests per minute
- **Burst**: 200 requests per minute
- **File uploads**: 50MB max per request
- **Batch processing**: 10 items per batch

---

## 11. Observability

### Required Headers
- **X-Request-ID**: UUID for request tracing
- **X-Client-Version**: Client application version
- **User-Agent**: Client identification

### Metrics to Emit
- `api.request.duration`: Request processing time
- `api.request.count`: Request count by endpoint
- `dumpie.processing.time`: Content processing duration
- `dumpie.success.rate`: Success rate by content type

### Logging Fields
- **Required**: request_id, user_id, endpoint, method, status_code, duration_ms
- **Conditional**: error_code, error_details, content_type
- **Sampling**: 100% for errors, 10% for success

---

## 12. Testing, Mocking, and DX

### Contract Testing
- **Provider**: Pact for consumer-driven contract testing
- **Validation**: OpenAPI schema validation for all requests
- **Coverage**: 100% endpoint coverage with happy path and error cases

### Mock Server
- **Tool**: MockServer with realistic response times
- **Scenarios**: Happy path, rate limiting, auth failures, processing errors
- **Data**: Realistic content examples and processing results

### Example Code Snippets

#### Creating a Dumpie (JavaScript)
```javascript
async function createDumpie(url, metadata = {}) {
  const response = await fetch('/api/v1/dumpies', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${token}`,
      'Content-Type': 'application/json',
      'Idempotency-Key': crypto.randomUUID()
    },
    body: JSON.stringify({
      type: 'url',
      content: url,
      metadata
    })
  });

  if (!response.ok) {
    const error = await response.json();
    throw new Error(`${error.code}: ${error.message}`);
  }

  return response.json();
}

// Usage
try {
  const dumpie = await createDumpie('https://example.com', {
    title: 'Interesting Article',
    tags: ['research', 'technology']
  });
  console.log('Created dumpie:', dumpie.data.id);
} catch (error) {
  console.error('Failed to create dumpie:', error.message);
}
```

#### Checking Processing Status
```javascript
async function getDumpieStatus(dumpieId) {
  const response = await fetch(`/api/v1/dumpies/${dumpieId}`, {
    headers: {
      'Authorization': `Bearer ${token}`
    }
  });

  if (!response.ok) {
    const error = await response.json();
    throw new Error(`${error.code}: ${error.message}`);
  }

  return response.json();
}

// Polling for completion
async function waitForCompletion(dumpieId, maxAttempts = 30) {
  for (let i = 0; i < maxAttempts; i++) {
    const result = await getDumpieStatus(dumpieId);
    
    if (result.data.status === 'completed') {
      return result;
    } else if (result.data.status === 'failed') {
      throw new Error('Processing failed');
    }
    
    await new Promise(resolve => setTimeout(resolve, 2000));
  }
  
  throw new Error('Timeout waiting for completion');
}
```

---

## 13. SDK Guidance

### Minimal API Surface
```typescript
interface DumpsterClient {
  // Core operations
  createDumpie(input: DumpieInput): Promise<DumpieResponse>;
  getDumpie(id: string): Promise<DumpieResponse>;
  listDumpies(filter?: DumpieFilter): Promise<DumpieListResponse>;
  deleteDumpie(id: string): Promise<void>;
  
  // Batch operations
  createDumpies(inputs: DumpieInput[]): Promise<DumpieResponse[]>;
  
  // Content retrieval
  getContent(dumpieId: string): Promise<ContentResponse>;
  
  // Status monitoring
  getJobStatus(jobId: string): Promise<JobResponse>;
}

// Error handling
class DumpsterError extends Error {
  constructor(
    public code: string,
    message: string,
    public details?: any
  ) {
    super(message);
  }
}
```

### Key Features
- **Automatic retries** with exponential backoff
- **Type-safe** request/response handling
- **Idempotency key** generation and management
- **Progress tracking** for long-running operations
- **Webhook verification** for event handling

---

## 14. Security & Compliance

### PII Handling
- **User data**: Only store user ID and preferences
- **Content**: Process content without storing raw input
- **Metadata**: Allow users to specify sensitive content tags

### Encryption
- **In transit**: TLS 1.3 for all API endpoints
- **At rest**: Encrypted storage in Google Drive
- **Tokens**: JWT tokens with secure signing

### Data Retention
- **Processing logs**: 30 days
- **Job metadata**: 90 days
- **User data**: Until user deletion
- **Audit logs**: 1 year

### Audit Trail
- **Actions tracked**: create, read, delete operations
- **Metadata included**: user_id, timestamp, action, resource_id
- **Access**: Admin-only for security investigations

---

## 15. Roadmap & Out-of-Scope

### v1.1 Potential Features
- Webhook management endpoints
- Advanced filtering and search
- Content categorization API
- Batch operations expansion
- Usage analytics and reporting

### Out-of-Scope for v1
- User management (handled by Supabase)
- File storage (handled by Google Drive)
- AI model management (BYO-LLM)
- Real-time collaboration features
- Advanced content editing
- Team/organization features

### Migration Considerations
- **Database schema**: Designed for future multi-tenancy
- **API versioning**: Clear v1 path for future expansion
- **Auth integration**: Pluggable auth providers
- **Storage abstraction**: Multiple storage backends possible

---

## 16. Assumptions & Open Questions

### Assumptions
1. Supabase handles user authentication and provides JWT tokens
2. Google Drive API is configured and accessible
3. AI processing service is OpenAI-compatible
4. Redis is available for job queue management
5. Users have valid Google Drive credentials
6. Content processing time is acceptable for user experience
7. Webhook delivery is reliable for event notifications

### Open Questions
1. Should we support additional content types (videos, images)?
2. What are the exact AI processing requirements and models to support?
3. How should we handle content that fails processing?
4. What level of content deduplication is needed?
5. Should we implement rate limiting per user or globally?
6. How should we handle large file uploads (>50MB)?
7. What are the requirements for content retention policies?
8. Should we implement advanced search capabilities in v1?
9. How should we handle user quota and billing limits?
10. What are the requirements for audit logging and compliance?

---

## Next: OpenAPI 3.1 Checklist

- [ ] Convert all endpoints to OpenAPI 3.1 specification
- [ ] Define comprehensive JSON schemas for all request/response types
- [ ] Add example responses for all error scenarios
- [ ] Implement proper security schemes and scopes
- [ ] Add server configuration and environment variables
- [ ] Create Postman collection for API testing
- [ ] Generate TypeScript client SDK from OpenAPI spec
- [ ] Set up API documentation portal with interactive examples