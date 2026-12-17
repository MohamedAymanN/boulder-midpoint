# Boulder midpoint

Find the bouldering gym in Berlin that's fairest for everyone by public transport.

Start a group, send the link to your friends, and everyone adds where they're starting from.
Each person's browser looks up their trips to every gym in the BVG/VBB timetable, and the map and
ranking update live for everyone in the group.

- Timetable: [transport.rest](https://v6.bvg.transport.rest/) (free, no key)
- Map: Leaflet with OpenStreetMap tiles (no key needed)
- Live sync: Firebase Realtime Database (free Spark plan)
- Hosting: GitHub Pages (static files, no build step)

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app |
| `config.js` | Your Firebase web settings (paste them in here) |
| `database.rules.json` | Database security rules: paste into the Firebase console |
| `firebase.json` | Only for running the local Firebase emulator |

## Firebase setup (about 5 minutes)

1. Go to <https://console.firebase.google.com>, click **Create a project**, name it e.g.
   `boulder-midpoint`. Google Analytics isn't needed.
2. In the left menu: **Build → Realtime Database → Create database**. Pick the location
   **Belgium (europe-west1)** and start in **locked mode**.
3. Open the **Rules** tab, replace everything with the contents of `database.rules.json`, and click **Publish**.
4. Click the gear icon → **Project settings** → under **Your apps** click the web icon `</>`,
   register an app (no Firebase Hosting needed), and copy the `firebaseConfig` object.
   Check that it contains a `databaseURL` line.
5. Paste it into `config.js`, replacing `null`.

The web settings are not secret; the security rules are what protect the data. Under these
rules, nobody can list groups: a group can only be opened with its link, which contains a random
12-character ID. Anyone with the link can see and edit that group.

Without `config.js` filled in, the app still works, but groups are kept in that browser only.

## Running locally

ES modules don't load from `file://`, so serve the folder:

```bash
python3 -m http.server 8080
```

To test against the Firebase emulator instead of the real database, run
`firebase emulators:start --only database --project demo-boulder` and open
`http://localhost:8080/?emu=9000`, with `config.js` pointing at
`databaseURL: 'http://127.0.0.1:9000?ns=demo-boulder-default-rtdb'`.

## Data

Gym list, coordinates (from the BVG place search) and Urban Sports Club status as of December 2026.
Check the USC app for current venues and visit limits.
