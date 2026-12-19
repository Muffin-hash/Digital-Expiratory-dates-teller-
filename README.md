# Lapse

A private, offline-first expiry tracker for warranties, documents, medicines, food and anything else that runs out. Built as a Progressive Web App in plain JavaScript, with no framework, no build step and no dependencies.

Your data never leaves your device. There is no server, no account and no analytics.

## Features

- Track items with a name, category, expiry date, reminder lead time and notes
- Sorted list with a days-left counter and colour status: fine, due soon, expired
- Search by name or notes and filter by category
- Works fully offline after the first load
- Installable on Android, iOS, Windows, macOS and ChromeOS
- Light and dark theme that follows your system setting
- Export and import backups as a JSON file
- One-tap calendar export (`.ics`) with built-in alarms
- Optional reminder notifications when you open the app

## Quick start

Service workers only run on HTTPS or `localhost`, so do not open `index.html` by double-clicking it. Serve the folder instead:

```bash
# Node
npx serve .

# or Python
python3 -m http.server 8080
```

Then open `http://localhost:3000` (serve) or `http://localhost:8080` (Python).

## Deploy

Lapse is a static site. Upload the folder to any static host that provides HTTPS:

- GitHub Pages
- Netlify
- Cloudflare Pages
- Any web server or object storage with HTTPS

It works from a sub-path (for example `https://you.github.io/lapse/`) because all paths are relative.

## Install as an app

- **Chrome, Edge (desktop and Android):** use the **Install app** link in the footer, or the browser's install icon.
- **Safari on iOS:** Share, then **Add to Home Screen**.
- **Safari on macOS:** File, then **Add to Dock**.

## Project structure

```
lapse/
├── index.html            App shell and the add/edit dialog
├── styles.css            Styling, with light and dark themes
├── app.js                All application logic
├── sw.js                 Service worker (offline cache)
├── manifest.webmanifest  PWA metadata
└── icons/
    ├── icon.svg
    ├── icon-192.png
    └── icon-512.png
```

## How it works

**Storage.** Items are saved in the browser's `localStorage` under the key `lapse.items.v1`. Reminder history is kept under `lapse.notified.v1`. Clearing site data in your browser deletes both, so export a backup first.

**Dates.** Expiry dates are stored as plain `YYYY-MM-DD` strings and compared in local time, so an item expiring "today" counts as today wherever you are.

**Status rules.**

| Status  | Condition                                      |
| ------- | ---------------------------------------------- |
| Expired | Days left is below 0                           |
| Due soon| Days left is 0 up to the item's reminder days  |
| Fine    | More than the reminder days remain             |

**Offline.** `sw.js` pre-caches the app shell on install and serves it cache-first. After one online visit, the app opens with no connection.

## Backup format

Export produces a JSON array. Import merges by `id` (existing items with the same `id` are overwritten) and skips invalid entries.

```json
[
  {
    "id": "b5f1c0de-0000-4000-8000-000000000000",
    "name": "Washing machine warranty",
    "category": "Warranty",
    "expires": "2027-03-14",
    "remind": 30,
    "notes": "Receipt in blue folder"
  }
]
```

Valid categories: `Warranty`, `Document`, `Food`, `Medicine`, `Insurance`, `Subscription`, `Other`. Unknown values are imported as `Other`.

## Reminders: what to expect

Browsers do not let a web app wake itself up reliably in the background without a push server, and Lapse deliberately has none. So:

- **Notifications** appear when you open the app (or return to it), at most once per day per item. If more than three items need attention, you get a single summary.
- **Calendar export** is the dependable option. Open an item, tap **Add to calendar**, and import the `.ics` file. Your calendar app then fires the alarms on its own, even if you never open Lapse.

## Updating the app

The service worker caches files by version. After changing any cached file, bump `VERSION` in `sw.js` (for example `lapse-v2`). Users get the new version the next time they open the app. Add any new files to the `ASSETS` list in `sw.js` so they work offline.

## Customising

- **Categories:** edit the `CATEGORIES` array at the top of `app.js`.
- **Default reminder time:** change the `value="30"` on the reminder field in `index.html`.
- **Colours and fonts:** edit the CSS variables at the top of `styles.css`.
- **App name and icons:** edit `manifest.webmanifest`, the `<title>` in `index.html`, and the files in `icons/`.

## Browser support

Any current Chrome, Edge, Firefox or Safari. Install prompts, notifications and service worker behaviour vary by browser; the core app works everywhere `localStorage` and `<dialog>` are supported. On iOS, notifications require the app to be added to the Home Screen.

## Limitations

- Data lives in one browser on one device. Use export and import to move it.
- `localStorage` is small (roughly 5 MB), which is plenty for text records but not for attachments.
- Private browsing modes may clear data when the window closes.

## Ideas for next steps

- Move storage to IndexedDB for more capacity and service-worker access
- Attach photos of receipts and documents
- Recurring items, such as annual insurance renewals
- Encrypted backups or an app passcode
- Background reminders through Periodic Background Sync (Chromium only)

## License

MIT. Use it, change it, share it.
