**Title:** Fix session token refresh race condition across tabs

## Summary

Fixes a race condition in session token refresh that logged users out when they had multiple tabs open.

Fixes AUTH-212.

## Problem

When two browser tabs refreshed the session token at the same moment, each refresh invalidated the other's token. Both tabs ended up holding invalid tokens, and the user was logged out.

## Solution

Token refresh is now coordinated by a lock shared across tabs using the BroadcastChannel API. Only one tab performs the refresh, while the others wait and pick up the new token once it is available.

## Testing

- Added 4 unit tests covering the refresh lock.
- Added 1 Playwright test that opens two tabs and triggers a simultaneous refresh.

## Notes

- No database migration required.
