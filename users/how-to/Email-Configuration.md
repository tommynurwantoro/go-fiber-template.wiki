# Email Configuration

🟢 **Beginner** | 🎯 **10 minutes**

## Overview

Email functionality is essential for user authentication and account management in your Go Fiber Template application. The email system supports:

- **Password Reset Emails**: Allow users to securely reset their passwords
- **Email Verification**: Verify user email addresses during registration
- **Generic Email Sending**: Send custom emails for any purpose

The email adapter uses the `gopkg.in/gomail.v2` library to send emails through any SMTP-compliant email service, giving you flexibility to choose from various providers like Gmail, SendGrid, Mailgun, AWS SES, and more.

## Prerequisites

Before configuring email, ensure you have:

1. A working email service account (Gmail, SendGrid, Mailgun, AWS SES, etc.)
2. SMTP credentials from your email provider
3. The sender email address ready
4. Basic understanding of YAML configuration files

## SMTP Configuration

### Config File Setup

The SMTP configuration is located in `config.yaml`. Update the `smtp` section with your provider's credentials:

```yaml
smtp:
  host: "smtp.example.com"        # SMTP server hostname
  port: 587                        # SMTP port (587 for TLS, 465 for SSL)
  username: "your-email@example.com"
  password: "your-app-password"
  from: "noreply@yourapp.com"      # Default sender email address
```

### Environment Variables Setup

For security, override SMTP settings using environment variables in your `.env` file:

```env
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USERNAME=your-email@example.com
SMTP_PASSWORD=your-app-password
SMTP_FROM=noreply@yourapp.com
```

**Important**: Never commit SMTP credentials to version control. Always use environment variables for sensitive data.

### Configuration Fields

| Field | Type | Description | Example |
|-------|------|-------------|---------|
| `smtp.host` | string | SMTP server hostname | `smtp.gmail.com` |
| `smtp.port` | integer | SMTP server port | `587` (TLS) or `465` (SSL) |
| `smtp.username` | string | SMTP authentication username | `user@gmail.com` |
| `smtp.password` | string | SMTP authentication password | `app-specific-password` |
| `smtp.from` | string | Default sender email address | `noreply@yourapp.com` |

## Email Provider Setup

### Gmail Setup

Gmail requires an **App Password** for SMTP authentication. Regular passwords won't work.

1. **Enable 2-Factor Authentication**:
   - Go to [Google Account Settings](https://myaccount.google.com/security)
   - Enable "2-Step Verification"

2. **Generate App Password**:
   - Go to [App Passwords](https://myaccount.google.com/apppasswords)
   - Select "Mail" and your computer
   - Click "Generate"
   - Copy the 16-character password (use this as `smtp.password`)

3. **Configure YAML**:
   ```yaml
   smtp:
     host: "smtp.gmail.com"
     port: 587
     username: "your-email@gmail.com"
     password: "your-16-char-app-password"
     from: "your-email@gmail.com"
   ```

**Note**: Gmail has daily sending limits (500 emails/day for free accounts). Consider using a transactional email service for production.

### SendGrid Setup

SendGrid offers a free tier (100 emails/day) and excellent deliverability.

1. **Create SendGrid Account**:
   - Sign up at [sendgrid.com](https://sendgrid.com/)
   - Verify your sender email address

2. **Generate API Key**:
   - Go to Settings → API Keys
   - Create API Key with "Mail Send" permissions
   - Copy the API key

3. **Configure YAML**:
   ```yaml
   smtp:
     host: "smtp.sendgrid.net"
     port: 587
     username: "apikey"                    # Literal string "apikey"
     password: "SG.your-api-key-here"
     from: "noreply@yourapp.com"
   ```

**Note**: SendGrid username is always the literal string `"apikey"`.

### Mailgun Setup

Mailgun provides 5,000 free emails per month.

1. **Create Mailgun Account**:
   - Sign up at [mailgun.com](https://www.mailgun.com/)
   - Verify your domain

2. **Get SMTP Credentials**:
   - Go to Settings → Domain Settings
   - Find SMTP credentials in the "Sending" section

3. **Configure YAML**:
   ```yaml
   smtp:
     host: "smtp.mailgun.org"
     port: 587
     username: "postmaster@mg.yourdomain.com"
     password: "your-mailgun-password"
     from: "noreply@mg.yourdomain.com"
   ```

### AWS SES Setup

Amazon SES is cost-effective for high-volume email sending.

1. **Verify Email Addresses**:
   - Go to AWS Console → Amazon SES
   - Verify your sender email addresses in "Verified Identities"

2. **Create SMTP Credentials**:
   - Go to SES Settings → SMTP Settings
   - Click "Create SMTP Credentials"
   - Save the credentials (shown only once!)

3. **Configure YAML**:
   ```yaml
   smtp:
     host: "email-smtp.us-east-1.amazonaws.com"  # Use your region
     port: 587
     username: "AKIA...your-smtp-username"
     password: "your-smtp-password"
     from: "verified-email@example.com"
   ```

**Note**: AWS SES starts in sandbox mode. You must verify all recipient email addresses or request production access.

## Customizing Email Templates

Email templates are defined in `internal/adapter/email/email.go`. You'll need to customize the URLs to match your front-end application.

### Reset Password Email

Edit the `SendResetPasswordEmail` function:

```go
func (a *EmailAdapterImpl) SendResetPasswordEmail(to, token string) error {
    subject := "Reset password"

    // TODO: replace this url with the link to the reset password page of your front-end app
    resetPasswordURL := fmt.Sprintf("http://link-to-app/reset-password?token=%s", token)

    body := fmt.Sprintf(`Dear user,

To reset your password, click on this link: %s

If you did not request any password resets, then ignore this email.`, resetPasswordURL)
    return a.SendEmail(to, subject, body)
}
```

**Replace**: `"http://link-to-app/reset-password?token=%s"` with your actual front-end URL:
```go
resetPasswordURL := fmt.Sprintf("https://yourapp.com/auth/reset-password?token=%s", token)
```

### Email Verification Email

Edit the `SendVerificationEmail` function:

```go
func (a *EmailAdapterImpl) SendVerificationEmail(to, token string) error {
    subject := "Email Verification"

    // TODO: replace this url with the link to the email verification page of your front-end app
    verificationEmailURL := fmt.Sprintf("http://link-to-app/verify-email?token=%s", token)

    body := fmt.Sprintf(`Dear user,

To verify your email, click on this link: %s

If you did not create an account, then ignore this email.`, verificationEmailURL)
    return a.SendEmail(to, subject, body)
}
```

**Replace**: `"http://link-to-app/verify-email?token=%s"` with your actual front-end URL:
```go
verificationEmailURL := fmt.Sprintf("https://yourapp.com/auth/verify-email?token=%s", token)
```

### Custom Email Templates

You can create custom email templates by using the `SendEmail` method directly:

```go
func (a *EmailAdapterImpl) SendWelcomeEmail(to, username string) error {
    subject := "Welcome to Our App!"
    body := fmt.Sprintf(`Hello %s,

Welcome to Our App! We're excited to have you on board.

Best regards,
The Team`, username)
    return a.SendEmail(to, subject, body)
}
```

## Email Integration with Authentication Handlers

The email adapter is integrated with the authentication handlers through dependency injection. Here's how emails are triggered in the authentication flow:

### Authentication Flow Overview

```
Handler → Service → Email Adapter
   ↓         ↓            ↓
 HTTP    Business      SMTP
Request    Logic      Sending
```

### Email Trigger Points

Emails are sent at these specific points in the authentication flow:

1. **Forgot Password** (`POST /auth/forgot-password`):
   - Handler: `AuthHandlerImpl.ForgotPassword()`
   - Flow: Validates user → Generates reset token → Sends email
   - Email: `SendResetPasswordEmail(to, token)`

2. **Send Verification Email** (`POST /auth/send-verification-email`):
   - Handler: `AuthHandlerImpl.SendVerificationEmail()`
   - Flow: Gets authenticated user → Generates verification token → Sends email
   - Email: `SendVerificationEmail(userID, token)`
   - Requires: Bearer token in Authorization header

3. **Reset Password** (`POST /auth/reset-password`):
   - Handler: `AuthHandlerImpl.ResetPassword()`
   - Flow: Validates token → Updates password → No email (confirmation only)
   - Email: None (user sees success response)

4. **Verify Email** (`POST /auth/verify-email`):
   - Handler: `AuthHandlerImpl.VerifyEmail()`
   - Flow: Validates token → Marks email as verified → No email
   - Email: None (user sees success response)

### Handler Integration Example

From `internal/application/handler/auth_handler.go`:

```go
func (a *AuthHandlerImpl) ForgotPassword(c *fiber.Ctx) error {
    req := new(model.ForgotPasswordRequest)

    if err := c.BodyParser(req); err != nil {
        return fiber.NewError(fiber.StatusBadRequest, "Invalid request body")
    }

    // Generate reset password token
    resetPasswordToken, err := a.TokenService.GenerateResetPasswordToken(c.Context(), req)
    if err != nil {
        return err
    }

    // Send email using the email adapter
    if sendErr := a.EmailAdapter.SendResetPasswordEmail(req.Email, resetPasswordToken.Token); sendErr != nil {
        return sendErr
    }

    return c.Status(fiber.StatusOK).
        JSON(formatter.NewSuccessResponse(formatter.Success, "Reset password email sent successfully", nil))
}
```

### Testing Email Configuration

### Manual Testing with Application Endpoints

Test email sending through the actual application endpoints:

1. **Start the application**:
   ```bash
   make start
   ```

2. **Test Forgot Password Flow**:
   ```bash
   curl -X POST http://localhost:8888/v1/auth/forgot-password \
     -H "Content-Type: application/json" \
     -d '{
       "email": "test@example.com",
       "password": "CurrentPassword123!"
     }'
   ```
   - Expected: `"Reset password email sent successfully"`
   - Check your email inbox for the reset link

3. **Test Email Verification Flow**:
   ```bash
   curl -X POST http://localhost:8888/v1/auth/send-verification-email \
     -H "Content-Type: application/json" \
     -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
     -d '{}'
   ```
   - Expected: `"Verification email sent successfully"`
   - Check your email inbox for the verification link

### Manual Testing with Standalone Script

For isolated email testing without running the full application:

Create `test_email.go`:

```go
package main

import (
    "app/config"
    "app/internal/adapter/email"
    "fmt"
)

func main() {
    // Load configuration
    cfg := config.LoadConfig()

    // Initialize email adapter
    emailAdapter := &email.EmailAdapterImpl{
        Conf: cfg,
    }

    // Initialize the dialer
    if err := emailAdapter.Startup(); err != nil {
        fmt.Printf("Failed to initialize email adapter: %v\n", err)
        return
    }
    defer emailAdapter.Shutdown()

    // Test basic email sending
    err := emailAdapter.SendEmail(
        "test@example.com",
        "Test Email",
        "This is a test email from Go Fiber Template.",
    )

    if err != nil {
        fmt.Printf("Failed to send email: %v\n", err)
        return
    }

    fmt.Println("✓ Email sent successfully!")

    // Test reset password email
    err = emailAdapter.SendResetPasswordEmail("test@example.com", "test-token-123")
    if err != nil {
        fmt.Printf("Failed to send reset password email: %v\n", err)
        return
    }

    fmt.Println("✓ Reset password email sent successfully!")

    // Test verification email
    err = emailAdapter.SendVerificationEmail("test@example.com", "verify-token-456")
    if err != nil {
        fmt.Printf("Failed to send verification email: %v\n", err)
        return
    }

    fmt.Println("✓ Verification email sent successfully!")
}
```

Run the test:
```bash
go run test_email.go
```

### Using SMTP Testing Tools

For development, use tools that capture emails without actually sending them:

1. **MailHog**: Docker-based email testing tool
   ```bash
   docker run -p 1025:1025 -p 8025:8025 mailhog/mailhog
   ```

   Configure YAML:
   ```yaml
   smtp:
     host: "localhost"
     port: 1025
     username: ""
     password: ""
     from: "test@example.com"
   ```

   View emails at `http://localhost:8025`

2. **Mailtrap**: Email testing service with a web interface
   - Sign up at [mailtrap.io](https://mailtrap.io/)
   - Use their SMTP credentials in your config
   - View emails in their dashboard

## Security Considerations

### App Passwords vs Regular Passwords

- **Gmail**: Always use App Passwords, never your account password
- **Other Providers**: Check if they require app-specific passwords

### Environment Variables

Always store sensitive credentials in environment variables:

```env
# .env file (NEVER commit this)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USERNAME=your-email@gmail.com
SMTP_PASSWORD=your-app-password
SMTP_FROM=noreply@yourapp.com
```

Add `.env` to your `.gitignore`:

```gitignore
# Environment variables
.env
.env.local
.env.*.local
```

### TLS/SSL Configuration

The adapter uses TLS encryption by default on port 587. For SSL on port 465, ensure your provider supports it:

```yaml
smtp:
  port: 465  # SSL (implicit TLS)
```

### Rate Limiting

Be aware of your email provider's rate limits:

| Provider | Free Tier Limit |
|----------|-----------------|
| Gmail | 500 emails/day |
| SendGrid | 100 emails/day |
| Mailgun | 5,000 emails/month |
| AWS SES | 3,000 emails/day (sandbox) |

### Sender Identity

- Use a verified sender email address
- Set up SPF, DKIM, and DMARC records for your domain
- Avoid using `@gmail.com` or `@yahoo.com` addresses in production

## Common Issues

### Authentication Failed

**Error**: `535 Authentication failed`

**Solutions**:
1. For Gmail: Generate a new App Password
2. For SendGrid: Verify the API key is correct
3. Check username/password are correct
4. Ensure 2FA is enabled on your account (if required)

### Connection Refused

**Error**: `connection refused`

**Solutions**:
1. Verify `smtp.host` is correct
2. Check `smtp.port` (587 for TLS, 465 for SSL)
3. Ensure firewall isn't blocking SMTP ports
4. Try telnet to test connectivity:
   ```bash
   telnet smtp.gmail.com 587
   ```

### Emails Not Delivered

**Error**: No error, but emails not received

**Solutions**:
1. Check spam/junk folders
2. Verify sender email is authenticated
3. Check email provider's sending quota
4. Verify recipient email address is correct
5. Check bounce/backscatter emails in sender inbox

### SSL/TLS Errors

**Error**: `x509: certificate signed by unknown authority`

**Solutions**:
1. Ensure you're using the correct port (587 for TLS, 465 for SSL)
2. Check if your provider requires SSL certificates
3. Verify the hostname matches the certificate

### Timeout Errors

**Error**: `i/o timeout`

**Solutions**:
1. Check network connectivity
2. Increase timeout in the dialer configuration
3. Verify firewall rules allow SMTP traffic

## See Also

- [Setting Up Authentication](./Setting-Up-Authentication.md) - Complete authentication guide
- [Adding New Features](./Adding-New-Features.md) - How to add custom email handlers
- [Database Migrations](./Database-Migrations.md) - Storing email verification tokens
- [OAuth2 Integration](./OAuth2-Integration.md) - Alternative authentication methods

---

**Next Steps**: After configuring email, test the password reset and email verification flows to ensure everything works correctly in your environment.
