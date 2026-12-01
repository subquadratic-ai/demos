# Brand Match

Rank a brand's whole 250-asset library against a new customer upload, in one SubQ Snap request.

<a href="output/brand-match-live-16x9.mp4"><img src="output/brand-match-live-16x9-poster.png" alt="Brand Match: 20-second recording of the live page" width="100%"></a>

<sub>▶ 20 seconds, recorded from the live page. Click to play.</sub>

## How it works

Fernwell is a fictional healthy-living brand with written guidelines and a 250-asset library. Each asset is a text description of a photo, the kind an image-to-text model would write. About one in eight assets is deliberately off-brand. `data/build.py` generates the library deterministically into `data/library.json`.

One request (`rank.py`) carries the guidelines and the upload and asks two questions:

- `match`: one choice over all 250 assets. Snap returns a probability for every asset, and the ranking is those probabilities, sorted in code.
- `on_brand`: one yes/no. Below 0.5, the page holds the upload instead of tagging it.

## Run it

Needs Python 3.11+ (tested on 3.12). `rank.py` and `server.py` use the standard library only.

```bash
printf "SUBQ_API_KEY=sk-...\n" > .env
python rank.py          # top ten in the terminal
python server.py        # the page, http://localhost:8091
```

`server.py` takes an optional port (`python server.py 8095`) and binds to 127.0.0.1 only.

## Results

Measured 2026-11-20 on `subq-snap-latest`: about 0.5 s and 7,368 tokens per request.

- The market-ride upload tags to FW-212 (p 0.72–0.89 across runs; the runner-up is the same scene in evening light), on-brand 0.9997.
- The same ride with beer and donuts matches the same scene but scores on-brand 0.003, so it is held.

## Recording the video

`output/brand-match-live-16x9.mp4` and `-1x1.mp4` are 20-second cuts recorded from the page by `record_live.py`, using [`brand/live_cut.py`](../brand/live_cut.py). To rebuild them:

```bash
pip install -r requirements.txt       # matplotlib, numpy, Pillow, Playwright
python -m playwright install chromium
python server.py &                    # the page
python record_live.py record          # one take per size into takes/
python record_live.py cut             # output/brand-match-live-*.mp4
```

ffmpeg must be on `PATH` (or set `FFMPEG` to its path). To record from a server on another port, set `APP_URL=http://localhost:8095/`.
