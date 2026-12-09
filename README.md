# Tend

A private health journal that runs on any phone. You can log symptoms, medications, appointments, food and drink, sleep, exercise, stress, your period and cycle, and categories you create yourself, then see it all on a month, week or day calendar. It can also make a summary report for your doctor.

## Features
- A welcome screen where you choose what to track, set your diet and pick a look
- Custom categories with an optional 1 to 10 rating, an amount with a unit, and a yes/no checkbox
- A "My medications" list, so you can tick several medications at once when you log them
- Appointment types (specialist, lab work, imaging, infusion, therapy and more), and you can add your own
- Diet preferences (vegan, vegetarian, gluten-free, low-FODMAP and more) and tags on each food entry
- Period tracking with flow and symptoms, plus an estimate of the next period on the calendar
- Six colour schemes, three text sizes, and options for the first day of the week, the time format and the starting view

## Privacy
- There is no account, no server and no analytics.
- Every entry is saved only in the phone's browser storage, on that device.
- The app loads no outside fonts or scripts, so nothing about you is sent anywhere.
- Backups are files that you save yourself.

## Files
- `index.html`: the whole app
- `manifest.webmanifest`, `icon.svg`, `icon-192.png`, `icon-512.png`: let phones install it with an icon
- `sw.js`: keeps it working with no internet once it's installed

## Putting it online for free (so it installs like an app)
Upload these six files to any free static host, for example GitHub Pages, Netlify or Cloudflare Pages. The host only serves the app's files. It never sees anyone's entries.

## Installing on a phone
- **iPhone (Safari):** open the link, tap Share, then tap Add to Home Screen.
- **Android (Chrome):** open the link, tap the ⋮ menu, then tap Install app (or Add to Home screen).
