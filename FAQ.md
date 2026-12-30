# SahiNahi — FAQ

## What is this?

Indian movie review aggregator: reviews are marked Sahi (fresh) or Nahi (rotten) and a title score is the percentage of Sahi reviews. Static site, live on GitHub Pages.

## Who made it?

AKAS (Aksara Labs). See the README for the full story and credits.

## How do I check it works?

Run the project check from the repository root:

```bash
python3 -c "import pathlib; h=pathlib.Path('index.html').read_text(); assert '<title' in h.lower()"
```

CI runs the same path on every pull request.

## Is it safe to use with real money / real data?

Static front-end only. Review data shown is sample/aggregated content; do not add personal data or API keys to the page.

## Can I copy or modify it?

Check the `LICENSE` file in this repository; it states the terms. Keep the
copyright and licence notices when you reuse the code.

## Where do I report a bug or ask for a feature?

Open a GitHub issue using the templates in `.github/ISSUE_TEMPLATE/`.
Never paste secrets or personal data into an issue.
