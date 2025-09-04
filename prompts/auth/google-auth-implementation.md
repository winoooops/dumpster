# Google Authentication Implementation Guide

This guide implements Google OAuth for the Dumpster App using Supabase Auth, following the API documentation structure and workflow defined in [Google Auth Workflow](./google-auth-workflow.md).

## Overview

- **Provider**: Google OAuth 2.0
- **Scopes**: `profile`, `email`, `drive.file`
- **Flow**: Authorization Code with PKCE
- **Storage**: JWT tokens issued by Supabase
- **Integration**: Google Drive API for content storage

## 1. Supabase Project Configuration

### 1.1 Enable Google Provider
```bash
# Go to Supabase Dashboard → Authentication → Providers
# Enable Google provider and configure:
```

### 1.2 Environment Variables
```bash
# .env.local
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key

# Google OAuth (will be configured in Supabase)
# These are automatically handled by Supabase
```

### 1.3 Google Cloud Console Setup
1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create new project or select existing
3. Enable "Google+ API" and "Google Drive API"
4. Create OAuth 2.0 credentials
5. Add authorized redirect URIs:
   - `https://your-project.supabase.co/auth/v1/callback`
   - `http://localhost:3000/auth/callback` (for development)

## 2. Frontend Implementation (React/Next.js)

### 2.1 Auth Service Setup
```typescript
// packages/shared/src/services/auth.ts
import { createClient } from '@supabase/supabase-js'

const supabaseUrl = process.env.NEXT_PUBLIC_SUPABASE_URL!
const supabaseAnonKey = process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!

export const supabase = createClient(supabaseUrl, supabaseAnonKey)

export interface AuthUser {
  id: string
  email: string
  name: string
  avatar?: string
  provider: 'google' | 'apple' | 'wechat'
  created_at: string
  last_sign_in_at: string
}

export interface AuthTokens {
  access_token: string
  refresh_token: string
  expires_in: number
  token_type: string
}

export interface AuthResponse {
  status: 'success' | 'error'
  code: number
  data?: {
    user: AuthUser
    tokens: AuthTokens
  }
  error?: {
    code: string
    message: string
  }
}
```

### 2.2 Google Auth Component
```typescript
// packages/web/src/components/auth/GoogleAuthButton.tsx
import { useState } from 'react'
import { supabase } from '@shared/services/auth'

interface GoogleAuthButtonProps {
  onSuccess?: (user: AuthUser) => void
  onError?: (error: string) => void
}

export default function GoogleAuthButton({ onSuccess, onError }: GoogleAuthButtonProps) {
  const [loading, setLoading] = useState(false)

  const handleGoogleAuth = async () => {
    try {
      setLoading(true)

      // Initiate Google OAuth with Supabase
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

      if (error) throw error

      // Supabase will handle the redirect automatically
      console.log('Redirecting to Google OAuth...', data.url)

    } catch (error) {
      console.error('Google auth error:', error)
      onError?.(error instanceof Error ? error.message : 'Unknown error')
    } finally {
      setLoading(false)
    }
  }

  return (
    <button
      onClick={handleGoogleAuth}
      disabled={loading}
      className="flex items-center justify-center px-4 py-2 border border-gray-300 rounded-md shadow-sm bg-white text-sm font-medium text-gray-700 hover:bg-gray-50 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-indigo-500 disabled:opacity-50"
    >
      {loading ? (
        <div className="animate-spin rounded-full h-4 w-4 border-b-2 border-gray-900 mr-2" />
      ) : (
        <svg className="w-4 h-4 mr-2" viewBox="0 0 24 24">
          <path fill="#4285F4" d="M22.56 12.25c0-.78-.07-1.53-.2-2.25H12v4.26h5.92c-.26 1.37-1.04 2.53-2.21 3.31v2.77h3.57c2.08-1.92 3.28-4.74 3.28-8.09z"/>
          <path fill="#34A853" d="M12 23c2.97 0 5.46-.98 7.28-2.66l-3.57-2.77c-.98.66-2.23 1.06-3.71 1.06-2.86 0-5.29-1.93-6.16-4.53H2.18v2.84C3.99 20.53 7.7 23 12 23z"/>
          <path fill="#FBBC05" d="M5.84 14.09c-.22-.66-.35-1.36-.35-2.09s.13-1.43.35-2.09V7.07H2.18C1.43 8.55 1 10.22 1 12s.43 3.45 1.18 4.93l2.85-2.22.81-.62z"/>
          <path fill="#EA4335" d="M12 5.38c1.62 0 3.06.56 4.21 1.64l3.15-3.15C17.45 2.09 14.97 1 12 1 7.7 1 3.99 3.47 2.18 7.07l3.66 2.84c.87-2.6 3.3-4.53 6.16-4.53z"/>
        </svg>
      )}
      {loading ? 'Connecting...' : 'Continue with Google'}
    </button>
  )
}
```

### 2.3 Auth Callback Handler
```typescript
// packages/web/src/pages/auth/callback.tsx
import { useEffect, useState } from 'react'
import { useRouter } from 'next/router'
import { supabase } from '@shared/services/auth'
import { AuthUser, AuthTokens } from '@shared/services/auth'

export default function AuthCallback() {
  const router = useRouter()
  const [loading, setLoading] = useState(true)
  const [error, setError] = useState<string | null>(null)

  useEffect(() => {
    const handleCallback = async () => {
      try {
        // Supabase handles the OAuth callback automatically
        const { data, error } = await supabase.auth.getSession()

        if (error) throw error

        if (data.session) {
          // Extract user info and tokens
          const { user, access_token, refresh_token, expires_in } = data.session

          const authUser: AuthUser = {
            id: user.id,
            email: user.email!,
            name: user.user_metadata.full_name || user.email!,
            avatar: user.user_metadata.avatar_url,
            provider: 'google',
            created_at: user.created_at,
            last_sign_in_at: user.last_sign_in_at || user.created_at,
          }

          const tokens: AuthTokens = {
            access_token,
            refresh_token: refresh_token!,
            expires_in: expires_in!,
            token_type: 'Bearer',
          }

          // Store tokens securely
          localStorage.setItem('auth_tokens', JSON.stringify(tokens))
          localStorage.setItem('auth_user', JSON.stringify(authUser))

          // Redirect to dashboard or intended destination
          const redirectTo = localStorage.getItem('auth_redirect') || '/dashboard'
          localStorage.removeItem('auth_redirect')
          
          router.push(redirectTo)
        }
      } catch (err) {
        console.error('Auth callback error:', err)
        setError(err instanceof Error ? err.message : 'Authentication failed')
      } finally {
        setLoading(false)
      }
    }

    handleCallback()
  }, [router])

  if (loading) {
    return (
      <div className="min-h-screen flex items-center justify-center">
        <div className="text-center">
          <div className="animate-spin rounded-full h-12 w-12 border-b-2 border-indigo-600 mx-auto mb-4"></div>
          <p className="text-gray-600">Completing authentication...</p>
        </div>
      </div>
    )
  }

  if (error) {
    return (
      <div className="min-h-screen flex items-center justify-center">
        <div className="text-center max-w-md">
          <div className="text-red-600 mb-4">
            <svg className="w-16 h-16 mx-auto" fill="currentColor" viewBox="0 0 20 20">
              <path fillRule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zM8.707 7.293a1 1 0 00-1.414 1.414L8.586 10l-1.293 1.293a1 1 0 101.414 1.414L10 11.414l1.293 1.293a1 1 0 001.414-1.414L11.414 10l1.293-1.293a1 1 0 00-1.414-1.414L10 8.586 8.707 7.293z" clipRule="evenodd" />
            </svg>
          </div>
          <h1 className="text-2xl font-bold text-gray-900 mb-2">Authentication Failed</h1>
          <p className="text-gray-600 mb-6">{error}</p>
          <button
            onClick={() => router.push('/auth')}
            className="bg-indigo-600 text-white px-4 py-2 rounded-md hover:bg-indigo-700"
          >
            Try Again
          </button>
        </div>
      </div>
    )
  }

  return null
}
```

## 3. Backend API Implementation

### 3.1 Auth Endpoints
```typescript
// packages/api/src/routes/auth.ts
import { Router } from 'express'
import { createClient } from '@supabase/supabase-js'

const router = Router()

// Initialize Supabase client
const supabaseUrl = process.env.SUPABASE_URL!
const supabaseServiceKey = process.env.SUPABASE_SERVICE_ROLE_KEY!
const supabase = createClient(supabaseUrl, supabaseServiceKey)

/**
 * POST /api/v1/auth/google
 * Initiate Google OAuth flow
 */
router.post('/google', async (req, res) => {
  try {
    const { redirect_uri } = req.body

    if (!redirect_uri) {
      return res.status(400).json({
        status: 'error',
        code: 'MISSING_REDIRECT_URI',
        message: 'Redirect URI is required'
      })
    }

    // Use Supabase to generate OAuth URL
    const { data, error } = await supabase.auth.signInWithOAuth({
      provider: 'google',
      options: {
        redirectTo: redirect_uri,
        scopes: 'profile email drive.file',
        queryParams: {
          access_type: 'offline',
          prompt: 'consent',
        },
      },
    })

    if (error) throw error

    res.json({
      status: 'success',
      code: 200,
      data: {
        authorization_url: data.url
      }
    })

  } catch (error) {
    console.error('Google auth initiation error:', error)
    res.status(500).json({
      status: 'error',
      code: 'OAUTH_INITIATION_FAILED',
      message: 'Failed to initiate Google OAuth flow'
    })
  }
})

/**
 * POST /api/v1/auth/google/callback
 * Handle Google OAuth callback
 */
router.post('/google/callback', async (req, res) => {
  try {
    const { code, state } = req.body

    if (!code || !state) {
      return res.status(400).json({
        status: 'error',
        code: 'MISSING_OAUTH_PARAMS',
        message: 'Code and state are required'
      })
    }

    // Exchange code for session using Supabase
    const { data, error } = await supabase.auth.exchangeCodeForSession(code)

    if (error) throw error

    const { session } = data
    if (!session) {
      throw new Error('No session returned')
    }

    // Create or update user in our database
    const { user } = session
    const { data: existingUser, error: fetchError } = await supabase
      .from('users')
      .select('*')
      .eq('id', user.id)
      .single()

    if (fetchError && fetchError.code !== 'PGRST116') {
      throw fetchError
    }

    if (!existingUser) {
      // Create new user
      const { error: insertError } = await supabase.from('users').insert({
        id: user.id,
        email: user.email!,
        name: user.user_metadata.full_name || user.email!,
        avatar_url: user.user_metadata.avatar_url,
        provider: 'google',
        created_at: new Date().toISOString(),
        last_sign_in_at: new Date().toISOString(),
      })

      if (insertError) throw insertError
    } else {
      // Update existing user
      const { error: updateError } = await supabase.from('users').update({
        last_sign_in_at: new Date().toISOString(),
      }).eq('id', user.id)

      if (updateError) throw updateError
    }

    // Store Google OAuth tokens for future API calls
    const { error: tokenError } = await supabase.from('user_oauth_tokens').upsert({
      user_id: user.id,
      provider: 'google',
      access_token: session.provider_token,
      refresh_token: session.provider_refresh_token,
      expires_at: new Date(Date.now() + session.expires_in! * 1000).toISOString(),
      scope: 'profile email drive.file',
    })

    if (tokenError) throw tokenError

    res.json({
      status: 'success',
      code: 200,
      data: {
        access_token: session.access_token,
        refresh_token: session.refresh_token,
        expires_in: session.expires_in,
        token_type: 'Bearer',
        user: {
          id: user.id,
          email: user.email!,
          name: user.user_metadata.full_name || user.email!,
          avatar: user.user_metadata.avatar_url,
          provider: 'google',
          created_at: user.created_at,
          last_sign_in_at: user.last_sign_in_at || user.created_at,
        }
      }
    })

  } catch (error) {
    console.error('Google auth callback error:', error)
    res.status(500).json({
      status: 'error',
      code: 'OAUTH_CALLBACK_FAILED',
      message: 'Failed to complete Google OAuth flow'
    })
  }
})

/**
 * POST /api/v1/auth/refresh
 * Refresh JWT token
 */
router.post('/refresh', async (req, res) => {
  try {
    const { refresh_token } = req.body

    if (!refresh_token) {
      return res.status(400).json({
        status: 'error',
        code: 'MISSING_REFRESH_TOKEN',
        message: 'Refresh token is required'
      })
    }

    const { data, error } = await supabase.auth.refreshSession({ refresh_token })

    if (error) throw error

    res.json({
      status: 'success',
      code: 200,
      data: {
        access_token: data.session?.access_token,
        refresh_token: data.session?.refresh_token,
        expires_in: data.session?.expires_in,
        token_type: 'Bearer',
      }
    })

  } catch (error) {
    console.error('Token refresh error:', error)
    res.status(401).json({
      status: 'error',
      code: 'TOKEN_REFRESH_FAILED',
      message: 'Failed to refresh access token'
    })
  }
})

/**
 * POST /api/v1/auth/logout
 * Invalidate user session
 */
router.post('/logout', async (req, res) => {
  try {
    const authHeader = req.headers.authorization
    if (!authHeader || !authHeader.startsWith('Bearer ')) {
      return res.status(401).json({
        status: 'error',
        code: 'MISSING_AUTH_TOKEN',
        message: 'Authorization token is required'
      })
    }

    const token = authHeader.substring(7)
    const { error } = await supabase.auth.admin.signOut(token)

    if (error) throw error

    res.json({
      status: 'success',
      code: 200,
      data: { message: 'Successfully logged out' }
    })

  } catch (error) {
    console.error('Logout error:', error)
    res.status(500).json({
      status: 'error',
      code: 'LOGOUT_FAILED',
      message: 'Failed to logout'
    })
  }
})

export default router
```

### 3.2 Auth Middleware
```typescript
// packages/api/src/middleware/auth.ts
import { Request, Response, NextFunction } from 'express'
import { createClient } from '@supabase/supabase-js'

const supabaseUrl = process.env.SUPABASE_URL!
const supabaseServiceKey = process.env.SUPABASE_SERVICE_ROLE_KEY!
const supabase = createClient(supabaseUrl, supabaseServiceKey)

export interface AuthenticatedRequest extends Request {
  user?: {
    id: string
    email: string
    name: string
    provider: string
  }
}

export const authenticateToken = async (
  req: AuthenticatedRequest,
  res: Response,
  next: NextFunction
) => {
  try {
    const authHeader = req.headers.authorization
    if (!authHeader || !authHeader.startsWith('Bearer ')) {
      return res.status(401).json({
        status: 'error',
        code: 'MISSING_AUTH_TOKEN',
        message: 'Authorization token is required'
      })
    }

    const token = authHeader.substring(7)
    
    // Verify JWT with Supabase
    const { data, error } = await supabase.auth.getUser(token)
    
    if (error || !data.user) {
      return res.status(401).json({
        status: 'error',
        code: 'INVALID_TOKEN',
        message: 'Invalid or expired token'
      })
    }

    // Add user info to request object
    req.user = {
      id: data.user.id,
      email: data.user.email!,
      name: data.user.user_metadata.full_name || data.user.email!,
      provider: data.user.app_metadata.provider || 'google'
    }

    next()

  } catch (error) {
    console.error('Auth middleware error:', error)
    res.status(500).json({
      status: 'error',
      code: 'AUTH_ERROR',
      message: 'Authentication service error'
    })
  }
}

export const requireAuth = (scopes: string[] = []) => {
  return (req: AuthenticatedRequest, res: Response, next: NextFunction) => {
    authenticateToken(req, res, (err) => {
      if (err) return next(err)
      
      // Check scopes if provided
      if (scopes.length > 0) {
        // Add scope checking logic here
        // For now, just proceed if authenticated
      }
      
      next()
    })
  }
}
```

## 4. Database Schema

### 4.1 Users Table
```sql
-- Add to supabase/migrations/
CREATE TABLE users (
  id UUID REFERENCES auth.users(id) PRIMARY KEY,
  email TEXT NOT NULL UNIQUE,
  name TEXT,
  avatar_url TEXT,
  provider TEXT NOT NULL DEFAULT 'google',
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Enable RLS
ALTER TABLE users ENABLE ROW LEVEL SECURITY;

-- Policies
CREATE POLICY "Users can view own profile" ON users
  FOR SELECT USING (auth.uid() = id);

CREATE POLICY "Users can update own profile" ON users
  FOR UPDATE USING (auth.uid() = id);

-- Function to handle user creation
CREATE OR REPLACE FUNCTION handle_new_user()
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO public.users (id, email, name, avatar_url, provider)
  VALUES (
    NEW.id,
    NEW.email,
    NEW.raw_user_meta_data->>'full_name',
    NEW.raw_user_meta_data->>'avatar_url',
    COALESCE(NEW.raw_user_meta_data->>'provider', 'google')
  );
  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- Trigger
CREATE TRIGGER on_auth_user_created
  AFTER INSERT ON auth.users
  FOR EACH ROW EXECUTE FUNCTION handle_new_user();
```

### 4.2 OAuth Tokens Table
```sql
CREATE TABLE user_oauth_tokens (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  provider TEXT NOT NULL,
  access_token TEXT NOT NULL,
  refresh_token TEXT,
  expires_at TIMESTAMP WITH TIME ZONE NOT NULL,
  scope TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  UNIQUE(user_id, provider)
);

-- Enable RLS
ALTER TABLE user_oauth_tokens ENABLE ROW LEVEL SECURITY;

-- Policies
CREATE POLICY "Users can view own tokens" ON user_oauth_tokens
  FOR SELECT USING (auth.uid() = user_id);

CREATE POLICY "Users can update own tokens" ON user_oauth_tokens
  FOR UPDATE USING (auth.uid() = user_id);
```

## 5. Google Drive Integration

### 5.1 Google Drive Service
```typescript
// packages/shared/src/services/googleDrive.ts
import { google } from 'googleapis'

export interface GoogleDriveConfig {
  clientId: string
  clientSecret: string
  refreshToken: string
}

export class GoogleDriveService {
  private oauth2Client: any
  private drive: any

  constructor(config: GoogleDriveConfig) {
    this.oauth2Client = new google.auth.OAuth2(
      config.clientId,
      config.clientSecret
    )
    this.oauth2Client.setCredentials({
      refresh_token: config.refreshToken
    })
    this.drive = google.drive({ version: 'v3', auth: this.oauth2Client })
  }

  async createFolder(name: string, parentId?: string): Promise<string> {
    try {
      const fileMetadata = {
        name,
        mimeType: 'application/vnd.google-apps.folder',
        parents: parentId ? [parentId] : undefined
      }

      const response = await this.drive.files.create({
        resource: fileMetadata,
        fields: 'id'
      })

      return response.data.id
    } catch (error) {
      console.error('Error creating Google Drive folder:', error)
      throw error
    }
  }

  async createDocument(
    title: string,
    content: string,
    folderId?: string
  ): Promise<string> {
    try {
      const fileMetadata = {
        name: title,
        mimeType: 'application/vnd.google-apps.document',
        parents: folderId ? [folderId] : undefined
      }

      const media = {
        mimeType: 'text/plain',
        body: content
      }

      const response = await this.drive.files.create({
        resource: fileMetadata,
        media: media,
        fields: 'id, webViewLink'
      })

      return response.data.webViewLink
    } catch (error) {
      console.error('Error creating Google Drive document:', error)
      throw error
    }
  }

  async ensureDumpsterFolder(userId: string): Promise<string> {
    const folderName = 'Dumpster-Content'
    
    try {
      // Check if folder exists
      const response = await this.drive.files.list({
        q: `mimeType = 'application/vnd.google-apps.folder' and name = '${folderName}' and trashed = false`,
        spaces: 'drive',
        fields: 'files(id, name)'
      })

      if (response.data.files && response.data.files.length > 0) {
        return response.data.files[0].id
      }

      // Create folder if it doesn't exist
      return await this.createFolder(folderName)
    } catch (error) {
      console.error('Error ensuring Dumpster folder:', error)
      throw error
    }
  }
}
```

## 6. Testing

### 6.1 Auth Flow Tests
```typescript
// tests/auth.test.ts
import request from 'supertest'
import app from '../src/app'

describe('Google Authentication', () => {
  test('should initiate Google OAuth flow', async () => {
    const response = await request(app)
      .post('/api/v1/auth/google')
      .send({
        redirect_uri: 'http://localhost:3000/auth/callback'
      })
      .expect(200)

    expect(response.body.status).toBe('success')
    expect(response.body.data.authorization_url).toContain('accounts.google.com')
  })

  test('should handle OAuth callback', async () => {
    // Mock the OAuth callback
    const mockCode = 'test_oauth_code'
    const mockState = 'test_state'

    const response = await request(app)
      .post('/api/v1/auth/google/callback')
      .send({
        code: mockCode,
        state: mockState
      })
      .expect(200)

    expect(response.body.status).toBe('success')
    expect(response.body.data.access_token).toBeDefined()
    expect(response.body.data.user).toBeDefined()
  })

  test('should refresh tokens', async () => {
    const response = await request(app)
      .post('/api/v1/auth/refresh')
      .send({
        refresh_token: 'valid_refresh_token'
      })
      .expect(200)

    expect(response.body.status).toBe('success')
    expect(response.body.data.access_token).toBeDefined()
  })
})
```

## 7. Security Considerations

### 7.1 Environment Variables
```bash
# Production environment variables
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
```

### 7.2 Security Best Practices
- Use HTTPS for all authentication endpoints
- Validate CSRF tokens for OAuth flows
- Implement proper session management
- Store tokens securely (httpOnly cookies or secure storage)
- Regular token rotation and refresh
- Monitor for suspicious authentication patterns
- Implement rate limiting for auth endpoints

### 7.3 Error Handling
- Never expose sensitive error details
- Use generic error messages for auth failures
- Log authentication attempts for security monitoring
- Implement proper error recovery mechanisms

This implementation provides a complete Google OAuth flow using Supabase Auth, with proper integration into the Dumpster App's architecture and security best practices.