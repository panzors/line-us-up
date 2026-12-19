# Project goals
## TLDR;
I hate apps on my phone and I wanted a way to find artists and navigate.

## Story
Promotor websites suck! They sometims have weird websites that require too many clicks and hard for me to discover artist's work. They have all the data but sucky UX! I just wanted a way to click through spotify/soundcloud and earmark ones I would like to see. Then! Send myself via calendar invites or something.

I despise having to install yet another app that'll collect my data for "purposes" so I created my own without any data collection. I'd also like to compare sets to sync up with the crew which I've tried my best to do with this site. 

For those on the desktop. This has a print mode. After grabbing lineup data from th ecrew, you can print it out and tell everyone where your interests are.

Is this useful? For my discovery purposes, very. Actual lineup? Forcing a situation in a rave is not optimal. Let yourself hang loose! Go with the flow and emotions of the crowd.


## Features
- [x] Supports EDC 2026 Thailand first
- [x] Allows you to 'favourite' the sets that you'd like to see
- [x] Exports to JSON
- [x] Imports your own list sharing across devices
- [x] Exports as a google calendar invite so you can add it to your phone 
- [x] Imports other people's lists for diffing
- [x] (optional) Notes clashes
- [x] (optional) SUPERMUSTSEE
- [x] (optional) Searches spotify or soundcloud who they are and how to sample it.
- [ ] (optional, built but disabled: the app owner needs Spotify Premium; uncomment the Spotify lines in `app.js` and `index.html`) My list → Create Spotify playlist: 2 songs per starred artist, made in your own Spotify account. Setup: create an app at developer.spotify.com/dashboard (Web API), add redirect URIs `https://<you>.github.io/line-us-up/` and `http://127.0.0.1:8000/`, put its Client ID in `CLIENT_ID` in `spotify.js`. While the app is in development mode only users added under Settings → User Management (max 5) can use it.
- [ ] (optional) Extract possible genre of this artist so you can search and filter (search already matches `genres` if the lineup JSON has them)
- [ ] "Now" mode which shows you what artist you should be at now and next

## Tech stack
### Hosting 
- Github pages
- Phone support and local browser storage

### Technology
- Html css/javascript


## How this works
- Using the JSON schema below, transform a setlist or table into this format so you can then later export it again.
- Uploading the lineup should be a matter of pointing to the correct json file

## Notes from owner
Data is not guarenteed to stay up to date because I have to upload it. Fork this project if you want to set something up for your own. I'll try and make it easy for you to pick up with your own AI.

## Running locally
`fetch` needs a web server, so opening the file directly won't work:
```
python -m http.server 8000   # then open http://localhost:8000
node test.mjs                # tests
```
On GitHub Pages: Settings → Pages → deploy from the `main` branch root.

**PARTY MODE** (`now.html`): at the festival, shows what you're watching now, where to head next (with a countdown) and the rest of your picks, using your phone's clock.
Test it with a frozen clock: `now.html?now=2026-12-19T18:00` (festival time; add `Z` or `+07:00` for an explicit zone). Anything that isn't a single datetime is ignored.

To use a different lineup: `?lineup=lineups/<file>.json`. Only files listed in `LINEUPS` in `shared.js` are accepted (anything else falls back to the default), so add new lineup files there (and to `FILES` in `sw.js` for offline use). Only the December lineup is listed right now.

## Lineup schema (`lineups/*.json`)
```json
{
  "id": "edc-thailand-2026",              // unique; personal lists and localStorage are tied to it
  "event": "EDC Thailand 2026",
  "notice": "optional banner text",
  "dayStartsAt": "13:00",                 // optional; the timetable always starts by this time
  "dayEndsAt": "01:00",                   // optional; sets starting before this time (and party mode until then) count as the previous day; the timetable runs to it
  "maps": [                               // optional; PARTY MODE shows a Map button that opens these full screen (images in maps/ only)
    { "title": "Festival", "src": "maps/festival.jpg", "note": "optional banner, e.g. 'last year's layout'" }
  ],
  "artists": {                            // optional; Spotify/SoundCloud buttons use these instead of a search
    "Artist Name": { "spotify": "https://open.spotify.com/artist/…", "soundcloud": "https://soundcloud.com/…" }
  },
  "sets": [
    { "artist": "Announced Artist", "day": "2026-12-19" }, // before set times are out: just artist + day (shown as "Set times TBA")
    {
    "artist": "Artist Name",              // also the saved-list key (with day): don't change it once people have starred it
    "displayName": "ARTIST NAME",         // optional; shown instead of `artist`, e.g. to fix spelling without losing stars
    "stage": "Main Stage",
    "start": "2026-12-19T17:00:00+07:00", // ISO 8601 with the festival's UTC offset
    "end":   "2026-12-19T18:30:00+07:00",
    "day":   "2026-12-19",                // optional; set it for after-midnight sets so they stay under the right night
    "genres": ["house"]                   // optional
  }]
}
```
Each set's saved key is its festival day + artist, e.g. `2026-12-19 Kaskade`, so picks made from an artist-only lineup still match once you add `stage`/`start`/`end` (keep `day` and the artist name the same; for after-midnight sets keep `day` set to the night they belong to).
The app refuses to load a lineup where the same artist is listed twice on one day: rename one (e.g. add "(closing set)").
Changing an artist's name or day changes its key, so people's saved picks for it are lost.
Artists without times can be starred but don't clash, aren't exported to the calendar and don't show in PARTY MODE.

`lineups/edc-thailand-2026-dec.json` (default, and the only one the site opens) has the December set times.
Archived, kept in the repo but not linked or reachable from the site: `lineups/edc-thailand-2026-jan.json` (EDC Thailand Jan 2026 set times) and `lineups/tomorrowland-thailand-2026.json` (Tomorrowland Thailand 2026, with `theme-tomorrowland.css`). To bring one back, add it to `LINEUPS` in `shared.js`.

## Personal list schema (what Export JSON writes)
```json
{ "event": "edc-thailand-2026", "name": "Sam", "favourites": { "2026-12-19 Kaskade": 1, "2026-12-20 Tiësto": 2 } }
```
`1` = want to see, `2` = SUPERMUSTSEE. Tap the star to cycle ☆ → ★ → 🌟 → ☆.
