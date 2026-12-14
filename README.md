# Tesco Card

Shortcut to image on phone.

The screenshot is stored in IndexedDB (mirrored into `localStorage`), so the app
still finds it after a reload. `navigator.storage.persist()` is requested so
Android Chrome does not evict the origin when the phone runs low on space.

`qr_saved_at` / `qr_ever` are canary keys: if the image ever disappears again,
the setup screen says whether the whole store was wiped or only the image went
missing.
