# Authentication Guidelines - Clerk Integration

## Overview

This application uses **Clerk** as the exclusive authentication provider. NO other authentication methods should be implemented or used.

## Core Principles

1. **Clerk is the Single Source of Truth**: All authentication, user management, and session handling must go through Clerk
2. **Protected Routes**: The `/dashboard` page requires authentication
3. **Authentication Redirects**: Logged-in users accessing the homepage should be redirected to `/dashboard`
4. **Modal Authentication**: Sign-in and sign-up flows should always launch as modals, not full-page redirects

## Frontend Implementation

### Installation

```bash
npm install @clerk/clerk-react
```

### Setup

Wrap your application with `ClerkProvider` in your main entry point:

```typescript
// src/main.tsx
import { ClerkProvider } from '@clerk/clerk-react';

const PUBLISHABLE_KEY = import.meta.env.VITE_CLERK_PUBLISHABLE_KEY;

if (!PUBLISHABLE_KEY) {
  throw new Error('Missing Publishable Key');
}

ReactDOM.createRoot(document.getElementById('root')!).render(
  <React.StrictMode>
    <ClerkProvider publishableKey={PUBLISHABLE_KEY}>
      <App />
    </ClerkProvider>
  </React.StrictMode>
);
```

### Protected Routes

Use Clerk's built-in components to protect routes:

```typescript
// src/App.tsx
import { SignedIn, SignedOut, RedirectToSignIn } from '@clerk/clerk-react';
import { BrowserRouter, Routes, Route, Navigate } from 'react-router-dom';

function App() {
  return (
    <BrowserRouter>
      <Routes>
        {/* Public route with redirect logic */}
        <Route path="/" element={<HomePageWithRedirect />} />
        
        {/* Protected dashboard route */}
        <Route
          path="/dashboard"
          element={
            <>
              <SignedIn>
                <Dashboard />
              </SignedIn>
              <SignedOut>
                <RedirectToSignIn />
              </SignedOut>
            </>
          }
        />
      </Routes>
    </BrowserRouter>
  );
}
```

### Homepage Redirect Logic

```typescript
// src/pages/HomePage.tsx
import { useAuth } from '@clerk/clerk-react';
import { Navigate } from 'react-router-dom';

function HomePageWithRedirect() {
  const { isSignedIn, isLoaded } = useAuth();

  // Wait for auth to load
  if (!isLoaded) {
    return <div>Loading...</div>;
  }

  // Redirect authenticated users to dashboard
  if (isSignedIn) {
    return <Navigate to="/dashboard" replace />;
  }

  return <HomePage />;
}
```

### Modal Sign-In/Sign-Up

Always use modal mode for authentication flows:

```typescript
// src/components/AuthButtons.tsx
import { useClerk } from '@clerk/clerk-react';

function AuthButtons() {
  const { openSignIn, openSignUp } = useClerk();

  return (
    <div>
      <button
        onClick={() => openSignIn({
          redirectUrl: '/dashboard',
          appearance: {
            elements: {
              rootBox: 'mx-auto',
              card: 'shadow-lg'
            }
          }
        })}
      >
        Sign In
      </button>
      
      <button
        onClick={() => openSignUp({
          redirectUrl: '/dashboard',
          appearance: {
            elements: {
              rootBox: 'mx-auto',
              card: 'shadow-lg'
            }
          }
        })}
      >
        Sign Up
      </button>
    </div>
  );
}
```

**NEVER use these components** (they create full-page redirects):
- `<SignIn />` component
- `<SignUp />` component

**ALWAYS use these methods** instead:
- `openSignIn()` from `useClerk()` hook
- `openSignUp()` from `useClerk()` hook

### User Information

Access user data through Clerk hooks:

```typescript
import { useUser } from '@clerk/clerk-react';

function UserProfile() {
  const { isLoaded, isSignedIn, user } = useUser();

  if (!isLoaded || !isSignedIn) {
    return null;
  }

  return (
    <div>
      <p>Welcome, {user.firstName}!</p>
      <p>Email: {user.primaryEmailAddress?.emailAddress}</p>
      <p>User ID: {user.id}</p>
    </div>
  );
}
```

### Sign Out

```typescript
import { useClerk } from '@clerk/clerk-react';

function SignOutButton() {
  const { signOut } = useClerk();

  return (
    <button onClick={() => signOut({ redirectUrl: '/' })}>
      Sign Out
    </button>
  );
}
```

## Backend Integration

### Installation

```bash
npm install @clerk/clerk-sdk-node
```

### Middleware Setup

Create authentication middleware to verify Clerk session tokens:

```typescript
// backend/src/middleware/auth.middleware.ts
import { Request, Response, NextFunction } from 'express';
import { clerkClient } from '@clerk/clerk-sdk-node';

export interface AuthRequest extends Request {
  userId?: string;
  user?: any;
}

export async function requireAuth(
  req: AuthRequest,
  res: Response,
  next: NextFunction
) {
  try {
    const sessionToken = req.headers.authorization?.replace('Bearer ', '');

    if (!sessionToken) {
      return res.status(401).json({ error: 'Unauthorized - No token provided' });
    }

    // Verify the session token with Clerk
    const session = await clerkClient.sessions.verifySession(
      sessionToken,
      req.headers.authorization as string
    );

    if (!session) {
      return res.status(401).json({ error: 'Unauthorized - Invalid session' });
    }

    // Attach user ID to request
    req.userId = session.userId;
    
    // Optionally fetch full user data
    req.user = await clerkClient.users.getUser(session.userId);

    next();
  } catch (error) {
    console.error('Auth middleware error:', error);
    return res.status(401).json({ error: 'Unauthorized - Authentication failed' });
  }
}
```

### Protecting API Routes

Apply middleware to protected routes:

```typescript
// backend/src/routes/links.routes.ts
import { Router } from 'express';
import { requireAuth } from '../middleware/auth.middleware';
import { createLink, getUserLinks } from '../controllers/links.controller';

const router = Router();

// All link routes require authentication
router.use(requireAuth);

router.post('/', createLink);
router.get('/', getUserLinks);

export default router;
```

### Frontend API Calls with Auth

Always include Clerk session token in API requests:

```typescript
// src/services/api.ts
import { useAuth } from '@clerk/clerk-react';

export function useAuthenticatedFetch() {
  const { getToken } = useAuth();

  return async (url: string, options: RequestInit = {}) => {
    const token = await getToken();

    return fetch(url, {
      ...options,
      headers: {
        ...options.headers,
        Authorization: `Bearer ${token}`,
        'Content-Type': 'application/json',
      },
    });
  };
}

// Usage example
function CreateLinkComponent() {
  const authenticatedFetch = useAuthenticatedFetch();

  const createLink = async (url: string) => {
    const response = await authenticatedFetch('/api/links', {
      method: 'POST',
      body: JSON.stringify({ url }),
    });
    
    return response.json();
  };

  // ... rest of component
}
```

## Environment Variables

### Frontend (.env)

```
VITE_CLERK_PUBLISHABLE_KEY=pk_test_...
```

### Backend (.env)

```
CLERK_SECRET_KEY=sk_test_...
CLERK_PUBLISHABLE_KEY=pk_test_...
```

## Database Integration

Store Clerk user IDs in your database:

```prisma
// prisma/schema.prisma
model User {
  id        String   @id @default(cuid())
  clerkId   String   @unique  // Clerk user ID
  email     String   @unique
  createdAt DateTime @default(now())
  links     Link[]
}

model Link {
  id        String   @id @default(cuid())
  shortCode String   @unique
  url       String
  userId    String   // References User.clerkId
  user      User     @relation(fields: [userId], references: [clerkId])
  createdAt DateTime @default(now())
}
```

## Common Patterns

### Creating User Records

When a user first authenticates, create their database record:

```typescript
// backend/src/services/user.service.ts
import { prisma } from '../config/database';

export async function ensureUserExists(clerkId: string, email: string) {
  const user = await prisma.user.findUnique({
    where: { clerkId }
  });

  if (!user) {
    return await prisma.user.create({
      data: {
        clerkId,
        email,
      }
    });
  }

  return user;
}
```

### Webhooks for User Sync

Set up Clerk webhooks to sync user data:

```typescript
// backend/src/routes/webhooks.routes.ts
import { Router } from 'express';
import { Webhook } from 'svix';

const router = Router();

router.post('/clerk', async (req, res) => {
  const WEBHOOK_SECRET = process.env.CLERK_WEBHOOK_SECRET;
  
  if (!WEBHOOK_SECRET) {
    throw new Error('Missing webhook secret');
  }

  const wh = new Webhook(WEBHOOK_SECRET);
  const payload = req.body;
  const headers = req.headers;

  let evt;
  try {
    evt = wh.verify(JSON.stringify(payload), headers as any);
  } catch (err) {
    return res.status(400).json({ error: 'Invalid webhook signature' });
  }

  // Handle different event types
  const eventType = evt.type;

  if (eventType === 'user.created') {
    const { id, email_addresses } = evt.data;
    await prisma.user.create({
      data: {
        clerkId: id,
        email: email_addresses[0].email_address,
      }
    });
  }

  return res.status(200).json({ success: true });
});

export default router;
```

## Security Best Practices

1. **Never store passwords**: Clerk handles all password management
2. **Always verify tokens**: Use Clerk's SDK to verify session tokens on the backend
3. **Use HTTPS**: Ensure all API calls use HTTPS in production
4. **Keep secrets secure**: Never commit Clerk secrets to version control
5. **Validate user IDs**: Always verify that the authenticated user matches the resource owner

## Testing

### Frontend Testing

```typescript
// Mock Clerk hooks in tests
jest.mock('@clerk/clerk-react', () => ({
  useAuth: () => ({
    isLoaded: true,
    isSignedIn: true,
    userId: 'test-user-id',
    getToken: async () => 'mock-token',
  }),
  useUser: () => ({
    isLoaded: true,
    isSignedIn: true,
    user: {
      id: 'test-user-id',
      firstName: 'Test',
      primaryEmailAddress: { emailAddress: 'test@example.com' },
    },
  }),
}));
```

### Backend Testing

```typescript
// Mock Clerk client in tests
jest.mock('@clerk/clerk-sdk-node', () => ({
  clerkClient: {
    sessions: {
      verifySession: jest.fn().mockResolvedValue({ userId: 'test-user-id' }),
    },
    users: {
      getUser: jest.fn().mockResolvedValue({ id: 'test-user-id' }),
    },
  },
}));
```

## Troubleshooting

### Common Issues

1. **"Missing Publishable Key" error**: Ensure environment variables are loaded correctly
2. **Infinite redirects**: Check that protected route logic doesn't create loops
3. **401 Unauthorized**: Verify token is being sent correctly in Authorization header
4. **Modal not opening**: Ensure you're using `openSignIn()`/`openSignUp()` methods, not components

## Resources

- [Clerk Documentation](https://clerk.com/docs)
- [Clerk React SDK](https://clerk.com/docs/references/react/overview)
- [Clerk Node SDK](https://clerk.com/docs/references/nodejs/overview)
- [Clerk Webhooks](https://clerk.com/docs/integrations/webhooks/overview)

## Prohibited Practices

❌ **DO NOT**:
- Implement custom JWT authentication
- Use session cookies or local storage for auth tokens
- Create custom login/signup forms
- Store passwords in the database
- Use any authentication library other than Clerk
- Use `<SignIn />` or `<SignUp />` components (creates full-page redirects)

✅ **DO**:
- Always use Clerk for authentication
- Use Clerk's provided hooks and methods
- Store only Clerk user IDs in your database
- Verify tokens on the backend
- Use `openSignIn()` and `openSignUp()` for modal authentication
- Redirect authenticated users from homepage to dashboard
- Protect the `/dashboard` route
