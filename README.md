# luther-contabulate

Search Luther's German Bible by token, phrase, and regex across testaments, books, chapters, verses, and verse text.

This repo contains:

- A Python build pipeline (`build.py`) that reads an OSIS XML source in `osis/`.
- A static web UI in `docs/` for GitHub Pages.
- Python and Playwright smoke tests for data and UI behavior.

## Corpus

- Source: `osis/deu-luther1912.osis.xml`
- Upstream family: [seven1m/open-bibles](https://github.com/seven1m/open-bibles)
- Edition: Luther 1912 OSIS text
- Scope: Old Testament + New Testament
- Default build excludes apocrypha/deuterocanon
- The build prefers `deu-luther1912.osis.xml` when present and falls back to other OSIS XML files only if needed.

## Build Data

Generate or regenerate the site data:

```bash
python3 build.py
```

Outputs:

- `docs/data/plays.json` for books
- `docs/data/chunks.json` for verses
- `docs/data/tokens.json`, `tokens2.json`, `tokens3.json`
- `docs/lines/all_lines.json` for verse-text search
- `docs/commentary/*.json` for lazy-loaded individual historical comments

## Run Locally

```bash
python3 -m http.server 8766 -d docs
```

Then open [http://localhost:8766](http://localhost:8766).

## Tests

Python:

```bash
python3 -m unittest tests.test_build_output test_parse_play -v
```

Playwright:

```bash
npm install
npx playwright install
npx playwright test
```

## Notes

- Generated JSON under `docs/data/` and `docs/lines/` is committed output for the static site.
- Commentary counts and readable comment records come from the HistoricalChristianFaith Commentaries Database; see `commentary/README.md` for regeneration and rights handling.
- The frontend preserves the Bible Contabulate interaction model while remapping the hierarchy to testament/book/chapter/verse.
- Tokenization preserves German letters, including umlauts and `ß`, in both the build output and browser-side verse search.

## English dictionary reading aids

The lookup above the term field inserts corpus-linked German spelling patterns. Word views include English dictionary glosses and lemmas; phrase views show word-by-word glosses, not translations. Long pattern headers have hover text and a more/less toggle. Missing dictionary data does not prevent exploration.

Definitions/inflections: English Wiktionary via Kaikki (2026-10-30), CC BY-SA 3.0 / GFDL. See `docs/sources.html`. The pinned extract in `source_text/lexicon/` permits offline builds; regenerate with `python3 scripts/kaikki_extract.py DICTIONARY.jsonl docs/data/tokens.json source_text/lexicon/wiktionary-extract.json --language de --url https://kaikki.org/dictionary/German/kaikki.org-dictionary-German.jsonl --published 2026-10-30`, then update its SHA-256 in `scripts/glossary.py`. The extractor excludes auxiliary labels from inflection tables. Homographs retain separate parts of speech; possessive declensions have a reviewed priority rule. Counts are spelling counts, not context-disambiguated semantic counts. Historical spellings and names can lack glosses.
