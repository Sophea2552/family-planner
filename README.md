# Home Learning Planner

A 12-week home-learning curriculum and progress tracker for two children (ages 10 and 6), in English and Khmer, plus a daily timetable.

It is a static site with no build step, no server code and no dependencies apart from a Google Font:

| File | What it is |
|---|---|
| `index.html` | The whole app: curriculum data, layout and logic |
| `manifest.webmanifest` | Lets phones install it as an app ("Add to Home Screen") |
| `sw.js` | Service worker: makes the app open offline |
| `icon-*.png`, `apple-touch-icon.png` | App icons |

## Install on a phone

The site must be served over HTTPS, which every host below provides.

- **iPhone:** open the site in Safari → Share → **Add to Home Screen**.
- **Android:** open it in Chrome → ⋮ menu → **Install app**.

After the first visit it opens without internet. When you're online it always loads the newest version.

## Run it on your computer

Serve the folder (offline mode and install need http://localhost or HTTPS, not a double-clicked file):

```sh
cd home-learning
python3 -m http.server 8000
# open http://localhost:8000
```

## Where progress is saved

Progress is saved in each browser (localStorage), so a phone and a laptop each keep their own copy.

- **Back up:** Setup & guide → **Export progress** downloads a `.json` file.
- **Move to another device:** on the other device, use **Import progress** with that file. Importing replaces that browser's progress.
- Clearing browser data deletes the saved progress, so export now and then.

## Host it for free (choose one)

**Netlify Drop (easiest, no account setup):** go to https://app.netlify.com/drop and drag the `home-learning` folder onto the page. You get a link right away. Create a free account to keep the site.

**GitHub Pages:**
```sh
cd home-learning
# git is already set up with a first commit.
# Create an EMPTY repo on github.com (no README), then:
git remote add origin https://github.com/<you>/family-planner.git
git push -u origin main
```
Then on GitHub go to Settings → Pages → Source: *Deploy from a branch*, choose `main` and `/ (root)`. The site goes live at `https://<you>.github.io/family-planner/`.

**Cloudflare Pages (recommended: free, fast in Southeast Asia, redeploys on every push):** push to GitHub as above, then go to dash.cloudflare.com → Workers & Pages → Create → Pages → Connect to Git. Pick the repo. Framework: *None*, build command: empty, output directory: `/`.

**Vercel:** import the GitHub repo. Framework: *None*. There is no build command, and the output directory is `/`.

## Import your own lessons (no code editing)

Setup & guide → **Export lessons** downloads the current lessons as a `.json` file. Edit the text in that file, then use **Import lessons**. The file must keep 12 weeks and the same fields (the shape below). Imported lessons are saved in that browser only; **Use built-in lessons** switches back. Ticks and stars stay with each week and subject, so they carry over to the new lessons.

A lesson file can be one 12-week list (one language) or both languages: `{"en": [12 weeks], "km": [12 weeks]}`. [lessons/cia-grade5-grade1.json](lessons/cia-grade5-grade1.json) is in the two-language form.

### Terms

The CIA FIRST plan comes in three 12-week terms: [term 1](lessons/cia-grade5-grade1.json), [term 2](lessons/cia-grade5-grade1-term2.json) (deepens Grade 5 and Grade 1) and [term 3](lessons/cia-grade5-grade1-term3.json) (finishes the year and previews Grade 6 and Grade 2). To move to the next term: Setup & guide → **Start a new term** (downloads a progress backup, then clears ticks, stars, notes, reading, milestones and the start date), **Import lessons** with the next term's file, and set the new start date. Import an old backup to look back at a finished term.

## Language

Setup & guide → **Language · ភាសា** switches between English and Khmer on that device. The menus, timetable, milestones, badges and messages are translated in the `T` table in `index.html`; a string missing from `T` shows in English. Lessons switch too when the lesson set has a `km` version (the built-in Khmer lessons are in `W0KM`). In Khmer lessons, English-subject words the child must learn stay in English.

## Edit the curriculum

The built-in lessons are in the `W0` array near the top of the `<script>` in `index.html`. Each week has:

- `th` (theme), `kh` (Khmer theme) and `tog` (together projects)
- `o` (older child) and `y` (younger child), each with `m`, `e`, `k` and `s` lessons

Each lesson has the form:

```js
['Title', 'Monday teaching plan', ['exercise 1', 'exercise 2', 'exercise 3', 'exercise 4'], 'Friday check']
```

Milestones are in `MS`, the daily timetable is in `DAY`, and the weekly rhythm is in `RHYTHM`.

After you edit, reload the page. Open the browser console: no `Assertion failed` message means the lesson data has the right shape.

## Offline cache

`sw.js` loads pages network-first, so your edits to `index.html` show up without any extra step. If you add a new file that must work offline, add it to `PRECACHE` in `sw.js` and change `CACHE` (for example to `hl-v2`).
