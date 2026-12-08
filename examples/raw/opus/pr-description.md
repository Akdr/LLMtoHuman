```markdown
## Fix race condition in session token refresh across browser tabs

Fixes AUTH-212

### Problem

When two browser tabs refreshed the session token at the same moment, each refresh invalidated the token issued to the other tab. The user was then logged out.

### Solution

Token refresh is now guarded by a lock shared across tabs, coordinated through the [BroadcastChannel API](https://developer.mozilla.org/en-US/docs/Web/API/BroadcastChannel).

- Only one tab acquires the lock and performs the refresh.
- The other tabs wait, then use the new token broadcast by the tab that refreshed.

So only one refresh request reaches the server at a time, and the tabs no longer invalidate each other's tokens.

### Testing

- **Unit tests:** 4 new tests covering the cross-tab lock and refresh coordination.
- **E2E (Playwright):** 1 new test that opens two tabs, triggers a refresh in both at the same time, and checks that the user stays logged in.

### Deployment notes

- No database migration.
```
