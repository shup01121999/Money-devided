# Money Divided

A phone-first bill splitter. Make rooms (one per group or trip), add people, add expenses,
and it shows the fewest payments needed to settle up.

- **Expenses:** one or several payers; split equally, by exact amounts, by shares, or by %; categories, dates, notes.
- **Payments:** record "A paid B" (or tap *Mark as paid*) to settle debts.
- **Safe deletes:** deleting needs a press-and-hold, and every delete can be undone.
- **Live sync:** once `DB_URL` in `index.html` points at a Firebase Realtime Database, everyone who opens a room's
  share link sees the same room, updated live. Edits made offline are uploaded when the phone reconnects.
- **Privacy:** no names or amounts are stored in this repository. Room data is encrypted on the phone (AES-GCM)
  before upload; the key exists only in the share link after the `#`, which browsers never send to a server.
  Firebase only stores unreadable ciphertext. Database rules: `firebase-rules.json`.

Hosted with GitHub Pages: Settings → Pages → Deploy from a branch.
