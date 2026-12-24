# Product principles: Journal

Draft written from `README.md`. Jim owns this file; correct anything that is not how he thinks about the product.

## What it is

A private journal for one person. Write an entry or speak it; the iPhone transcribes speech on the device and keeps only the text. Entries feed the Sunday weekly review unless marked private.

## Principles

1. **Private by construction.** The server holds ciphertext. Privacy does not depend on anyone behaving well.
2. **Capture in one gesture.** Action Button, Siri or Spotlight opens straight into a new entry after Face ID.
3. **Speech never leaves the phone.** Audio is transcribed on the device and never written or uploaded.
4. **Private means private.** A private entry is counted by the weekly review and never decrypted for it.
5. **Works offline.** Entries wait in an outbox and sync later.
6. **Delete means gone.** Deleting an entry wipes its ciphertext at once; deleting the account removes every row.
7. **One person.** No sharing, no second account, no social features.

## Not goals

- A web client.
- Search or analysis on the server (it cannot read entries at rest without the runtime key, and should not try).
- Storing audio.
