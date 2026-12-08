# Fix session token refresh race across browser tabs

Fixes AUTH-212

## Problem

When two browser tabs refresh the session token at the same moment, each refresh invalidates the token the other one obtained. The result is that the user is unexpectedly logged out.

## Solution

Token refresh is now guarded by a lock shared across tabs, built on the BroadcastChannel API. Only one tab performs the refresh. The other tabs wait for it to finish and then use the new token instead of issuing their own refresh request.

## Testing

- Added 4 unit tests covering the cross-tab lock behavior.
- Added 1 Playwright test that opens two tabs and triggers a simultaneous refresh, verifying the user stays logged in.

## Notes

- No database migration is required.
