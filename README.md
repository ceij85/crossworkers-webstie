# CrossWorkers

Official public website and privacy documentation for **CrossWorkers**—an original cooperative and competitive crossword experience for Solo, Duo, and Party play on Apple platforms, developed by **Grafted Springs Technologies**.

- **Portfolio Page & 5×5 Browser Demo:** https://graftedsprings.com/apps/crossworkers/
- **CrossWorkers Website:** https://ceij85.github.io/crossworkers-webstie/
- **Support:** https://ceij85.github.io/crossworkers-webstie/support/
- **Privacy Policy:** https://ceij85.github.io/crossworkers-webstie/privacy/

## Current Build Snapshot (`v1.2 Build 4` — Beta in Development)

**Implemented & Verified:**
- Core crossword engine, local persistence, pencil/pen entry, pan/zoom, and adaptive left/right split layouts for iPhone, foldable Duo, iPad, and Mac.
- Procedural NYT-style grid solver (AC-3/MRV/LCV) with a `10,437`-word lexicon and personalized `SpecialtyClueSeed` clues.
- Host-authoritative Shared Board Race and Private Boards Race sync protocols (verified in-memory across 22 tests).
- On-device Apple Foundation Models (`AFM 3`) themed mini crossword pipeline verified across 3 live device runs with zero cloud fallback.

**Planned / Pending Hardware Validation:**
- Live multi-device hardware testing for SharePlay (`GroupActivities`) and Nearby (`MultipeerConnectivity`).
- Enhanced semantic clue validation beyond lexical overlap.
- Signed TestFlight beta distribution and updated privacy policy covering Nearby local networking and on-device `AFM 3`.

---

## Publish

In repository **Settings → Pages**, choose **Deploy from a branch**, then `main` and `/(root)`, and save. The site is plain HTML, CSS, and JavaScript, with no build dependencies. `.nojekyll` keeps the existing file structure.
