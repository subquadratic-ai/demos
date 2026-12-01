# Site Inspection

Check construction photos against a written site safety policy with SubQ Snap.

<a href="output/site-inspection-live-16x9.mp4"><img src="output/site-inspection-live-16x9-poster.png" alt="Site Inspection: 20-second recording of the live page" width="100%"></a>

<sub>▶ 20 seconds, recorded from the live page. Click to play.</sub>

## How it works

- `data/policy.md` is a fictional 23-rule site safety policy: PPE, fall protection, ladders, scaffolds, trenches and rigging.
- `data/photos/` holds eight NIOSH photos, public domain (US government), from Wikimedia Commons. Credits and source links are in `data/photos.json`.

`inspect_photos.py` sends one request per photo, all at once. Each request carries the whole policy as state and the photo in the request's `images` field, and asks two questions:

- a choice over every rule plus "none": which rule is broken?
- a yes/no: does the work follow the rules?

The verdict is computed in code: a photo is flagged when the yes/no comes back below 0.5.

## Run it

Needs Python 3.11+ (tested on 3.12). `inspect_photos.py` and `server.py` use the standard library only.

```bash
printf "SUBQ_API_KEY=sk-...\n" > .env
python inspect_photos.py          # the four photos the page shows
python inspect_photos.py --all    # all eight
python server.py                  # the page, http://localhost:8092
```

`server.py` takes an optional port (`python server.py 8095`) and binds to 127.0.0.1 only.

## Results

Measured 2026-11-20: the four page photos in 3.0–3.6 s, about 2,400 tokens each.

| Photo | Result |
| --- | --- |
| Workers at height, no fall protection | flagged, 2.1 Six-foot rule (conforms 0.18–0.19) |
| Framer on a ladder with fall arrest | follows the rules (0.54–0.58) |
| Frayed web sling | flagged, 6.2 Damaged slings (0.03; rule p 0.94) |
| Ladder in a trench, training day | follows the rules (0.54–0.56) |

**Why the page shows four photos, not eight.** Three of the other four are framing photos with workers at or near the top of a stepladder. Snap flagged them under 3.2 or 2.2, which is defensible but borderline. The fourth is an eyebolt that NIOSH captions as improper, but the defect isn't visible in the photo, and Snap cleared it. The page shows the four whose right answer is clear from the photo itself.

Snap takes up to four images per request. One request with all four photos gives the same verdicts in 6–8 s; four requests at once is faster, so the page uses that.

## Recording the video

`output/site-inspection-live-16x9.mp4` and `-1x1.mp4` are 20-second cuts recorded from the page by `record_live.py`, using [`brand/live_cut.py`](../brand/live_cut.py). To rebuild them:

```bash
pip install -r requirements.txt       # matplotlib, numpy, Pillow, Playwright
python -m playwright install chromium
python server.py &                    # the page
python record_live.py record          # one take per size into takes/
python record_live.py cut             # output/site-inspection-live-*.mp4
```

ffmpeg must be on `PATH` (or set `FFMPEG` to its path). To record from a server on another port, set `APP_URL=http://localhost:8095/`.
