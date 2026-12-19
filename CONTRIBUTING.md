# Contributing to Creative Radar

Thanks for helping improve Creative Radar, a daily creative-industry briefing for filmmakers, editors and designers, with a focus on Malayalam and Indian creators.

## Adding RSS sources

Sources are configured in `config/sources.json` — no code change is needed to add a feed. Append an object in the same format as the existing entries:

```json
{
  "id": "unique-source-id",
  "name": "Source Name",
  "category": "malayalam-kerala",
  "url": "https://example.com/feed.xml",
  "homepage_url": "https://example.com/",
  "type": "rss",
  "trust_level": "reputable",
  "enabled": true,
  "description": "What this source covers.",
  "tags": ["malayalam", "kerala", "filmmaking"]
}
```

- Verify the feed URL returns live RSS/Atom before submitting.
- Use a unique `id`, an existing category where possible, and honest `trust_level` (`official`, `reputable`, or `community`).
- Keep the JSON valid (mind commas between objects).

## Running tests

```bash
pip install -r requirements.txt
python -m pytest tests/ -v
```

Please make sure tests pass before opening a pull request. The GitHub Actions pipeline also runs the test suite on every run.

## Issues and pull requests

- Open an issue for bugs, broken feeds, or source suggestions, with links and dates where relevant.
- For pull requests, keep changes focused, describe what changed and why, and reference the related issue (for example `closes #1`).
- Never commit secrets, API keys, or app passwords — use GitHub Actions secrets.
