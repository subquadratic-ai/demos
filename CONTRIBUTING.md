# Contributing

Thanks for helping out. Bug reports, fixes, docs and new demos are all welcome.

## Ground rules

- Be kind. Everyone here follows the [Code of Conduct](CODE_OF_CONDUCT.md).
- Report security problems privately, as described in [SECURITY.md](SECURITY.md), not in a public issue.
- Never commit an API key. `.env` is git-ignored; keep it that way.

## Reporting a bug or asking for a feature

[Open an issue](https://github.com/subquadratic-ai/demos/issues/new/choose) and pick a template. For bugs, say which demo, what you ran, what you expected and what happened. Logs help; strip your API key out of them first.

## Making a change

1. Fork the repo and create a branch from `main`.
2. Work inside the one demo folder you're changing. Each folder stands alone, so a change to `chess/` shouldn't touch `go/`.
3. Run it locally with your own SubQ key (see that folder's README).
4. Check that it builds the way CI does:

   ```bash
   # Node demos (chess, go, sudoku, playground, policy-check, refund-desk, candidate-screening)
   npm ci
   npm run build
   npm audit --audit-level=moderate
   ```

   ```bash
   # Python demos
   python -m compileall -q .
   ```

5. Open a pull request. Say what changed and why, and add a screenshot or short clip if the UI changed.

Keep pull requests small and focused. One fix or one feature each is easiest to review.

## Adding a new demo

New demos are great. A good one:

- **Stands alone** in its own top-level folder, with its own `README.md`, `.env.example` and `.gitignore`.
- **Keeps the key on the server.** The browser never sees `SUBQ_API_KEY`. Copy the pattern in `chess/snap-server.ts`.
- **Shows the probabilities.** The point of these demos is that Snap puts a probability on every option. Make that visible.
- **Uses made-up data.** No real people's personal information, and nothing you don't have the right to share.
- **Is added to CI.** Add the folder to the matrix in [`.github/workflows/ci.yml`](.github/workflows/ci.yml) and a row to the table in the root [README](README.md).
- **Has a 20-second video** in the format below, shown right under the title of its README.

The easiest start is to copy `chess/` and replace `src/chess/` with your own idea. If you're unsure whether something fits, open an issue first and ask.

## Demo videos

Every workload demo ships a 20-second video recorded from its real page, in two sizes: `output/<demo>-live-16x9.mp4` (1920×1080) and `output/<demo>-live-1x1.mp4` (1080×1080), each with a `-poster.png` still. They all follow one shape:

1. **Hook** (2.5 s): one question on a dark card, such as "Which brand asset fits this post?".
2. **The real app** at real speed, with no cuts inside the run and a "Real app · real time · no cuts" tag at the bottom. If a long stretch has to be sped up, the tag says so ("Real app · 4× speed").
3. **The results, on top of the demo.** When the run ends, the page holds on its last frame and dims, and the result cards (the time, the tokens, the decision) appear over it. Never cut to a separate screen for the results: the viewer should always see that the numbers came from the page behind them.
4. **End card** (3 s): the color SubQ lockup on white.

Every number on a result card is the page's own result from that take, not typed in by hand.

[`brand/live_cut.py`](brand/live_cut.py) builds this shape for you, so don't draw cards or edit the video by hand. Each demo keeps a small `record_live.py` (copy [`brand-match/record_live.py`](brand-match/record_live.py)) with two commands:

```bash
python record_live.py record   # drives the page with Playwright; writes takes/live-<size>.webm and .json
python record_live.py cut      # hook, recording, results over the demo, end card -> output/
```

`record` needs your demo running locally with a key. `cut` needs matplotlib and ffmpeg. Commit the `.json` from `takes/`, not the `.webm`: when the `.webm` is gone, `cut` reuses the recording from the mp4 already in `output/`, so you can change the result cards without recording again.

Put the 16:9 video under the title of the demo's README so it plays right on the page. GitHub only plays videos that were uploaded through its website, not mp4 files in the repo, so:

1. On github.com, drag `output/<demo>-live-16x9.mp4` into any comment box (an issue or your pull request). You don't need to post the comment.
2. When the upload finishes, the box shows a link like `https://github.com/user-attachments/assets/<id>`. Copy it.
3. Paste the link on its own line under the README's title and one-line description. GitHub shows it as a video player.

Keep both mp4s in `output/` too: they are the source files. Upload again and swap the link whenever you re-cut a video.

## Style

- TypeScript and React for browser demos, matching the existing folders.
- Keep dependencies few and pinned through the lockfile.
- Write READMEs in plain, short sentences.

## License

By contributing, you agree that your contributions are licensed under the [Apache 2.0 License](LICENSE).
