# Uruguay BPS 2026 election — live projection

**Live dashboard:** https://bps-2026-proyeccion.vercel.app/?lang=en

![Dashboard](docs/screenshot.png)

Live projection of the 2026 elections for the board of Uruguay's social security institute (BPS: workers', retirees' and employers' seats), from the Electoral Court feed as circuits are counted.

## Method

A **stratified ratio estimator** (classic quick count):

- Each department is a stratum; counted circuits are a cluster sample of it.
- Expected final votes per stratum: counted votes × (total circuits / counted circuits), so every department weighs by its real size, not by how early it reports (the interior counts before Montevideo).
- National projection: sum of strata (counted + estimated pending).
- **Uncertainty**: cluster sampling variance per stratum with finite population correction (only the uncounted part adds variance), plus a systematic, cross-department correlated shift on pending votes to cover arrival-order bias.

## Structure

| Path | What it holds |
|---|---|
| `model/` | Projection (`project.py`), department data (`dep.py`), site build and update scripts |
| `index.html` | Dashboard (deployed on Vercel) |
| `data/` | Electoral Court snapshots |

**Stack:** Python, HTML/CSS/JS, Vercel.

Part of a series of live election projections: [Spain 2026](https://github.com/Juanpintoselso33/espana-2026-proyeccion) · [US midterms 2026](https://github.com/Juanpintoselso33/midterms-2026-proyeccion) · [Brazil 2026 runoff](https://github.com/Juanpintoselso33/brasil-2026-proyeccion).
