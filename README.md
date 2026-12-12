# AisleCue — Privacy Policy

The privacy policy for the AisleCue iOS app, served with GitHub Pages so the App
Store listing has a stable public URL.

**Live:** https://sarperozkiziltan.github.io/aislecue-privacy/

`index.html` is the whole site — no build step, no dependencies. Edit it, push to
`main`, and Pages redeploys.

If the app's data handling changes, this page and the App Store privacy answers
have to change together. The claims it makes today, and where they come from in
the app:

- no accounts and no backend — everything lives in the on-device SQLite database;
- location is monitored by iOS on the device for geofencing and is never sent to
  the developer;
- nothing reaches the developer or any third party: store search is Apple's
  MapKit search (MKLocalSearch) — the typed text and search area go to Apple only.
  It replaced the Google Places search in December 2026;
- reminders are local notifications, never push;
- no analytics, crash-reporting, advertising or tracking SDKs are bundled.
