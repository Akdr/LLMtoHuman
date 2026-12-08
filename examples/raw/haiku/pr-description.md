## Fix race condition in session token refresh

Fixes AUTH-212.

### Problem

When two browser tabs refresh the session token at the same moment, each refresh invalidates the other. The losing tab's token is revoked, and the user is logged out.

### Change

Token refreshes now go through a lock shared across tabs, using the `BroadcastChannel` API:

- Only one tab performs the refresh at a time.
- Other tabs wait and receive the new token when the refresh completes, rather than issuing their own refresh request.

### Testing

- **4 unit tests** covering lock acquisition, waiting tabs receiving the new token, lock release on success and on failure, and behavior when a tab closes mid-refresh.
- **1 Playwright test** that opens two tabs, forces both to refresh simultaneously, and verifies that both remain logged in.

### Notes

- No database migration is required.
- Reviewers: please pay particular attention to the lock release path when a refresh fails or the owning tab is closed, since a stuck lock would block all tabs from refreshing.
