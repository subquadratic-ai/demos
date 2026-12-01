# Screen Scout

Age-gate a show or YouTube video from its full transcript, with SubQ Snap.

<a href="output/screen-scout-live-16x9.mp4"><img src="output/screen-scout-live-16x9-poster.png" alt="Screen Scout: 20-second recording of the live app" width="100%"></a>

<sub>▶ 20 seconds, recorded from the live app. Click to play.</sub>

## How it works

Snap reads a transcript, one 60-second window or chapter at a time, and returns probabilities for profanity, violence, scary content, sexual content, substance use, difficult themes, hidden ads and signs of AI-generated content, plus an age gate over `<6`, `6-9`, `10-12` and `13+`.

The app ships four public YouTube examples, each testing a different age tier:

- **Blippi**: clean educational content. Expected: all low, age 3+. The baseline that shows Snap doesn't false-alarm on real kids' content.
- **Vlad and Niki**: a second clean baseline. Expected: all low, age 3+.
- **Tween romance**: Gacha Life love stories marketed to kids, with crushes, a first kiss and boyfriend/girlfriend themes. Expected: `sexual_content` flag, age 10+. Content a parent of an 8-year-old wouldn't sign up for.
- **Mislabeled as kids**: adult content tagged as kids' content (Don't Hug Me I'm Scared, a puppet horror series reported as miscategorized). Expected: `scary`, `violence` and `difficult_themes` flags, age 13+.

For long context, `scripts/analyze_full_season.py` sends a whole series of episode transcripts to Snap in one call.

## Setup

Needs Python 3.11+.

```bash
cp .env.example .env     # add your SUBQ_API_KEY
uv venv
uv pip install -e .
```

## Run the web app

Paste a YouTube URL and watch Snap work through it in real time: the age rating, the flags and the flagged moments.

```bash
uv run streamlit run app/streamlit_app.py
```

It opens at http://localhost:8501, with one-click buttons for the four examples above.

Each 60-second transcript window is one Snap call. To bound cost, a single video is capped at its first 60 windows (set `SCREEN_SCOUT_MAX_CHUNKS` to change it) and each playlist video at 30. Fetched transcripts are cached under `data/cache/` so repeat runs skip YouTube.

## Run the scripts on your own transcripts

No transcripts ship with this repo (`data/` is gitignored). Put your own episode transcripts (`.txt` or `.srt`, one file per episode) in:

```
data/series/blippi/
data/series/vlad_and_niki/
data/series/tween_romance/
data/series/mislabeled_as_kids/
```

Then run:

```bash
uv run python scripts/run_demo.py
```

It runs a smoke test, a per-episode grid for each series (`out/series_<name>.html`), and a full-series single call on `mislabeled_as_kids` (`out/`). If a directory is missing, it says which and exits.

| Script | Purpose |
| --- | --- |
| `scripts/smoke_test.py` | Check the Snap API wiring and question wording |
| `scripts/analyze_youtube.py <url>` | One YouTube video |
| `scripts/analyze_youtube_batch.py --urls-file ...` | A batch of YouTube videos, as a grid |
| `scripts/analyze_show.py <path>` | One local show or movie transcript |
| `scripts/analyze_series.py <dir>` | A directory of episodes, as a grid |
| `scripts/analyze_full_season.py <dir>` | A whole series in one Snap call |
| `scripts/run_demo.py` | All of the above against your transcripts in `data/series/` |

## Layout

```
screen_scout/
├── snap_client.py     # SubQ Snap API wrapper
├── schema.py          # content categories and age-gate questions
├── youtube.py         # YouTube transcript fetch
├── show.py            # local .txt / .srt loader
├── series.py          # directory-of-episodes loader
├── chunker.py         # transcript → windowed chunks
├── analyzer.py        # chunks → Snap calls → Report
├── batch.py           # analyze multiple items as a BatchReport
├── viewer.py          # Report → single-item HTML viewer
└── grid_viewer.py     # BatchReport → grid HTML viewer

scripts/               # the command-line scripts above
app/streamlit_app.py   # the web app
data/                  # not in the repo (gitignored): cache/ and your series/
```

## Transcripts

This repo contains no show transcripts. The web app fetches public YouTube captions on demand. For the scripts, use transcripts you have the rights to use: your own, public-domain or synthetic.

## Videos

`output/` has two 20-second cuts, each in 16:9 and 1:1:

- `screen-scout-live-*.mp4`: recorded from the Streamlit app by `record_live.py`, using [`brand/live_cut.py`](../brand/live_cut.py). YouTube marks the 30-minute Gacha Life example Family Safe; Snap reads the whole transcript and flags the romantic content, with the moment it found.
- `screen-scout-*.mp4`: a motion graphic of one live call on the same video (numbers in `demo_call.json`), built by `render_format.py`.

To rebuild them, install the `video` extra (matplotlib and Playwright) and have ffmpeg on `PATH`:

```bash
uv pip install -e ".[video]"
playwright install chromium
uv run streamlit run app/streamlit_app.py --server.headless true &
python record_live.py record     # one take per size into takes/
python record_live.py cut        # output/screen-scout-live-*.mp4
python render_format.py          # output/screen-scout-*.mp4
```

## Not yet supported

- Audio transcription when a video has no transcript
- Side-by-side comparison with a general-purpose LLM
- Thumbnail analysis for YouTube
- Caching Snap responses (only transcripts are cached today)
