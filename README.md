# UnderCurrent Marine EV media library

A password-protected media library, served with GitHub Pages.

Every video, document and model here is encrypted (AES-256-GCM) and unlocks only in the viewer's browser.
Each person has their own password. `access.json` holds one encrypted entry per password, which opens the
libraries that person may see (media, investor, admin). `users.bin` (names, contact details and passwords)
can be read only with admin access, and is managed from the library's Admin tab.
The files in `enc/`, `investors/enc/`, `catalog.bin` and `users.bin` cannot be opened without a password.
