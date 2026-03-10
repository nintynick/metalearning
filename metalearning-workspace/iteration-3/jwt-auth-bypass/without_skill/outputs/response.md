# Fix: JWT Tokens Accepted After Password Change

This is a serious vulnerability -- tokens minted before a password change should be invalidated immediately. The core issue is that your JWT validation likely only checks the token signature and expiration, but has no mechanism to reject tokens issued before the most recent password change.

Here are the fixes, from fastest-to-deploy to most robust:

---

## Fix 1: Add a `password_changed_at` Claim and Validate It (Recommended Quick Fix)

The most straightforward fix is to store when the user last changed their password and embed the token's issued-at time (`iat`), then reject any token issued before the password change.

### Updated `jwt_handler.go`

```go
package auth

import (
	"errors"
	"time"

	"github.com/golang-jwt/jwt/v5"
)

var jwtSecret = []byte("your-secret-key") // Should come from env/config

// Custom claims that include the standard registered claims
type Claims struct {
	UserID string `json:"user_id"`
	Email  string `json:"email"`
	jwt.RegisteredClaims
}

// GenerateToken creates a new JWT with an explicit issued-at timestamp
func GenerateToken(userID, email string) (string, error) {
	now := time.Now()
	claims := Claims{
		UserID: userID,
		Email:  email,
		RegisteredClaims: jwt.RegisteredClaims{
			ExpiresAt: jwt.NewNumericDate(now.Add(24 * time.Hour)),
			IssuedAt:  jwt.NewNumericDate(now),
			NotBefore: jwt.NewNumericDate(now),
			Issuer:    "your-app",
			Subject:   userID,
		},
	}

	token := jwt.NewWithClaims(jwt.SigningMethodHS256, claims)
	return token.SignedString(jwtSecret)
}

// ValidateToken parses and validates the JWT, including checking against password change time
func ValidateToken(tokenString string, passwordChangedAt time.Time) (*Claims, error) {
	token, err := jwt.ParseWithClaims(tokenString, &Claims{}, func(token *jwt.Token) (interface{}, error) {
		// Ensure the signing method is what we expect
		if _, ok := token.Method.(*jwt.SigningMethodHMAC); !ok {
			return nil, errors.New("unexpected signing method")
		}
		return jwtSecret, nil
	})

	if err != nil {
		return nil, err
	}

	claims, ok := token.Claims.(*Claims)
	if !ok || !token.Valid {
		return nil, errors.New("invalid token")
	}

	// CRITICAL FIX: Reject tokens issued before the last password change
	if claims.IssuedAt != nil && !passwordChangedAt.IsZero() {
		if claims.IssuedAt.Time.Before(passwordChangedAt) {
			return nil, errors.New("token invalidated: issued before password change")
		}
	}

	return claims, nil
}
```

### In your auth middleware, fetch the user's `password_changed_at` and pass it in:

```go
func AuthMiddleware(db *sql.DB) func(http.Handler) http.Handler {
	return func(next http.Handler) http.Handler {
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			tokenString := extractToken(r)
			if tokenString == "" {
				http.Error(w, "missing token", http.StatusUnauthorized)
				return
			}

			// First, do a preliminary parse to get the user ID (without full validation)
			parser := jwt.NewParser()
			claims := &Claims{}
			_, _, err := parser.ParseUnverified(tokenString, claims)
			if err != nil {
				http.Error(w, "invalid token", http.StatusUnauthorized)
				return
			}

			// Fetch the password_changed_at from the database
			var passwordChangedAt time.Time
			err = db.QueryRowContext(r.Context(),
				"SELECT password_changed_at FROM users WHERE id = $1",
				claims.UserID,
			).Scan(&passwordChangedAt)
			if err != nil {
				http.Error(w, "user not found", http.StatusUnauthorized)
				return
			}

			// Now do full validation including the password change check
			validatedClaims, err := ValidateToken(tokenString, passwordChangedAt)
			if err != nil {
				http.Error(w, err.Error(), http.StatusUnauthorized)
				return
			}

			ctx := context.WithValue(r.Context(), "user", validatedClaims)
			next.ServeHTTP(w, r.WithContext(ctx))
		})
	}
}
```

### Database migration needed:

```sql
-- Add the column if it doesn't exist
ALTER TABLE users ADD COLUMN IF NOT EXISTS password_changed_at TIMESTAMP WITH TIME ZONE DEFAULT NOW();

-- Set it for existing users
UPDATE users SET password_changed_at = NOW() WHERE password_changed_at IS NULL;
```

### Update your password change handler to set the timestamp:

```go
func ChangePassword(db *sql.DB, userID string, newPasswordHash string) error {
	_, err := db.Exec(
		"UPDATE users SET password_hash = $1, password_changed_at = $2 WHERE id = $3",
		newPasswordHash,
		time.Now(), // This is the critical piece
		userID,
	)
	return err
}
```

---

## Fix 2: Token Versioning (More Robust)

If you want a more general-purpose invalidation mechanism (not just for password changes but also for logout, account compromise, etc.), use a token version/generation counter.

```go
// In your user model / database
// ALTER TABLE users ADD COLUMN token_version INT DEFAULT 0;

type Claims struct {
	UserID       string `json:"user_id"`
	Email        string `json:"email"`
	TokenVersion int    `json:"token_version"`
	jwt.RegisteredClaims
}

func GenerateToken(userID, email string, tokenVersion int) (string, error) {
	now := time.Now()
	claims := Claims{
		UserID:       userID,
		Email:        email,
		TokenVersion: tokenVersion,
		RegisteredClaims: jwt.RegisteredClaims{
			ExpiresAt: jwt.NewNumericDate(now.Add(24 * time.Hour)),
			IssuedAt:  jwt.NewNumericDate(now),
			Issuer:    "your-app",
			Subject:   userID,
		},
	}
	token := jwt.NewWithClaims(jwt.SigningMethodHS256, claims)
	return token.SignedString(jwtSecret)
}

func ValidateToken(tokenString string, currentTokenVersion int) (*Claims, error) {
	token, err := jwt.ParseWithClaims(tokenString, &Claims{}, func(token *jwt.Token) (interface{}, error) {
		if _, ok := token.Method.(*jwt.SigningMethodHMAC); !ok {
			return nil, errors.New("unexpected signing method")
		}
		return jwtSecret, nil
	})
	if err != nil {
		return nil, err
	}

	claims, ok := token.Claims.(*Claims)
	if !ok || !token.Valid {
		return nil, errors.New("invalid token")
	}

	// Reject tokens from older versions
	if claims.TokenVersion != currentTokenVersion {
		return nil, errors.New("token revoked: version mismatch")
	}

	return claims, nil
}
```

Then on password change (or logout-all, or account compromise), just increment the version:

```go
func InvalidateAllTokens(db *sql.DB, userID string) error {
	_, err := db.Exec(
		"UPDATE users SET token_version = token_version + 1 WHERE id = $1",
		userID,
	)
	return err
}
```

---

## Fix 3: Redis Token Blocklist (For Immediate Revocation at Scale)

If you need real-time revocation without a database hit on every request, add a Redis-based blocklist. This is useful when you cannot afford the DB query per request.

```go
package auth

import (
	"context"
	"fmt"
	"time"

	"github.com/redis/go-redis/v9"
)

type TokenBlocklist struct {
	client *redis.Client
}

func NewTokenBlocklist(client *redis.Client) *TokenBlocklist {
	return &TokenBlocklist{client: client}
}

// BlockTokensForUser blocks all tokens issued before the given time
func (b *TokenBlocklist) BlockTokensForUser(ctx context.Context, userID string, before time.Time) error {
	key := fmt.Sprintf("token_blocked_before:%s", userID)
	// Set TTL to match your max token lifetime (e.g., 24h)
	return b.client.Set(ctx, key, before.Unix(), 24*time.Hour).Err()
}

// IsTokenBlocked checks if a token was issued before the block time
func (b *TokenBlocklist) IsTokenBlocked(ctx context.Context, userID string, issuedAt time.Time) (bool, error) {
	key := fmt.Sprintf("token_blocked_before:%s", userID)
	val, err := b.client.Get(ctx, key).Int64()
	if err == redis.Nil {
		return false, nil // No block set
	}
	if err != nil {
		return false, err
	}
	blockedBefore := time.Unix(val, 0)
	return issuedAt.Before(blockedBefore), nil
}
```

Call this in your middleware:

```go
blocked, err := blocklist.IsTokenBlocked(r.Context(), claims.UserID, claims.IssuedAt.Time)
if err != nil {
	// Fail closed -- if Redis is down, reject the token
	http.Error(w, "authentication service unavailable", http.StatusServiceUnavailable)
	return
}
if blocked {
	http.Error(w, "token has been revoked", http.StatusUnauthorized)
	return
}
```

---

## What I Recommend Right Now

Given that this is a **critical active vulnerability**, here is the priority order:

1. **Deploy Fix 1 immediately.** The `password_changed_at` check is the simplest change that directly addresses the reported issue. It requires one DB migration and updates to two code paths (token validation and password change).

2. **Reduce token lifetime.** If your tokens currently have a 24-hour (or longer) expiry, consider reducing this to 15-30 minutes and using refresh tokens. This limits the window of exposure.

3. **Force all existing tokens to be re-issued.** After deploying the fix, you can rotate your JWT signing secret to instantly invalidate every outstanding token, forcing all users to re-authenticate:

```go
// Rotate the secret -- all existing tokens become invalid
// Store this in your config/env, not in code
jwtSecret = []byte("new-rotated-secret-value")
```

4. **Longer term**, implement Fix 2 (token versioning) for a general-purpose revocation mechanism that handles password changes, logout-all, and account compromise scenarios.

---

## Additional Security Hardening

While you are in this code, also verify these:

- **Signing algorithm is pinned**: The `ValidateToken` function above checks `token.Method.(*jwt.SigningMethodHMAC)` -- make sure you are not accepting `alg: none` or unexpected algorithms.
- **Secret is strong**: Use at least 256 bits of entropy for HMAC-SHA256. Generate with `openssl rand -base64 32`.
- **HTTPS only**: Tokens should only be transmitted over TLS.
- **Audit log**: Log all password change events and token validation failures for forensic analysis of this incident.

Let me know if you need help with the middleware integration, the database migration, or testing any of these changes.
