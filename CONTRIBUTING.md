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

The easiest start is to copy `chess/` and replace `src/chess/` with your own idea. If you're unsure whether something fits, open an issue first and ask.

## Style

- TypeScript and React for browser demos, matching the existing folders.
- Keep dependencies few and pinned through the lockfile.
- Write READMEs in plain, short sentences.

## License

By contributing, you agree that your contributions are licensed under the [Apache 2.0 License](LICENSE).
