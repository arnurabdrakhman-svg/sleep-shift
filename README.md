# Sleep Shift

A minimal, installable sleep schedule tracker that runs entirely in the browser.

## What it does

- Defaults to an 11:00 PM bedtime and 7:00 AM wake-up goal.
- Lets you change bedtime, wake-up time, reminder lead time, daily adjustment speed, and goal tolerance.
- Logs actual bedtime and wake-up with one tap.
- Uses the circular average of up to five recent logs and moves the next target toward the goal gradually.
- Shows average sleep, consistency, on-target streak, and seven completed nights.
- Stores data locally on the device and supports JSON export/import.
- Works offline after the first visit.
- Can create a recurring `.ics` Calendar reminder.

## Publish with GitHub Pages

1. Create a new GitHub repository, for example `sleep-shift`.
2. Upload `index.html`, `manifest.webmanifest`, `sw.js`, and the `assets` folder to the repository root.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then save.
6. Open the generated GitHub Pages URL in Safari.
7. Tap **Share → Add to Home Screen**.

## Reminder limitation on iPhone

Static web apps cannot reliably schedule a notification while fully closed. Browser reminders work best while the installed app is active or recently opened. Use **Add Calendar reminder** for a dependable daily iPhone alert.

## Local testing

A service worker requires `http://localhost` or HTTPS. From this folder, run:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.
