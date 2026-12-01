# Candidate Screening

Screen a stack of resumes against one job description, requirement by requirement, with SubQ Snap.

<a href="output/candidate-screening-live-16x9.mp4"><img src="output/candidate-screening-live-16x9-poster.png" alt="Candidate Screening: 20-second recording of the live page" width="100%"></a>

<sub>▶ 20 seconds, recorded from the live page. Click to play.</sub>

> [!WARNING]
> **Demo only. Do not use it for real hiring decisions.** Automated screening of job candidates is regulated in many places (for example NYC Local Law 144 and the EU AI Act), with bias-audit, notice and human-oversight duties this demo does not meet.

Snap makes narrow judgments; the app's code decides what happens next (advance, review or reject) and ranks the candidates.

## How it works

1. You attach a **job description** (paste or upload, not both) and **one or more resumes** (PDF, DOCX, TXT or MD). Limits: 5 MB per file, 20 resumes per run.
2. The server extracts the text from each file and sends one Decisions API request per candidate, with the job description and resume as `state`.
3. For each candidate Snap answers four questions:

   | Question | Type | What it means |
   | --- | --- | --- |
   | `advance` | `noul` | Yes/no gate: move to a recruiter screen? |
   | `recommendation` | `choice` | `strong_advance` / `advance` / `maybe` / `reject` |
   | `skills_match` | `score` | Weak → Partial → Strong match against the job description |
   | `seniority` | `score` | Below → At → Above the role's level |

4. Code in [`lib/screening.ts`](lib/screening.ts) combines the answers into a next step and a ranking. Low-confidence or `maybe` cases go to a human for review.

The key stays on the server. [`lib/decisions.ts`](lib/decisions.ts) is the thin API client, with retry and backoff on `429` and `503`.

## Run it

Needs Node.js 22 or newer.

```bash
cp .env.example .env.local   # then paste your SUBQ_API_KEY
npm install
npm run dev
```

Open http://localhost:3000. [`sample-data/`](sample-data/) has a job description and a few resumes you can drag in to see a ranked result straight away.

For a production build, run `npm run build && npm start`. `npm run lint` runs ESLint.

Environment variables (server-side only):

| Variable | Default | Notes |
| --- | --- | --- |
| `SUBQ_API_KEY` | (required) | `SNAP_API_KEY` or `SNAP_KEY` are read as fallbacks. |
| `SUBQ_MODEL` | `subq-snap-latest` | `SNAP_MODEL` is read as a fallback. |
| `SUBQ_BASE_URL` | `https://api.subq.ai/v1` | |

All Snap calls in one run share a 55 s budget. Past that the API returns a 504 and asks you to try fewer resumes.

## Tuning

Everything you'd adjust for a real pipeline is in code, not prompts:

- **Questions:** `SCREENING_QUESTIONS` in `lib/screening.ts`.
- **Thresholds:** `ADVANCE_THRESHOLD` and `CONFIDENCE_THRESHOLD` in the same file. Set these from your own labeled data.
- **Ranking:** `rankScore` in `screenCandidate`.
- **Concurrency:** `CONCURRENCY` in `app/api/screen/route.ts`.

## Recording the video

`output/candidate-screening-live-16x9.mp4` and `-1x1.mp4` are 20-second cuts recorded from the page by `record_live.py`, using [`brand/live_cut.py`](../brand/live_cut.py). It needs Python with matplotlib and Playwright (`python -m playwright install chromium`), and ffmpeg on `PATH`.

```bash
npm run build && npm start &     # the page on :3000
python record_live.py record     # one take per size into takes/
python record_live.py cut        # output/candidate-screening-live-*.mp4
```

## Before you deploy

This is a local demo. `/api/screen` has no authentication or rate limit, and every run spends your SubQ credits. Add auth and rate limiting before exposing it.
