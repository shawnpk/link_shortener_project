# Authentication Guidelines

## Overview

This application uses **Clerk** for all authentication and user management. No other authentication methods should be implemented.

## Core Principles

1. **Clerk Only**: All authentication functionality must use Clerk's SDK and components
2. **No Custom Auth**: Do not implement custom JWT, sessions, or authentication logic
3. **Modal Sign-In/Sign-Up**: Always launch Clerk authentication as modals, not separate pages
4. **Protected Routes**: Use Clerk's route protection mechanisms

## Route Protection

### Protected Routes

- `/dashboard` - Requires user to be logged in
- Any route under `/dashboard/*` should also be protected

### Redirects

- **Logged-in users on homepage**: Redirect to `/dashboard`
- **Non-authenticated users on protected routes**: Show Clerk sign-in modal

## Implementation Requirements

### Frontend (React)

```typescript
// Use Clerk's React components and hooks
import { 
  ClerkProvider, 
  SignIn, 
  SignUp, 
  useUser, 
  useAuth,
  RedirectToSignIn 
} from '@clerk/clerk-react';

// Check authentication status
const { isSignedIn, user } = useUser();
const { signOut } = useAuth();
```

### Route Protection Pattern

```typescript
// Protect dashboard routes
if (!isSignedIn && location.pathname.startsWith('/dashboard')) {
  // Redirect to sign-in modal
  return <RedirectToSignIn />;
}

// Redirect logged-in users from homepage
if (isSignedIn && location.pathname === '/') {
  return <Navigate to="/dashboard" />;
}
```

### Modal Configuration

```typescript
// Sign-in and sign-up should always be modals
<SignIn 
  routing="virtual"
  appearance={{
    // Modal styling
  }}
/>

<SignUp 
  routing="virtual"
  appearance={{
    // Modal styling
  }}
/>
```

## Backend Integration

### Middleware

```typescript
// Use Clerk's Express middleware for API protection
import { ClerkExpressRequireAuth } from '@clerk/clerk-sdk-node';

// Protect API routes
app.use('/api/protected', ClerkExpressRequireAuth(), protectedRoutes);
```

### User Identification

```typescript
// Access authenticated user in protected routes
const userId = req.auth.userId;
const user = req.auth.user;
```

## Environment Variables

Required Clerk environment variables:

```env
# Frontend
VITE_CLERK_PUBLISHABLE_KEY=pk_...

# Backend
CLERK_SECRET_KEY=sk_...
CLERK_PUBLISHABLE_KEY=pk_...
```

## Don'ts

❌ Do NOT implement:
- Custom JWT generation or validation
- Custom session management
- Password hashing or storage
- Email verification logic
- OAuth integration (use Clerk's built-in providers)
- Custom authentication middleware (except Clerk's)

## Do's

✅ Always:
- Use Clerk's pre-built components and hooks
- Rely on Clerk for user data and session management
- Use Clerk's webhook system for user events
- Test authentication flows with Clerk's development mode
- Follow Clerk's security best practices

## Common Patterns

### Check if User is Logged In

```typescript
const { isSignedIn } = useUser();

if (isSignedIn) {
  // User is authenticated
}
```

### Get Current User Data

```typescript
const { user } = useUser();

console.log(user?.emailAddress);
console.log(user?.firstName);
```

### Sign Out

```typescript
const { signOut } = useAuth();

await signOut();
```

### Protect Component

```typescript
import { SignedIn, SignedOut } from '@clerk/clerk-react';

<SignedIn>
  {/* Only visible when signed in */}
  <DashboardContent />
</SignedIn>

<SignedOut>
  {/* Only visible when signed out */}
  <LandingPage />
</SignedOut>
```

## Testing

- Test sign-in/sign-up modal behavior
- Verify protected route redirects
- Test homepage redirect for authenticated users
- Verify sign-out functionality
- Test API route protection

## Resources

- [Clerk React Documentation](https://clerk.com/docs/quickstarts/react)
- [Clerk Express Documentation](https://clerk.com/docs/backend-requests/handling/nodejs)
