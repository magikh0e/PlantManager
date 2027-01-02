<p align="center">
  <img src="assets/logo-512.png" width="260" alt="Plant Manager badge: a mother plant drawn in glowing green lines with circuit-trace roots, branching to two clone cuttings, ringed by water, temperature, genetics, chart and magnifier icons, in a riveted metal frame under PLANT MANAGER and GROW TRACKER banners.">
</p>

# Tropical Roots Maui: Plant Manager

A single-file cultivation management app for tracking mother plants, clones,
feedings, environments, harvests, and genetics. No accounts, no analytics, no
ads. Your data stays on your device.

**Live app:** https://tracker.tropicalrootsmaui.com/
**Latest release:** [see the Releases page](https://github.com/magikh0e/PlantManager/releases/latest)
**Questions and ideas:** [Discussions](https://github.com/magikh0e/PlantManager/discussions)
**License:** [GPL-3.0-or-later](#license)

---

## What it is

Plant Manager is a progressive web app shipped as one self-contained
`index.html` file. There is no server, no build step, and no sign-up. All data
is stored locally in your browser (`localStorage`), with optional cloud backup
if you choose to wire up Firebase. Install it to your phone or desktop home
screen and it works fully offline.

Built by a grower, for growers, and for anyone who likes data about their
plants. It follows a garden from seed or clone through veg, flower, harvest,
and cure, then on to the next generation, and turns the whole record into
charts and analytics. None of it leaves your device.

It started with cannabis mothers and clones, and it handles mixed gardens too:
tomatoes, lettuce, herbs, or anything else you grow can sit alongside, each
with its own plant type and variety.

---

## Screenshots

<p align="center">
  <a href="https://tracker.tropicalrootsmaui.com/img/promo/plant-manager-reel.mp4"><img src="docs/screenshots/tour-poster.jpg" width="220" alt="Play the one-minute tour video of Plant Manager"></a><br>
  <sub><a href="https://tracker.tropicalrootsmaui.com/img/promo/plant-manager-reel.mp4">Watch the one-minute tour</a> (56 seconds, with sound)</sub>
</p>

<table>
  <tr>
    <td><img src="docs/screenshots/dashboard.png" width="160" alt="Today on a phone in the Dark theme: three tasks with check circles, two overdue, and a plant due for feeding"></td>
    <td><img src="docs/screenshots/plants.png" width="160" alt="Plants list on a phone: compact rows with each plant's stage, last feeding, and a Water button"></td>
    <td><img src="docs/screenshots/analytics.png" width="160" alt="Analytics Environment Trends: temperature and humidity charts with one line per grow space"></td>
    <td><img src="docs/screenshots/calculators.png" width="160" alt="KNF input calculator showing amounts per gallon for each input"></td>
    <td><img src="docs/screenshots/daylight.png" width="160" alt="Today on a phone in the Daylight theme: dark text on bright paper with deep green buttons"></td>
  </tr>
  <tr>
    <td align="center"><sub>Today</sub></td>
    <td align="center"><sub>Plants</sub></td>
    <td align="center"><sub>Analytics</sub></td>
    <td align="center"><sub>KNF calculator</sub></td>
    <td align="center"><sub>Daylight theme</sub></td>
  </tr>
</table>

Shown on a phone with the built-in demo garden (Hawaiian heritage landraces), in the Dark theme and in Daylight, the high-contrast theme for direct sun. Try it live: [tracker.tropicalrootsmaui.com/?demo](https://tracker.tropicalrootsmaui.com/?demo)

---

## Features

### Plants & genetics
- **Mother plants:** add, edit, search, archive; track strain or variety,
  plant type, genetics, source, acquisition date, growth stage, and health status
- **Plant types for mixed gardens:** give each plant a type (Tomato, Lettuce,
  Basil, or your own) and a variety. The Plants tab, strain library, and
  Analytics group and filter by type, and cannabis-only fields step aside for
  other crops
- **Plant detail sheet:** tap any plant for its last watering, feed, and cut,
  its clone batches and open tasks, with Water, Feed, and Cut clones up top
- **Clone tracking:** cut clones straight from a mother's card with date,
  count, and medium. Rooting rate counts rooted out of finished cuttings, a
  rooting clock flags batches running long for their medium, and "Keep one as
  a mother" turns a rooted cut into a new plant with its lineage filled in
- **Clone lineage / family tree:** visual SVG genealogy across generations
- **Strain library:** personal genetics database with type, breeder, lineage,
  flowering time, THC/CBD, terpenes, effects, flavors, and yield; other crops
  get varieties with seed company and days to harvest
- **Strain catalog:** 370+ built-in strains across multiple breeders and clone
  providers, including the Hawaiian heritage landraces, with autocomplete on
  every strain-name input
- **Strain reviews:** 1–5 star grow journals per strain with photos
- **Seed bank:** inventory tracker with germination rates, age tracking, and
  low-stock alerts
- **Breeding / pollen tracker:** pollen collections, crosses, and seed harvests
- **Pheno hunt:** run and score phenotype hunts across a seed batch, rank the keepers
- **Plant nicknames & auto-numbering:** name individual plants, or auto-number
  duplicates that share a strain

### Care & monitoring
- **Today view:** the dashboard opens on what's due or overdue, which plants
  need feeding, and IPM re-treatments; tick tasks off right there, with undo
- **Quick Water:** a checklist grouped by tent, so watering a whole tent takes
  two taps
- **Task scheduling:** one-time and recurring care tasks with priorities,
  overdue/due-today highlighting, and auto-advancing due dates
- **Feeding / nutrient log:** track nutrients, amounts, pH in/out, EC/PPM, and
  pH-drift warnings, with a "Same as last time" button; a large built-in
  product catalog across the major nutrient lines
- **Feed schedule templates:** built-in (GH Flora, Fox Farm, Gaia Green, Down To
  Earth, KNF) plus custom template builder; apply a schedule to a plant as tasks
- **Grow environments:** tents, rooms, greenhouses, etc. with dimensions,
  light setup, and per-environment sensor readings
- **Areas:** split a space into trays, beds, or sections, each with its own
  light or sun, and compare them in Analytics
- **Move history:** every change of environment or area is logged, so each
  plant shows where it grew and for how long
- **Environment readings:** temp, humidity, light hours, pH, EC/PPM with
  trend sparklines and threshold alerts; temperatures in °F or °C
- **IPM log:** pest, disease, and deficiency tracking with severity badges,
  treatment efficacy, reapplication reminders, and a 50+ treatment catalog
- **Pest identification:** photo-based ID via Google Cloud Vision (optional)
  or Google Lens fallback, plus a built-in visual pest guide
- **Photo journal:** visual timeline of grow photos linked to plant and stage
- **Notifications:** in-tab reminders for overdue tasks, threshold breaches,
  and feeding intervals

### Harvest & analysis
- **Harvest tracking:** wet/dry weight, dry ratio, trim/cure method, cure
  status, quality rating, terpene and flavor notes
- **Flowering time tracking** with harvest-window estimates per strain
- **Trichome harvest tracker:** clear/cloudy/amber percentages with
  harvest-window recommendations
- **Dry-back tracking:** saturation monitoring and "time to water" estimates
- **Analytics tab:** 30+ charts and data tables, all pure inline SVG:
  yield over time, yield by strain, cost per gram, strain ROI ranking,
  environment ↔ outcome correlations, feeding/training → yield correlations,
  and more. In a mixed garden, a By Plant Type table and filter narrow the
  charts to one crop
- **Cost tracker:** expenses across categories with cost-efficiency analytics
- **Grow run manager:** group plants into named runs and compare them
- **Export reports:** print-to-PDF Plant, Garden, and Analytics reports

### Calculators & tools
- **VPD calculator** with trend chart
- **DLI / light calculator** (PPFD + photoperiod)
- **KNF input calculator** (10 Korean Natural Farming inputs)
- **Soil mix calculator** (4 recipes + custom builder)
- **Nutrient mix calculator:** dosing in ml/gal (liquids) and tbsp/gal (dry amendments)
- **Medium fill calculator:** soil volume to fill a bed, pot, or tent (cu ft / gal / L)
- **CO₂ calculator:** target injection by room volume
- **Power / electricity cost calculator**
- **Crop-steering log** (generative vs vegetative)
- **Terpene profiles** plus a **KNF ferment tracker** (log FPJ/FAA/LAB batches & timing)
- **Companion planting guide** plus a **nutrient-availability pH chart**
- **Unit converter** plus **harvest forecast** (projected dates & yields)
- **Strain comparison:** cost, yield, cost-per-gram, and money lost on dead plants
- **Nutrient deficiency wizard** (3-step diagnostic tree)
- **Grow cycle templates** (4 built-in lifecycle plans)
- **Moon phase tracker** (offline algorithmic, with KNF/biodynamic guidance)
- **Grow room diagram:** visual grid layout planner per environment
- **pH/EC calibration log:** multi-meter tracking with overdue reminders
- **Fleet view:** sortable table mode with filters and bulk actions
- **Plant comparison:** side-by-side metrics for 2–3 plants
- **QR code tags:** printable plant, clone, breeding-cross, and seed-packet
  labels with a built-in QR decoder (no external libraries)
- **Grow calendar:** month grid with per-day events and lunar guidance
- **Daily snapshot:** auto-generated daily report (optional auto-save)
- **Guided setup wizard** for first-run onboarding
- **Command palette** (Ctrl/Cmd+K): fuzzy-search 80+ actions from anywhere
- **Shareable tool links:** copy a deep link (e.g. `?tool=vpd`) that opens
  straight into a calculator or tool, some carrying your input values

---

## Getting started

### Just use it
Open the **[live app](https://tracker.tropicalrootsmaui.com/)** in any modern
browser. On mobile or desktop, use your browser's "Install" / "Add to Home
Screen" option to install it as an app for offline use.

New here? Add `?demo` to the URL (or **Setup → Load demo data**) to explore a
fully-populated garden first. Demo records are tagged, so **Clear Demo Data**
removes them later and leaves anything you added.

### Run it yourself
Because it's a single static file, hosting is trivial:

```bash
# Clone the repo
git clone https://github.com/magikh0e/PlantManager.git
cd PlantManager

# Serve it locally (any static server works)
python -m http.server 8080
# then open http://localhost:8080
```

Or open `index.html` directly in a browser. (A local server is
recommended so the service worker and PWA install prompt work correctly.)

To self-host, upload the contents of the repo to any static web host. There is
no backend to deploy.

---

## Staying up to date

A self-hosted copy is fully standalone: the app never phones home, so it won't
automatically know when a new version ships upstream. To keep up:

1. **Get notified of releases.** On the
   [GitHub repo](https://github.com/magikh0e/PlantManager), click
   **Watch → Custom → Releases**; GitHub then emails you on every new release.
   (Prefer feeds? Subscribe to the
   [releases feed](https://github.com/magikh0e/PlantManager/releases.atom) in
   any RSS reader.)
2. **Update your copy.** `git pull` (or download the latest release) and
   re-upload the files to your host. The bundled `service-worker.js` already
   carries a bumped cache version, so returning visitors get the new build on
   their next load. Just make sure your host/CDN serves `service-worker.js`
   with `Cache-Control: no-cache` so a stale copy isn't pinned at the edge.

Your own users are then notified automatically: the service worker shows a
"new version available" prompt when it detects the update. See
[CHANGELOG.txt](CHANGELOG.txt) for what changed in each release.

---

## Data & privacy

- **Local-first.** All your data lives in your browser's `localStorage` under a
  single key. Nothing is sent anywhere by default.
- **No tracking.** No analytics, no ads, no third-party scripts.
- **Backups are yours.** Export your full database to a JSON file at any time
  and re-import it later. Exports carry an integrity checksum and are verified
  on import.
- **Optional cloud sync.** If you want cross-device backup, you can connect your
  own Firebase project (Google sign-in + Firestore). This is entirely opt-in.

---

## Optional integrations

All integrations are off by default and the app works fully without them.

| Integration | Purpose | What you need |
|---|---|---|
| **OpenWeatherMap** | Auto-fill temp/humidity, weather widget | Free API key |
| **Firebase** | Cloud backup/restore + auto-sync | Your own Firebase project |
| **Google Cloud Vision** | Photo-based pest/disease ID | Free-tier API key (1,000 img/mo) |

Keys are entered in-app (gear menu → settings) and stored locally. Pest ID
falls back to Google Lens and the built-in pest guide when there's no key.

---

## Tech notes

- **Single file.** The entire app is `index.html`: markup, styles, and a single
  IIFE of vanilla JavaScript organized into ~85 modules.
- **No dependencies, no build.** No frameworks, no bundler, no npm install. All
  charts and QR codes are generated with hand-rolled inline SVG.
- **PWA.** A service worker caches the app shell and assets for offline use; a
  web manifest enables home-screen install.
- **Themes.** Dark, Light, and Daylight (a high-contrast light theme for
  reading in direct sun), plus Auto to follow your device. The look matches
  the Tropical Roots site: gold actions and Cinzel headings.
- **Responsive.** Works on phones, tablets, and desktop. On phones you get
  bottom navigation and compact plant rows, and the Android back gesture
  closes an open sheet before it leaves the app.
- **Accessible.** Every form field has a label, task checkboxes work with a
  keyboard and screen reader, and text meets WCAG AA contrast in every theme,
  with interface labels at least 12px.

---

## Browser support

Any current version of Chrome, Edge, Firefox, or Safari (desktop or mobile).
PWA install and offline support are best on Chromium-based browsers and iOS
Safari.

---

## Contributing

Questions, ideas, and grow photos go in
[Discussions](https://github.com/magikh0e/PlantManager/discussions). Bugs and
specific feature requests go in
[issues](https://github.com/magikh0e/PlantManager/issues/new/choose). Setup,
backup, self-hosting, and troubleshooting docs live in the
[wiki](https://github.com/magikh0e/PlantManager/wiki).

Issues and pull requests are welcome. Because the app is a single file, please:

- Keep changes vanilla JS, with no new dependencies or build tooling.
- Match the existing module pattern (`const Module = { ... }; window.Module = Module;`).
- Test against a populated database, not just the empty state.

See [CHANGELOG.txt](CHANGELOG.txt) for full version history.

---

## Support

Free and open-source, built and maintained in my own time, with no accounts, tracking, or ads. If it has made your grow a little easier, a coffee is always appreciated and helps keep it going.

<a href="https://buymeacoffee.com/magikh0e"><img src="https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20beer&emoji=%F0%9F%8D%BA&slug=magikh0e&button_colour=FFDD00&font_colour=000000&font_family=Cookie&outline_colour=000000&coffee_colour=ffffff" alt="Buy me a beer" height="42"></a>

---

## License

Released under the **GNU General Public License v3.0 or later**
([GPL-3.0-or-later](https://www.gnu.org/licenses/gpl-3.0.html)). Free and
open-source: use it, study it, share it, and improve it.

---

*Built by [Tropical Roots Maui](https://tropicalrootsmaui.com/).*
