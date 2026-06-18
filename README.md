# Cycle

A private, mobile-first menstrual cycle tracker with hormone-aware daily guidance for training, nutrition, sleep, social life, and self-care.

**Live app:** [hormone-app-livid.vercel.app](https://hormone-app-livid.vercel.app)

The entire app is a single self-contained `index.html` file. No build step, no dependencies, no backend, no accounts, no analytics. Your data lives only in your phone's browser storage.

---

## Table of contents

- [What it does](#what-it-does)
- [The four-phase model](#the-four-phase-model)
- [How phase is calculated](#how-phase-is-calculated)
- [App structure](#app-structure)
- [Privacy](#privacy)
- [Data storage and backup](#data-storage-and-backup)
- [Install on your phone](#install-on-your-phone)
- [Deploy your own copy](#deploy-your-own-copy)
- [Local development](#local-development)
- [Limitations](#limitations)
- [Sources](#sources)
- [Disclaimer](#disclaimer)

---

## What it does

You log when your period started (and optionally ended). The app:

1. Calculates which of the four menstrual cycle phases you are in today
2. Shows your day in the cycle on a circular progress ring
3. Gives you a daily briefing for that phase with seven sections:
   - **Energy & Mood** with intensity bar and focus notes
   - **Movement & Training** with intensity 1 to 5, workouts to lean into vs skip, and the physiological reason
   - **Nutrition & Supplements** with foods to add, foods to reduce, and supplements with cautions
   - **Sleep & Recovery** with hours needed and phase-specific tips
   - **Social, Sex & Self** with libido notes and "best for" suggestions
   - **What's happening in your body** plain-language biology of the current phase
   - **Looking ahead** dates for next ovulation and next period

The recommendations change every few days as your phase changes. Whether to do gym vs stretching, whether to push for PRs or rest, whether to eat more carbs or more protein, when libido peaks, when to avoid alcohol, when ACL injury risk rises, when to plan important meetings: all driven by phase.

---

## The four-phase model

Every recommendation in the app is grounded in this standard model.

### Menstrual phase (days 1 to ~5)
Estrogen and progesterone at their lowest. Energy low, especially days 1, 2. Iron lost through bleeding. Body temperature at baseline.
*Training:* walking, restorative yoga, light mobility. Avoid heavy lifting if uncomfortable.
*Food:* iron-rich (red meat, lentils, spinach), warm cooked foods, magnesium-rich (dark chocolate, almonds).

### Follicular phase (post-period to ovulation)
Estrogen and testosterone rising. Estrogen is anabolic, muscle-building is easier. Pain tolerance up, recovery faster, mood up.
*Training:* heavy strength, HIIT, new skills. Peak window for chasing PRs.
*Food:* lean protein, fermented foods, cruciferous veg, complex carbs.

### Ovulatory phase (mid-cycle, ~3 days)
LH surge triggers ovulation. Estrogen peaks then drops. Testosterone peaks. Physically strongest, most confident, libido at peak.
*Training:* peak power and strength. ACL injury risk elevated, warm up well.
*Food:* high fiber (helps estrogen clearance), cruciferous veg, anti-inflammatory fats.

### Luteal phase (ovulation to next period, ~14 days)
Corpus luteum produces progesterone. Body temp 0.3 to 0.5°C higher, more carb needs for hard work, appetite up. Early luteal still strong; late luteal is the PMS window.
*Training:* taper from moderate strength to Pilates, yoga, stretching, walking as you approach period.
*Food:* complex carbs (sweet potato, oats, quinoa), magnesium and B6 rich, more frequent smaller meals.

Each phase has its own color in the app: red (menstrual), green (follicular), gold (ovulatory), purple (luteal).

---

## How phase is calculated

The calculation rests on one well-established shortcut: **the luteal phase has a stable length of about 14 days**, even when cycle length varies. So:

```
ovulationDay = cycleLength - 14
```

For a 28-day cycle, ovulation is day 14. For a 32-day cycle, day 18. For a 25-day cycle, day 11.

Phase boundaries within a cycle:

| Phase      | Day range                                 |
|------------|-------------------------------------------|
| Menstrual  | day 1 to your average period length       |
| Follicular | period end to (ovulation - 2)             |
| Ovulatory  | (ovulation - 1) to (ovulation + 1)        |
| Luteal     | (ovulation + 2) to end of cycle           |

Your average cycle and period length are computed from your logged history: distance between consecutive period start dates for cycle length, and length of each period entry for period length. Cycles shorter than 20 or longer than 45 days are dropped as outliers. Before you have 2 logged periods the app falls back to a 28-day default.

If today is past the projected end of your last logged cycle, the app assumes you forgot to log this month and projects forward using your average, with a visible note: "Estimated, log this cycle's start for accuracy."

The luteal phase also has sub-stages (early days 17 to 21, mid 22 to 25, late 26 to start of next period), so late-luteal PMS guidance only appears in the right window.

---

## App structure

One file, ~56 KB, three concerns woven together.

### HTML skeleton
Four pages stacked in the same document. Only one is visible at a time, toggled by a `.active` class.

- **Today** the current phase view
- **Log** add a new period entry
- **History** list of all periods plus computed averages
- **Settings** overrides, data tools, phase reference, sources

A fixed bottom tab bar switches between them. Three modals (welcome, sources, about) overlay when needed.

### CSS
Mobile-first. Max-width 560 px so it stays compact on phone, centered on laptop. Dark theme via CSS variables. Each phase has its own color palette. Cards have rounded corners and subtle gradients. The tab bar uses `backdrop-filter: blur()` for an iOS-like translucent effect. Respects `env(safe-area-inset-*)` for notched phones.

### JavaScript
About 600 lines, five concerns:

- **Storage** read/write to `localStorage` under key `cycle-app-v1`
- **Phase calculation** the math described above, exposed as `calcPhase()`
- **Rendering** seven small functions that turn `PHASE_INFO` data into HTML
- **Navigation** the page-switching and modal open/close
- **Import/Export** JSON serialize to a download / parse from a file picker

No frameworks. No dependencies. Vanilla JavaScript and DOM.

---

## Privacy

The strongest claim this project makes is that **your period data never leaves your phone**. Here is exactly why that is true:

- The code contains zero `fetch()` or `XMLHttpRequest` calls to any remote API. You can verify in your browser's DevTools Network tab: only the initial HTML download, then nothing.
- All reading and writing of your data goes through `localStorage.getItem` / `localStorage.setItem`, which are browser-only APIs that don't touch the network.
- There is no account system, no login, no sync, no user ID.
- The app is hosted on Vercel, which means Vercel sees standard web server logs (IP address, time of request, browser type) but cannot see what you type into the app, because nothing you type is transmitted.

You can share the live URL with anyone. Each person gets a completely separate instance with their own private storage on their own device. There is no shared state of any kind.

---

## Data storage and backup

Your entire dataset is one JSON object in localStorage under key `cycle-app-v1`:

```json
{
  "periods": [
    { "start": "2025-12-01", "end": "2025-12-05" },
    { "start": "2025-12-29", "end": "2026-01-02" }
  ],
  "settings": {
    "cycleLen": 28,
    "periodLen": 5
  },
  "welcomeSeen": true
}
```

Each year of tracking takes a few hundred bytes. Browser localStorage offers 5+ MB per origin, so you will never fill it.

### Export
Settings → Export downloads a `cycle-backup-YYYY-MM-DD.json` file. Save it to Files, iCloud Drive, email it to yourself, or AirDrop to your laptop.

### Import
Settings → Import opens a file picker. After confirmation it replaces your current data with the contents of the file. Use for: restoring a backup, moving to a new phone, switching browsers, syncing manually between devices.

### When you can lose data
Anything that resets your browser's storage will wipe it:

- Clearing Safari or Chrome data for this site
- Using Private Browsing or Incognito mode (storage is cleared when the tab closes)
- Switching browsers (Safari and Chrome on the same phone have separate storage)
- Switching devices (your laptop and phone don't share data)
- Opening the app from a different URL than usual (file:// vs vercel.app are different "origins")
- **iOS Intelligent Tracking Prevention** may clear storage for sites you haven't opened in 7+ days
- Uninstalling the home-screen icon on some iOS versions
- Pressing "Erase all data" in Settings

**Recommended habit:** open the app at least once a week, and Export a backup once a month.

---

## Install on your phone

1. Open [hormone-app-livid.vercel.app](https://hormone-app-livid.vercel.app) in Safari (iOS) or Chrome (Android)
2. Tap the **Share** button
3. Tap **Add to Home Screen**
4. Open from your home screen, it now behaves like a native app (fullscreen, no browser chrome)

You can also share the URL with anyone you want to use the app. They get their own independent copy with their own private data on their own device.

---

## Deploy your own copy

Recommended if you want a separate URL or want to customize the app.

### Option A: Vercel CLI (fastest)

```bash
git clone https://github.com/kristina-shemet/hormone-app.git
cd hormone-app
npx vercel --prod
```

On first run, the CLI opens a browser for one-time Vercel login. Subsequent deploys reuse the saved token.

### Option B: Vercel + GitHub (auto-deploy on push)

1. Fork this repo on GitHub
2. Go to [vercel.com/new](https://vercel.com/new), import the fork
3. Click Deploy (no configuration needed, it's a static file)
4. Every `git push` redeploys automatically

### Option C: Drag and drop

Go to [vercel.com/new](https://vercel.com/new), drag `index.html` into the upload zone, done.

### Option D: Any other static host
The file works on any static host: Netlify, Cloudflare Pages, GitHub Pages, an S3 bucket, your own server, even `file://` on your computer.

---

## Local development

```bash
git clone https://github.com/kristina-shemet/hormone-app.git
cd hormone-app
open index.html
```

That's it. No `npm install`, no build, no dev server. Edit `index.html` in any editor, refresh the browser to see changes.

If you want a live-reload server:

```bash
npx serve .
# or
python3 -m http.server 8000
```

---

## Limitations

- **First-cycle accuracy is low.** With one logged period the app uses a 28-day default. Accuracy improves after 2 to 3 cycles.
- **The 14-day-luteal assumption isn't true for everyone.** Luteal phase is usually 11 to 17 days. The app uses 14 as a simplification.
- **No symptom tracking.** You can't log cramps, mood, energy, flow heaviness, sex, etc.
- **No notifications or reminders.**
- **No cross-device sync.** By design, this would require a backend.
- **No PCOS / irregular cycle handling.** The phase math assumes you ovulate. If you don't, predictions will be misleading.
- **No pregnancy / postpartum / perimenopause modes.** Hormonal patterns differ significantly in those states.

---

## Sources

The phase content draws on:

- American College of Obstetricians and Gynecologists (ACOG): menstrual cycle physiology and normal ranges
- Mihm M, Gangooly S, Muttukrishna S. *The normal menstrual cycle in women.* Anim Reprod Sci. 2011
- McNulty KL et al. *Effects of the menstrual cycle on exercise performance.* Sports Med. 2020 (systematic review)
- Sung E et al. *Effects of follicular vs luteal phase-based strength training.* Springerplus. 2014
- Wojtys EM et al. *Association between the menstrual cycle and ACL injuries.* Am J Sports Med. 1998
- Herzberg SD et al. *The effect of menstrual cycle and contraceptives on ACL injuries.* Orthop J Sports Med. 2017
- Sims ST, Heather AK. *Myths and Methodologies: female-specific exercise physiology.* Exp Physiol. 2018
- Thys-Jacobs S et al. *Calcium carbonate and the premenstrual syndrome.* Am J Obstet Gynecol. 1998
- Wyatt KM et al. *Vitamin B-6 in the treatment of PMS.* BMJ. 1999
- Walker AF et al. *Magnesium supplementation alleviates PMS symptoms.* J Womens Health. 1998
- Stachenfeld NS. *Sex hormone effects on body fluid regulation.* Exerc Sport Sci Rev. 2008

Popular framing references (read alongside the primary sources above): *ROAR* by Stacy Sims; *In the FLO* by Alisa Vitti.

Full clickable list is in the app under Settings → Sources.

---

## Disclaimer

This is an educational tool, not medical advice. Cycle calculations are estimates based on the dates you log. If something feels wrong in your body, see a doctor.

If you have severe pain, missed periods, very heavy bleeding, sudden cycle changes, or anything that disrupts your life, that warrants a real medical conversation, not an app.

---

## License

Personal-use project. Use, copy, modify, and run it freely. No warranty.
