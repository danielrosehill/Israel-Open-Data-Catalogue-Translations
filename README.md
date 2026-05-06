# Israel Open Data Catalogue — Title & Description Translations

A reusable Hebrew → English translation mapping for every dataset on
[data.gov.il](https://data.gov.il), Israel's official open-data portal.

The portal's UI is Hebrew-only; this file is intended as a drop-in lookup
layer for tools, dashboards, and research workflows that need readable
English labels and descriptions for the catalogue.

## Layout

```
translations.json              ← always-latest pointer (mirrors most recent snapshot)
snapshots/
  2026-05-06/
    translations.json          ← immutable point-in-time export
    README.md
  …
```

- **`translations.json`** at the repo root tracks the most recent snapshot
  and is what most consumers should pin against.
- **`snapshots/<YYYY-MM-DD>/translations.json`** is an immutable copy from
  that date — useful for reproducible research and diffing across snapshots.

The JSON is keyed by dataset slug (the same identifier used by
`https://data.gov.il/dataset/<slug>` and the CKAN API's
`package_show?id=<slug>`).

### Schema

```json
{
  "<dataset-slug>": {
    "hebrew_title": "…",
    "hebrew_notes": "…",
    "english_title": "…",
    "english_description": "…",
    "source_hash": "16-char sha256 of (title|notes)",
    "model": "google/gemini-2.0-flash-001",
    "translated_at": "YYYY-MM-DD"
  }
}
```

`source_hash` is included so future updates can re-translate **only** the
entries whose Hebrew source has changed since the last snapshot.

## Coverage (2026-05-06 snapshot)

- **1193 datasets** translated across **60 publishing organisations**
- Translations produced by Google **Gemini 2.0 Flash** via OpenRouter
- One-pass cost: **~$0.05 USD** for the full catalogue

## Usage

```python
import json, urllib.request

trans = json.load(open("translations.json"))

# Look up an English label for a dataset returned by the CKAN API
slug = "flydata"
print(trans[slug]["english_title"])         # "Flight Data"
print(trans[slug]["english_description"])   # full English summary
```

## Related projects

- **Pipeline + PDF catalogue:**
  <https://github.com/danielrosehill/Israel-Open-Data-Resources>
- **Bilingual PDF catalogue (HuggingFace):**
  <https://huggingface.co/datasets/danielrosehill/Israel-Open-Data-Catalogue>

## Licence

MIT. Attribution to Daniel Rosehill is appreciated. The underlying Hebrew
metadata is published by the Government of Israel under the standard
data.gov.il terms.
