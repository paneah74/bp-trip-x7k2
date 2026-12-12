# Budapest trip app

A small app for the family's phones: day-by-day plan, bookings, maps, and a Trip info tab. It works offline after the first visit.

Files: `index.html` (the app), `trip.json` (ALL the content, this is the file you edit), `photo.jpg`, `icons/`, `manifest.webmanifest` and `sw.js` (make it installable and offline), `robots.txt`.

## 1. Put it on GitHub (about 10 minutes, no command line)

1. On github.com choose **New repository**. Give it a name that is hard to guess (for example `bp-trip-x7k2`) and make it **Public** (GitHub Pages on a free account needs a public repository).
2. Click **uploading an existing file** and drag in everything from this folder, including the `icons` folder. Click **Commit changes**.
3. Go to **Settings > Pages**. Under "Build and deployment" choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. After a minute or two the address appears at the top of that page: `https://YOURNAME.github.io/REPO/`. Open it to check.

Already have a repository for another app? Pages serves one site per repository, so a new repository is simplest. If you prefer to reuse it, put these files in a folder named `budapest` inside the repository and open `https://YOURNAME.github.io/REPO/budapest/` (this works when that repository already has Pages switched on).

## 2. Install it on each phone

- **iPhone (Safari):** open the address, tap Share, then **Add to Home Screen**.
- **Android (Chrome):** open the address, tap the menu (three dots), then **Install app** or **Add to Home screen**.

Open the app once with internet, and after that it also works with no connection.

## 3. Add or change things

- **Edit `trip.json` on GitHub:** open the file, click the pencil icon, change the text, click **Commit changes**. On the phones, open the app twice while online to see the change.
- **Add a link or ticket for anything** (a booking, a restaurant, a PDF): add an entry to the `inbox` list in `trip.json`. It appears in the Trip info tab under "Links and tickets".

```json
"inbox": [
  { "title": "Dinner 26/12", "note": "Table for 3 at 19:30", "url": "https://example.com/booking", "label": "Open booking" },
  { "title": "Cruise voucher", "url": "tickets/cruise.pdf", "label": "Open PDF" }
]
```

  Put files in a folder named `tickets` in the repository (use **Add file > Upload files**). Keep a comma between entries and no comma after the last one.
- **Attach something to one booking:** every item in a day has a `links` list (`{ "label": "Menu", "url": "https://..." }`). Add to it the same way.
- **Made a typo?** The app shows a message that says the data could not be read. Paste the file into jsonlint.com to find the missing comma or quote.

## 4. Privacy: please read

GitHub Pages sites are public, even though nobody can find the address unless you share it. This app contains names, flight codes and seats, the apartment address, booking codes and the family photo. To limit what is exposed:

- Use a hard-to-guess repository name and share the address only with the family.
- Delete `photo.jpg` if you do not want the photo online. The app simply hides it.
- Do not upload ticket PDFs. Keep tickets in the El Al app, Apple/Google Wallet and the GetYourGuide app, and keep only references in `trip.json`.
- `robots.txt` and a "noindex" tag ask search engines not to list the site. This is a request, not a lock.

## 5. Notes

- The fonts come from Google when you are online. Offline, the phone's own fonts are used.
- If you change `index.html` or `sw.js` and the phones seem stuck on the old version, change `budapest-trip-v1` to `budapest-trip-v2` in `sw.js`.
- Opening hours of the suggested places were checked on 12 December 2026. Check them again before you go.
