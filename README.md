# SahiNahi — an Indian Rotten Tomatoes

**Docs:** [FAQ](FAQ.md) · [AGENTS.md](AGENTS.md) · [CHANGELOG](CHANGELOG.md) · [Contributing](CONTRIBUTING.md)

Sahi = fresh (positive), Nahi = rotten (negative). A web app aggregating reviews of
Indian movies (Bollywood + Tamil, Telugu, Malayalam, Kannada, Bengali) and OTT-era
titles, where each review is marked Sahi or Nahi and a title's score is the
percentage of Sahi reviews.

Built for Taskmarket bounty **TSK-ZYEHJHNQ** ($15, Tempo).

## Live site

https://backburner036-prog.github.io/sahi-nahi/

## Features

- Homepage with **Trending** and **New releases** rows + full title grid
- Title pages: poster, cast, language, release date, **critic Sahi%** and
  **audience Sahi%**, review counts
- Search (title / cast / language / genre) + filters by language and genre +
  sort by trending / newest / critic / audience
- User accounts-lite: rate **Sahi or Nahi** with a short review — the audience
  score updates immediately (stored in localStorage)
- **Certified Sahi** badge — only on titles with critic ≥ 90% AND audience ≥ 90%
- Responsive mobile + desktop design, single file, no build step, no external assets

## Seeded titles (20)

RRR, 3 Idiots, Dangal, Baahubali 2, KGF: Chapter 2, Pushpa 2, Jawan, Kantara,
Drishyam, Andhadhun, Lagaan, Sholay, Pather Panchali, Nayakan, 2018, Vikram,
Jailer, Ponniyin Selvan: I, Gully Boy, Drishyam 2.

## Run locally

Open `index.html` in any browser, or `python3 -m http.server` in this folder.

**Docs:** [Development guide](docs/DEVELOPMENT.md)

**Docs:** [Troubleshooting](docs/TROUBLESHOOTING.md)
