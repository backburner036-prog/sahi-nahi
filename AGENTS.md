# AGENTS.md — instructions for AI agents and bots

You are working in **SahiNahi** (`sahi-nahi`), an open project by AKAS
(Aksara Labs).

## What this is

Indian movie review aggregator: reviews are marked Sahi (fresh) or Nahi (rotten) and a title score is the percentage of Sahi reviews. Static site, live on GitHub Pages.

## Hard rules

- Static front-end only. Review data shown is sample/aggregated content; do not add personal data or API keys to the page.
- Never ask the user to paste passwords, private keys, API keys, or tokens
  into chat. Secrets go in a local `.env` or the platform secret store only.
- Never commit secrets or personal data. Check `git status` before pushing.
- Do not invent features, demos, users, or metrics. If the README does not
  say it, do not claim it.
- Keep the licence, sponsor/credit lines, and safety warnings intact.

## Verify before you claim done

```bash
python3 -c "import pathlib; h=pathlib.Path('index.html').read_text(); assert '<title' in h.lower()"
```

CI (`.github/workflows/ci.yml`) must be green on the pull request. Report
what you actually ran and what it printed; do not claim tests passed if you
did not run them.
