# Book app authentication session expiry and protected route behavior

## Objective
Make expired sessions predictable and prevent private data from leaking across account changes.

## Expected behavior
When an API request returns an authentication-expiry response, clear invalid credentials, move the client to a signed-out state, and preserve only safe navigation context for a post-login return. Do not repeatedly retry an expired token. Public routes should remain usable.

## Protected routes
Centralize route protection and distinguish loading, authenticated, and unauthenticated states. Avoid briefly rendering protected content while authentication state is unresolved. A client-side route guard improves UX but does not replace server-side authorization.

## Account switching
On sign-out or account change, clear user-scoped caches, pending mutations, and private persisted state. Ensure a late response from the previous session cannot repopulate the new user's cache.

## Acceptance checks
- Expired credentials result in one clear sign-in transition.
- A protected deep link returns to its intended destination after successful login.
- Public pages remain accessible while signed out.
- Account A's cached data is not shown after account B signs in.
- A delayed request from the old session is ignored or safely isolated.

## UX
Show a concise message and a clear sign-in action. Do not expose raw server errors or redirect users in an infinite loop.
