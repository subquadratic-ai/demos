<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/lockup-white.svg">
    <img alt="Subquadratic" src=".github/assets/lockup-color.svg" width="360">
  </picture>
</p>

<h3 align="center">SubQ Demos</h3>

<p align="center">
  Small, open-source apps that show <strong>SubQ Snap</strong> making decisions, with the probability it puts on every option.
</p>

<p align="center">
  <a href="https://github.com/subquadratic-ai/demos/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/subquadratic-ai/demos/actions/workflows/ci.yml/badge.svg"></a>
  <a href="LICENSE"><img alt="License: Apache 2.0" src="https://img.shields.io/badge/license-Apache%202.0-blue.svg"></a>
  <a href="CONTRIBUTING.md"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg"></a>
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> ·
  <a href="#the-demos">The demos</a> ·
  <a href="#how-the-demos-are-built">How they're built</a> ·
  <a href="CONTRIBUTING.md">Contributing</a> ·
  <a href="https://docs.subq.ai/endpoints/decisions-api/">API docs</a>
</p>

---

Every demo here runs on **SubQ Snap** (`subq-snap-preview`) through the [SubQ Decisions API](https://docs.subq.ai/endpoints/decisions-api/). Three play a game against Snap, the playground asks Snap about your own documents, and the rest are real workloads: screening, policy checks, ranking and inspection.

Each folder stands alone. Copy the one you want, add an API key, and it runs.

## Quick start

You need **Node.js 20.19+** (or 22.12+) and a SubQ API key from the [SubQ Console](https://console.subq.ai).

```bash
git clone https://github.com/subquadratic-ai/demos.git
cd demos/chess            # or go, sudoku, playground
cp .env.example .env      # then paste your key after SUBQ_API_KEY=
npm install
npm run dev
```

Open the URL Vite prints and play. The other demos have their own run steps in their README.

## The demos

### Games and playground

Vite + React. Run them with the quick start above.

| Demo | What you'll see |
| --- | --- |
| [Chess](chess/) | Play a full game. Before every reply, Snap puts a probability on each legal move and shows you all of them. |
| [Go](go/) | A 9×9 game. See where Snap is looking before each stone lands. |
| [Sudoku](sudoku/) | Snap fills a cell only when it's sure. Watch it solve, or race it. |
| [Playground](playground/) | Add a document, ask multiple-choice questions about it, and see the probability Snap gives every answer. Includes candidate screening, lead qualification and ticket triage examples. |

### Workloads

| Demo | What you'll see | Stack |
| --- | --- | --- |
| [Policy Check](policy-check/) | One claim against a whole 380-page rulebook. Snap names the clause it breaks. | Next.js |
| [Refund Desk](refund-desk/) | Approve, decline or escalate a refund from the policies and the signed agreement. | Next.js |
| [Candidate Screening](candidate-screening/) | Screen resumes against a job description, requirement by requirement. Demo only, not for real hiring. | Next.js |
| [Screen Scout](screen-scout/) | Age-gate a show or YouTube video from its full transcript. | Python 3.11+ |
| [Listing Match](listing-match/) | Screen every listing in a city, cover photos included, against a guest's brief. | Python 3.11+ |
| [Brand Match](brand-match/) | Rank a brand's whole 250-asset library against a new upload, in one request. | Python script |
| [Site Inspection](site-inspection/) | Check construction photos against a written site safety policy. | Python script |
| [Context Curation](context-curation/) | Snap reads a whole repo once and hands a coding agent only the files and lines that matter. | Python script |

Each workload folder has an `output/` folder with two 20-second videos (16:9 and 1:1) recorded from the real page: a hook, the real app at real speed, the results shown over the demo, and the SubQ logo. The scripts that cut them (`record_live.py`, `render_format.py`) share [`brand/`](brand/): the logos, the IBM Plex fonts and the record-and-cut helper. They need matplotlib, Playwright and ffmpeg. See [Demo videos](CONTRIBUTING.md#demo-videos) for the format.

## How the demos are built

The game and playground demos share one shape:

- **The app runs in the browser.** Rules, the board and the prompt Snap sees all live in `src/<game>/` (the playground's examples live in `src/playground/presets.ts`).
- **Your API key stays on your machine.** The browser calls `/api/decide`, a route served by the local Vite server (`snap-server.ts`). It checks the request, adds your key and forwards it to the Decisions API. The key is never sent to the browser or put in the build.
- **One question per decision.** Each move is a `choice` question whose options are the legal moves. Snap answers with a choice plus a probability for every option, which the app draws on the board. The playground sends up to 16 of your own questions in one request.

The workload demos follow the same idea: the key stays server-side, and every decision comes back with a probability for each option.

## Building your own

Copy an existing folder, replace `src/<game>/` with your game, and point `src/App.tsx` at it. `src/snap.ts` (`useSnapTurn`) handles asking Snap, showing its probabilities and playing its choice.

Built something you'd like to share? Open a pull request. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Before you deploy

These are demos, not hosted services. None of the local API routes has auth or rate limiting, and every request spends your SubQ credits, so don't deploy one publicly as-is. The local servers only accept same-origin JSON requests and listen on `localhost`.

## Contributing

Bug reports, fixes and new demos are all welcome. Start with [CONTRIBUTING.md](CONTRIBUTING.md), and please follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## Security

Please don't report vulnerabilities in a public issue. See [SECURITY.md](SECURITY.md) for how to report one privately and how to keep your API key safe.

## License

The code is licensed under [Apache 2.0](LICENSE). The IBM Plex fonts in `brand/fonts/` are under the [SIL Open Font License](brand/fonts/OFL.txt). The Subquadratic and SubQ names and logos are trademarks of Subquadratic and aren't covered by the code license.
