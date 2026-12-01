# Context Curation

SubQ Snap reads a whole repository once and hands a coding agent only the files and lines a change needs. Same task, same model, fewer input tokens.

<a href="output/context-curation-live-16x9.mp4"><img src="output/context-curation-live-16x9-poster.png" alt="Context Curation: 20-second recording of the live page" width="100%"></a>

<sub>▶ 20 seconds, recorded from the live page. Click to play.</sub>

## How it works

[`live/`](live/) runs on the current public [true-myth](https://github.com/true-myth/true-myth) TypeScript repository with SubQ Snap on the production API. `live/curate.py` makes two calls:

1. The whole repository (89 tracked text files, about 246K tokens) and a task go to Snap in **one request**, with one yes/no question per file. Files at p ≥ 0.3 are kept.
2. The kept files go back, cut into top-level blocks, with one yes/no question per block. The kept blocks become the line ranges in the agent's context packet.

On 2026-11-20 it kept `src/maybe.ts`, `src/task.ts` and `src/result.ts` (next best 0.06) and four line ranges, 636 of 23,149 lines, in about 1.5 s + 1.4 s.

## Run it

Needs Python 3.11+ and `git`. `curate.py` and `server.py` use the standard library only.

```bash
cd live
printf "SUBQ_API_KEY=sk-...\n" > .env   # your key from console.subq.ai
python curate.py --fetch                # clone true-myth at the pinned commit, run both passes once
python server.py                        # http://localhost:8090
```

`server.py` takes an optional port (`python server.py 8095`) and binds to 127.0.0.1 only. `.env` is gitignored; never commit a key.

## The agent trial

The "48% fewer tokens" figure comes from an earlier recorded agent trial of a change to true-myth (56 files). Both arms passed the hidden tests 96/96; the only difference was how much the agent read.

| Arm | LLM input tokens | Requests | File reads |
| --- | --- | --- | --- |
| Agent alone | 5.91M | 110 | 46 |
| Agent + decision model | 3.06M | 32 | 15 |

That is 48% fewer input tokens on this task, from one trial per arm. `series.json` holds the per-request token series for both runs and `curation.json` holds the file scores and line ranges the decision model returned. The live page uses its own task wording, so its numbers are separate from this trial.

## Videos

`output/` has two pairs of 20-second cuts, each in 16:9 and 1:1:

- `context-curation-live-*.mp4`: recorded from the live page by `live/record_live.py` (using [`brand/live_cut.py`](../brand/live_cut.py)). The "48% fewer tokens" line on the last card is the trial above, labelled as an earlier agent trial.
- `context-curation-*.mp4`: a motion graphic of the trial, built by `render_format.py` from `curation.json` and the totals above. No network or key needed.

To rebuild them you need the packages in `requirements.txt` and ffmpeg on `PATH` (or set `FFMPEG` to its path):

```bash
pip install -r requirements.txt
python -m playwright install chromium   # only for the live recording
python render_format.py                 # the motion graphic, about 40 s

cd live                                 # the live recording, with server.py running
python record_live.py record            # one take per size into live/takes/
python record_live.py cut               # output/context-curation-live-*.mp4
```
