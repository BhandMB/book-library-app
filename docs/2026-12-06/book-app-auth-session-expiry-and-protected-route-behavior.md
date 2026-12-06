# Authentication session expiry and protected routes

## Expected behavior
When the session expires, stop protected requests, preserve only safe unsent user input, and direct the user to authenticate again. Do not display private cached data as if the session were still valid.

## Request handling
Handle unauthorized responses centrally. Prevent multiple simultaneous expiry redirects and cancel or ignore stale requests after sign-out.

## Route protection
Client-side route guards improve navigation but do not replace server authorization. Deep links should return the user to the intended route after successful authentication only when that route remains authorized.

## Account switching
Clear user-specific caches and state on sign-out. Ensure data from the previous account cannot appear after another account signs in.

## Tests
Cover expired access token, refresh failure, multiple 401 responses, browser back navigation, deep links, and account switching.