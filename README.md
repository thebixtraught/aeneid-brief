# Aeneid Brief

Weekly ~25-minute auto-generated audio brief covering space security, IR, and
adjacent national-security beats. Single subscriber. Spec lives at
[`spec/generation-spec-v2.md`](spec/generation-spec-v2.md).

## Pipeline

Seven stages, each independently runnable:

| # | Script | Purpose |
|---|--------|---------|
| 1 | `scripts/01_ingest.py` | Site-scoped search per beat → `raw-corpus.md` |
| 2 | `scripts/02_research.py` | Claude synthesizes findings + updates per-beat state |
| 3 | `scripts/03_script.py` | Claude writes the episode script |
| 4 | `scripts/04_sanity.py` | Claude audits the script; flags or regenerates |
| 5 | `scripts/05_tts.py` | ElevenLabs reads script → `audio.mp3` |
| 6 | `scripts/06_package.py` | RSS entry, episode page, email body |
| 7 | `scripts/07_deliver.py` | Push RSS, send email, upload archive |

`scripts/run_episode.py` will run all seven in order (Phase 8 of the build).

## Setup

```sh
cp .env.example .env    # fill in API keys
uv sync                 # or: pip install -e .
```

## Layout

See spec §3 for the canonical layout. Briefly:

- `config/` — beats, sources, pipeline runtime config
- `state/` — persistent agent memory (per-beat state, watch list, last-episode summary)
- `prompts/` — Claude prompts for stages 2/3/4
- `episodes/YYYY-MM-DD-epNNN/` — per-episode artifacts (corpus, notes, script, audio, metadata)
- `site/` — GitHub Pages output (RSS feed + episode pages)
- `scripts/` — pipeline stages

Per-episode artifacts (`script.md`, `research-notes.md`, `flags.md`, `sources.md`,
`episode.json`) and per-beat state files are committed to git. The audio binaries
are uploaded to GitHub Releases instead. Diffs across runs are the longitudinal
record (spec §6.2).
