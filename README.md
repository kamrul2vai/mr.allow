# AURORA Authenticator — Strong Edition

Same design as the original AURORA page, rebuilt so nobody can read or crack
your codes from the source.

## What changed (security)

- **No secrets in code.** The old page had the username, password, TOTP secret
  and backup codes written in plain text inside `index.html` in a public repo —
  anyone opening the page source could read them all. This version contains
  none of that.
- **Encrypted vault.** Your accounts and backup codes are encrypted with
  **AES-256-GCM**. The key comes from your password via
  **PBKDF2-HMAC-SHA256, 600,000 iterations**, random 32-byte salt, random IV
  on every save. Only ciphertext is ever stored.
- **Password never stored, never sent.** Decryption happens only in your
  browser tab. Wrong password = decryption fails. Guessing costs ~600k
  PBKDF2 rounds per try, so a strong password (12+ characters, mixed types)
  is practically uncrackable; a weak one is not — the page enforces a minimum.
- **Auto-lock** after 2 minutes idle (1 minute when the tab is hidden),
  growing delay after wrong passwords, strict Content-Security-Policy,
  no external requests at all.

## First use

1. Open the page (must be **HTTPS** or localhost — Web Crypto requirement).
2. First time: choose username + a **new strong password** (do not reuse the
   old one; it was public). This creates your encrypted vault in the browser.
3. **ADD ACCOUNT / BACKUP CODES** → add each account's Base32 TOTP secret and
   your backup codes. Everything is saved encrypted.
4. **EXPORT ENCRYPTED VAULT.JSON** → download the encrypted backup. You may
   commit that `vault.json` next to `index.html` in this repo: the page loads
   it automatically on a new device. It is ciphertext only — safe to store,
   useless without your password.
5. On another device: open the page, it picks up `vault.json`, or use
   *Import vault.json*.

⚠ **Password bhule gele vault ar khulbe na** — there is no recovery, by design.
Keep the exported `vault.json` and remember the password.

⚠ **Old secret rotate koro:** the old TOTP secret and backup codes were in a
public repository. Generate a **new** 2FA secret (and new backup codes) for
that account, then add the new ones here. Encrypting the old secret does not
un-expose it.

## Hosting options

- **Private repo (this one):** code stays private. GitHub Pages from a private
  repo needs GitHub Pro, and the published site is still reachable by URL —
  but it only ever serves ciphertext, so the password is the real lock.
- **Public repo + Pages (free):** also safe for the same reason — page and
  `vault.json` contain no readable secret. The old repo was unsafe because
  secrets were plain text, not because it was public.

Never commit a plain-text secret, password, or backup code to any repo.
