---
name: verify
description: How to check a change to Journal end to end. Use after any code change and before reporting work as done.
---

# Verify Journal

A private journal: SwiftUI iPhone app (`Journal/`) and a Node 22 server (`server/`) that stores only ciphertext. Privacy properties are the product, so verify them, not just the feature.

## 1. Fast checks

```bash
cd server && npm ci && npm test          # memory store
JOURNAL_TEST_DATABASE_URL=postgresql://postgres@127.0.0.1:5432/journal_test npm test   # plus Postgres
```


## 2. Run it

```bash
cd server
JOURNAL_DATA_KEYS="1:$(openssl rand -base64 32)" SESSION_SECRET=$(openssl rand -hex 32) \
  JOURNAL_DEV_SIGNIN=1 npm start          # in-memory store on :8791
```
Open `Journal.xcodeproj`, run the `Journal` scheme on a simulator and use **Local dev sign in** (debug builds only). Launch with `-JournalSkipLock` to skip the Face ID lock in the simulator.

```bash
xcodebuild -project Journal.xcodeproj -scheme Journal -destination 'platform=iOS Simulator,name=iPhone 17' test
```


## 3. Exercise the change

- Write an entry, mark another private, edit one, delete one.
- Turn the network off, write an entry, turn it back on: the outbox syncs it once.
- Call `GET /api/weekly-summary?week=<Monday>` with the summary token: non-private entries of that week appear, the private one is counted but its text is absent.
- Look at the stored row for an entry (Postgres run): text, mood and tags are ciphertext.
- After deleting an entry its ciphertext is gone and only a tombstone remains.


## 4. Before you report done

- Server tests pass on both stores; app tests pass.
- Nothing you added logs, caches or uploads entry text or audio in the clear.
- The Face ID lock and app-switcher cover still appear in a normal launch (without `-JournalSkipLock`).

If the session has no Xcode or simulator (a Linux cloud session), run every check above that does not need one and say plainly in your report that the native check was not run.
