# Security

What is in place today, and what isn't. To report a problem, see [SECURITY.md](../SECURITY.md).

## Accounts

- Sign in with Google or with a password. Passwords are hashed with scrypt and a per-user salt.
- Attempts are limited by email and by network.
- The session cookie is `HttpOnly`, `Secure` and `SameSite`. The database keeps only a hash of the token.
- Changing the password ends other sessions, and a button ends them on demand.
- App sign-in happens in your browser. The code that comes back works once, expires in three minutes and is bound to the device that asked.

## Data

- The user id always comes from the session, never from the request.
- Requests are validated on the server, with size limits.
- The Android notes key opens only notes, and stops working when you sign out.

## AI and connection keys

- Provider keys are encrypted with AES-256-GCM in a cookie that scripts can't read. They aren't stored in the database or sent back to the page.
- MCP keys are random 256-bit values. We store a SHA-256 hash, so we can't show you a key again.
- MCP keys can be revoked at any time and are limited to 600 calls per 15 minutes.

## In the browser

- A content security policy with nonces, HSTS, and protection against framing and content sniffing.
- Requests that change data check where they came from.
- Text from users, documents and models is never inserted as raw HTML.

## Apps

- Mind on Android and the hub run under separate permissions. The hub reaches only an explicit list of native commands.
- The Windows installer verifies the program it carries with SHA-256 before installing it.

## Known gaps

- The builds have no production signature yet. Compare the [SHA-256](install.md#check-the-download-first).
- Data isn't end-to-end encrypted.
- New-sign-in alerts appear inside the app, not by email.
- The sign-up form reveals whether an email already has an account.
- On a shared browser, notes left by someone who switched accounts stay on that device, unencrypted. They aren't shown to the next person, but someone with access to the computer could dig them out.
- There has been no independent external audit. Our own review and tests are not the same thing.
