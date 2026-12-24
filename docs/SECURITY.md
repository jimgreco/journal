# Threat model: Journal

Draft from the Privacy model in `README.md`. Jim owns the "accepted" list; correct it.

## What is worth protecting

1. Entry text, mood and tags.
2. `JOURNAL_DATA_KEYS`. Whoever holds a key and the database can read every entry; losing the keys loses every entry.
3. Session tokens (Keychain, this device only, while unlocked) and `SESSION_SECRET`.
4. The weekly-summary token (SHA-256 stored).

## Where data lives

| Where | What | Protection |
|---|---|---|
| iPhone | entries, their photos and the outbox | complete file protection, excluded from backups, Face ID or passcode lock, app-switcher cover |
| Microphone | nothing stored | on-device speech models; audio held in memory until Stop, never written or uploaded |
| Server database | ciphertext of text, mood, tags and photos; date, source, private flag in the clear | AES-256-GCM, key only in the runtime environment, bound to user and entry id (a photo to user and photo id) |
| Weekly review | non-private entries of one week, plus counts | own read-only token; private entries never decrypted |

## Threats we defend against

- A stolen database or backup: it holds ciphertext only.
- Swapping ciphertext between entries or users: each is bound to its user and entry id.
- Anyone else signing in: `ALLOWED_EMAILS` or `ALLOWED_APPLE_SUBS` is required in production; Apple and Google identity tokens are verified against their audiences.
- Someone holding the unlocked phone briefly: the app has its own Face ID lock and hides content in the switcher.
- A stolen summary token: it reads one week of non-private entries and nothing else; the route is a 404 until configured.
- Brute force: rate limits keyed on the real client IP (`TRUST_PROXY_HOPS`).
- Debug switches in release: `JOURNAL_DEV_SIGNIN`, **Local dev sign in** and `-JournalSkipLock` are debug only.

## Accepted, by decision

- A compromised running server can read entries as they pass through, since the key is in its environment. This is not end-to-end encryption.
- Dates, the private flag and the source of each entry are stored in the clear.
- Non-private entry text is sent to the weekly review and on to the Anthropic API for the narrative.
- The Whisper model is downloaded once from Hugging Face.
- The repository is public.

## Rules for changes

- No new plaintext column that reveals content. If metadata must be added, list it here.
- Never log request bodies.
- Key rotation must keep old keys able to decrypt.
