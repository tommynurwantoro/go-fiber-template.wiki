# OAuth2 Integration

🟡 **Intermediate** | 🎯 **15 minutes**

## Overview

OAuth2 (Open Authorization 2.0) is an industry-standard protocol for authorization that enables users to grant third-party applications limited access to their accounts without sharing passwords. This guide covers Google OAuth2 integration, allowing users to sign in to your application using their Google credentials.

### Why Use OAuth2?

- **Improved Security**: No need to store or manage user passwords
- **Better User Experience**: One-click sign-in reduces friction
- **Trust**: Users are more likely to sign up with familiar providers
- **Verified Identity**: Google handles email verification
- **Reduced Development Time**: Leverage Google's authentication infrastructure

### How It Works

The OAuth2 flow involves three parties:
1. **User**: The person signing in
2. **Your Application**: The client requesting access
3. **Google**: The OAuth2 provider

The flow exchanges an authorization code for access tokens, which are then used to retrieve user information.

## Prerequisites

Before implementing OAuth2, ensure you have:

- [x] Go 1.21 or higher installed
- [x] A Google account (for setting up OAuth2 credentials)
- [x] Basic understanding of the Go Fiber Template project structure
- [x] Running PostgreSQL database (see [Database Setup](../Getting-Started/Database-Setup.md))
- [x] Completed [Setting Up Authentication](./Setting-Up-Authentication.md)

### Dependencies

The project already includes required OAuth2 dependencies:

```go
import (
    "golang.org/x/oauth2"
    "golang.org/x/oauth2/google"
)
```

## Google Cloud Console Setup

Follow these steps to create OAuth2 credentials in Google Cloud Console.

### Step 1: Create a New Project

1. Navigate to [Google Cloud Console](https://console.cloud.google.com/)
2. Click the project dropdown at the top
3. Click **"New Project"**
4. Enter a project name (e.g., "My Fiber App")
5. Click **"Create"**

![Google Cloud Console Project Selection](https://via.placeholder.com/800x200.png?text=Select+or+Create+Project)

### Step 2: Enable OAuth2 APIs

1. In the left sidebar, navigate to **"APIs & Services"** > **"Library"**
2. Search for "Google+ API" or "People API"
3. Click on it and select **"Enable"**
4. Alternatively, enable **"Google Identity"** toolkit

### Step 3: Configure OAuth Consent Screen

1. Navigate to **"APIs & Services"** > **"OAuth consent screen"**
2. Choose **"External"** user type (for production) or **"Internal"** (for testing)
3. Click **"Create"**
4. Fill in required information:
   - **App name**: Your application name
   - **User support email**: Your email
   - **Developer contact email**: Your email
5. Click **"Save and Continue"**
6. Add **Scopes**:
   - `/auth/userinfo.email` (View email address)
   - `/auth/userinfo.profile` (View basic profile info)
7. Click **"Save and Continue"**
8. Add test users (for External setup)
9. Click **"Save and Continue"**

### Step 4: Create OAuth2 Credentials

1. Navigate to **"APIs & Services"** > **"Credentials"**
2. Click **"+ Create Credentials"**
3. Select **"OAuth client ID"**
4. Choose application type: **"Web application"**
5. Configure authorized redirect URIs:
   - **Production**: `https://yourdomain.com/auth/google-callback`
   - **Development**: `https://your-ngrok-url.ngrok-free.app/auth/google-callback`
6. Click **"Create"**

![Create OAuth Client ID](https://via.placeholder.com/800x400.png?text=Create+OAuth+Client+ID)

### Step 5: Save Credentials

After creation, you'll see a dialog with:
- **Client ID**: Copy this to your config
- **Client Secret**: Copy this to your config

**Important**: Keep these credentials secure and never commit them to version control!

## Configuration

### 1. Update `config.yaml`

Add your Google OAuth2 credentials to `config.yaml`:

```yaml
oauth2:
  google_client_id: "your-google-client-id.apps.googleusercontent.com"
  google_client_secret: "your-google-client-secret"
  redirect_url: "https://yourdomain.com/auth/google-callback"
```

For local development:
```yaml
oauth2:
  google_client_id: "your-google-client-id.apps.googleusercontent.com"
  google_client_secret: "your-google-client-secret"
  redirect_url: "https://your-app.ngrok-free.app/auth/google-callback"
```

### 2. Set Environment Variables (Optional)

For additional security, use environment variables in `.env`:

```bash
OAUTH2_GOOGLE_CLIENT_ID=your-google-client-id.apps.googleusercontent.com
OAUTH2_GOOGLE_CLIENT_SECRET=your-google-client-secret
OAUTH2_REDIRECT_URL=https://yourdomain.com/auth/google-callback
```

### 3. Configuration Structure

The OAuth2 configuration is loaded into the `config.Config` struct:

```go
type Config struct {
    // ... other fields
    OAuth2 struct {
        GoogleClientID     string
        GoogleClientSecret string
        RedirectURL        string
    }
}
```

## OAuth2 Flow Architecture

### Sequence Diagram

```mermaid
sequenceDiagram
    participant User
    participant Browser
    participant App as Your App
    participant Google as Google OAuth2

    User->>Browser: Click "Sign in with Google"
    Browser->>App: GET /auth/google
    App->>App: Generate state token
    App->>Browser: Set oauth_state cookie
    App->>Browser: 303 Redirect to Google

    Browser->>Google: Authorization request
    Google->>User: Show consent screen
    User->>Google: Grant permission
    Google->>Browser: Redirect with code & state

    Browser->>App: GET /auth/google-callback?code=xxx&state=yyy
    App->>App: Validate state parameter
    App->>Google: Exchange code for tokens
    Google->>App: Return access token
    App->>Google: Request user info
    Google->>App: Return user data
    App->>App: Create/update user
    App->>App: Generate JWT tokens
    App->>Browser: Return auth tokens
    Browser->>User: Login successful
```

### Request Flow

1. **Initiation**: User clicks "Sign in with Google"
2. **State Generation**: App generates CSRF protection token
3. **Redirect**: User redirected to Google consent page
4. **Authorization**: User grants permissions
5. **Callback**: Google redirects back with authorization code
6. **Token Exchange**: App exchanges code for access token
7. **User Info**: App fetches user profile data
8. **User Creation**: App creates or updates user account
9. **Token Generation**: App generates JWT tokens for the user
10. **Response**: App returns tokens to client

### Endpoint Routes

OAuth2 endpoints are registered at the root level (not under `/v1`):

```go
auth := r.App.Group("/auth")
auth.Get("/google", r.AuthHandler.GoogleLogin)
auth.Get("/google-callback", r.AuthHandler.GoogleCallback)
```

## Testing Locally with ngrok

Since Google OAuth2 requires a public HTTPS URL for callbacks, use ngrok for local testing.

### Step 1: Install ngrok

```bash
# macOS
brew install ngrok

# Linux
curl -s https://ngrok-agent.s3.amazonaws.com/ngrok.asc | \
  sudo tee /etc/apt/trusted.gpg.d/ngrok.asc >/dev/null
echo "deb https://ngrok-agent.s3.amazonaws.com buster main" | \
  sudo tee /etc/apt/sources.list.d/ngrok.list
sudo apt update && sudo apt install ngrok

# Or download from https://ngrok.com/download
```

### Step 2: Start Your Application

```bash
make start
```

Your app should be running at `http://localhost:8888`

### Step 3: Start ngrok

```bash
ngrok http 8888
```

You'll see output like:
```
Forwarding  https://abc123.ngrok-free.app -> http://localhost:8888
```

### Step 4: Update Google Cloud Console

1. Go back to Google Cloud Console
2. Navigate to **Credentials**
3. Edit your OAuth2 client
4. Add ngrok URL to authorized redirect URIs:
   ```
   https://abc123.ngrok-free.app/auth/google-callback
   ```

### Step 5: Test the Flow

1. Open browser to `https://abc123.ngrok-free.app/auth/google`
2. You should be redirected to Google's consent page
3. Grant permissions
4. You'll be redirected back with tokens

### Testing with cURL

```bash
# 1. Initiate OAuth flow (this will return a URL)
curl -L https://abc123.ngrok-free.app/auth/google

# 2. Visit the URL in your browser to authorize

# 3. After callback, tokens are returned in JSON response
```

## Frontend Integration

### JavaScript/TypeScript Example

```javascript
// Option 1: Direct redirect (simplest)
window.location.href = 'https://yourdomain.com/auth/google';

// Option 2: Popup window
function signInWithGoogle() {
  const width = 500;
  const height = 600;
  const left = window.screenX + (window.outerWidth - width) / 2;
  const top = window.screenY + (window.outerHeight - height) / 2;

  const popup = window.open(
    'https://yourdomain.com/auth/google',
    'google-signin',
    `width=${width},height=${height},left=${left},top=${top}`
  );

  // Listen for messages from popup
  window.addEventListener('message', (event) => {
    if (event.data.type === 'oauth-success') {
      const { accessToken, refreshToken } = event.data;
      // Store tokens securely
      localStorage.setItem('access_token', accessToken);
      localStorage.setItem('refresh_token', refreshToken);
      popup.close();
    }
  });
}

// Option 3: Using fetch with redirect
async function signInWithGoogle() {
  try {
    const response = await fetch('https://yourdomain.com/auth/google', {
      redirect: 'manual'
    });

    if (response.type === 'opaqueredirect') {
      // Browser will follow redirect automatically
    }
  } catch (error) {
    console.error('OAuth error:', error);
  }
}
```

### React Example

```jsx
import React from 'react';

function GoogleSignInButton() {
  const handleGoogleSignIn = () => {
    // Store current URL for redirect after login
    sessionStorage.setItem('redirect_after_login', window.location.pathname);

    // Redirect to OAuth endpoint
    window.location.href = `${process.env.REACT_APP_API_URL}/auth/google`;
  };

  return (
    <button onClick={handleGoogleSignIn}>
      Sign in with Google
    </button>
  );
}

export default GoogleSignInButton;
```

### Handling the Callback

The callback returns tokens in JSON response:

```json
{
  "status": "success",
  "message": "Login successfully",
  "data": {
    "access_token": "eyJhbGciOiJIUzI1NiIs...",
    "access_token_expires_at": "2024-03-06T10:30:00Z",
    "refresh_token": "eyJhbGciOiJIUzI1NiIs...",
    "refresh_token_expires_at": "2024-03-13T10:30:00Z"
  }
}
```

Store these tokens securely and use them for authenticated requests:

```javascript
// Store tokens
localStorage.setItem('access_token', data.access_token);
localStorage.setItem('refresh_token', data.refresh_token);

// Use in subsequent requests
fetch('https://yourdomain.com/v1/users', {
  headers: {
    'Authorization': `Bearer ${accessToken}`
  }
});
```

## Security Considerations

### State Parameter (CSRF Protection)

The implementation uses a state parameter to prevent CSRF attacks:

```go
// Generate random state
state := uuid.New().String()

// Store in cookie
c.Cookie(&fiber.Cookie{
  Name:   "oauth_state",
  Value:  state,
  MaxAge: 30, // 30 seconds
})

// Verify in callback
if state != storedState {
  return fiber.NewError(fiber.StatusUnauthorized, "States is not match!")
}
```

### Token Storage

**Best Practices:**
- **Access Token**: Store in memory or httpOnly cookie
- **Refresh Token**: Store in httpOnly, secure, sameSite cookie
- **Never** store tokens in localStorage for production apps
- Use short expiration times for access tokens

### HTTPS Requirement

**Always use HTTPS in production:**
- OAuth2 callbacks require HTTPS
- Tokens transmitted over plain HTTP can be intercepted
- Google requires HTTPS for production apps

### Credentials Security

```bash
# .gitignore
.env
config.local.yaml

# Never commit credentials
git add .gitignore
git commit -m "Add security files to gitignore"
```

### Scope Limitation

The app requests minimal scopes:

```go
var SCOPES = []string{"profile", "email"}
```

Only request necessary permissions to build user trust.

### Input Validation

- Validate state parameter matches stored value
- Verify authorization code is present
- Handle token exchange errors gracefully

## Common Issues

### 1. "redirect_uri_mismatch" Error

**Problem**: Google rejects the callback URL

**Solutions**:
- Ensure redirect URL in Google Console exactly matches your config
- Include protocol (https://) and no trailing slash
- For ngrok: URL changes each time, update Google Console

```bash
# Check current ngrok URL
ngrok http 8888

# Update in Google Console:
# https://new-url.ngrok-free.app/auth/google-callback
```

### 2. "States is not match!" Error

**Problem**: State parameter validation fails

**Solutions**:
- Clear browser cookies
- Ensure callback happens within 30 seconds
- Check cookie domain settings

```bash
# Clear cookies in browser
# Or test with curl:
curl -c cookies.txt https://yourdomain.com/auth/google
```

### 3. "Invalid Authorization Code" Error

**Problem**: Code exchange fails

**Solutions**:
- Authorization codes are single-use and expire quickly
- Ensure you're not reusing codes
- Check system time is synchronized

### 4. User Info Not Retrieved

**Problem**: Token exchange succeeds but user data fails

**Solutions**:
- Verify access token is valid
- Check Google+ API or People API is enabled
- Ensure network can reach `googleapis.com`

```bash
# Test API access
curl "https://www.googleapis.com/oauth2/v2/userinfo?access_token=YOUR_TOKEN"
```

### 5. ngrok URL Changes

**Problem**: ngrok free tier assigns random URLs

**Solutions**:
- Use ngrok paid tier for custom subdomain
- Or update Google Console each session
- Or use localtunnel alternative:

```bash
# Alternative: localtunnel
npx localtunnel --port 8888 --subdomain my-app
```

### 6. CORS Errors

**Problem**: Frontend can't access callback

**Solutions**:
- OAuth flow happens in browser, not AJAX
- Use direct redirect or popup window
- Don't use fetch for OAuth initiation

### 7. Cookie Issues

**Problem**: State cookie not set/read

**Solutions**:
- Check cookie domain settings
- Ensure third-party cookies enabled (for popup flow)
- Use sameSite= lax or none

```go
c.Cookie(&fiber.Cookie{
  Name:     "oauth_state",
  Value:    state,
  MaxAge:   30,
  HTTPOnly: true,
  Secure:   true, // HTTPS only
  SameSite: "lax",
})
```

## Production Checklist

Before deploying OAuth2 to production:

- [ ] Use production Google Cloud Console project
- [ ] Set production redirect URL (https://yourdomain.com/auth/google-callback)
- [ ] Enable HTTPS on your server
- [ ] Set secure cookie flags (HTTPOnly, Secure, SameSite)
- [ ] Implement proper error handling and logging
- [ ] Add rate limiting to OAuth endpoints
- [ ] Monitor OAuth callback failures
- [ ] Set up email domain verification (Google requirement)
- [ ] Complete OAuth consent screen verification
- [ ] Test OAuth flow end-to-end in production
- [ ] Document OAuth flow in your user documentation

## Advanced Configuration

### Custom Scopes

To request additional permissions:

```go
// internal/adapter/oauth/google.go
var SCOPES = []string{
    "profile",
    "email",
    "https://www.googleapis.com/auth/calendar.readonly",
}
```

### Multiple OAuth Providers

Add GitHub, Facebook, or other providers:

```go
// Create new adapter in internal/adapter/oauth/github.go
type GitHubAdapterImpl struct {
    Conf   *config.Config
    OAuth2 *oauth2.Config
}

func (g *GitHubAdapterImpl) Startup() error {
    g.OAuth2 = &oauth2.Config{
        RedirectURL:  g.Conf.OAuth2.RedirectURL,
        ClientID:     g.Conf.OAuth2.GitHubClientID,
        ClientSecret: g.Conf.OAuth2.GitHubClientSecret,
        Scopes:       []string{"user:email"},
        Endpoint:     github.Endpoint,
    }
    return nil
}
```

### Custom User Mapping

Customize how Google user data maps to your user entity:

```go
// internal/application/service/user_service.go
func (u *UserServiceImpl) CreateGoogleUser(ctx context.Context, req *model.CreateGoogleUserRequest) (*domain.User, error) {
    // Custom logic for OAuth users
    user := &domain.User{
        Name:         req.Name,
        Email:        req.Email,
        Password:     "", // No password for OAuth users
        Provider:     "google",
        ProviderID:   req.ID,
        EmailVerified: true, // Google verified
    }
    // ...
}
```

## See Also

- [Setting Up Authentication](./Setting-Up-Authentication.md) - JWT-based authentication setup
- [Adding New Features](./Adding-New-Features.md) - Adding new OAuth providers
- [API Reference](../Reference/API-Reference.md) - Complete endpoint documentation
- [Security Best Practices](../Best-Practices/Security.md) - Production security guidelines
- [Google OAuth2 Documentation](https://developers.google.com/identity/protocols/oauth2)
- [Fiber Framework Documentation](https://docs.gofiber.io/)

---

**Need Help?**
- Check the [Troubleshooting Guide](../Getting-Started/Troubleshooting.md)
- Review [Common Issues](#common-issues) above
- Open an issue on GitHub
