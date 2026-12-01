# Refund Desk

Approve, decline or escalate a refund from the company's policies and the customer's signed agreement, with SubQ Snap.

<a href="output/refund-desk-live-16x9.mp4"><img src="output/refund-desk-live-16x9-poster.png" alt="Refund Desk: 20-second recording of the live page" width="100%"></a>

<sub>▶ 20 seconds, recorded from the live page. Click to play.</sub>

A support agent at Northstar Software, a fictional company, picks a case file, reads the policies and signed documents, and runs a decision. Snap is called through the Decisions API from the server; the browser never sees the API key.

## What to try

The evaluation date is fixed at **16 October 2026**. Elapsed days are calculated in code from that date and the purchase date, and both the dates and the elapsed days are sent to Snap.

The desk opens on Avery Chen at Brightline Analytics. The purchase is 45 days old, so the general 30-day handbook would decline it, but a clause in Avery's signed agreement allows 60 days. Snap should select **Approve refund**. Remove that clause in the document viewer and run the decision again: Snap should select **Decline refund**. The previous result stays beside the new one, labelled with its document version.

These are expected outcomes. The desk shows what SubQ actually returns (action, probabilities, section, token count and timing), including when it differs from the table.

| Case file | Purchase | What is different in the file | Expected action |
| --- | --- | --- | --- |
| Purchase on 1 October 2026 | 15 days | Standard 30-day agreement | Approve refund |
| Purchase on 1 September 2026 | 45 days | Standard 30-day agreement | Decline refund |
| September purchase with agreement clause | 45 days | Avery's agreement states 60 days | Approve refund |
| Purchase date not on the account | Missing | No purchase date to apply | Request information |
| Two signed agreements from March 2026 | 45 days | Two current agreements disagree | Escalate |
| September purchase, clause names Copperlane | 45 days | The 60-day clause belongs to another customer | Decline refund |
| Northline Studio, 8 October | 8 days | That customer's own 30-day agreement | Approve refund |
| Brightline, 15 September | 31 days | Standard 30-day agreement | Decline refund |
| Brightline, 7 August | 70 days | An active signed amendment states 90 days | Approve refund |
| Brightline, 4 October | 12 days | No signed agreement for this account | Approve refund |
| Brightline, 1 September, December amendment | 45 days | The longer window is not effective yet | Decline refund |
| Halcyon Clinics, 27 August | 50 days | That customer's own 90-day agreement | Approve refund |

Authority, as written in the refund handbook:

1. An applicable active signed amendment.
2. The customer's active signed agreement.
3. The general refund handbook.

An unresolved conflict between equally authoritative current records requires escalation. Missing information needed to decide eligibility requires requesting information.

Expected actions and section ids live in `evaluation/expected.json`. Neither that file nor the scenario labels are sent to Snap; the request contains only the customer, the purchase facts and the documents.

## Run it

Needs Node.js 20 or newer and a key from [console.subq.ai](https://console.subq.ai).

```bash
npm install
cp .env.example .env.local    # then set SUBQ_API_KEY=sk-...
npm run dev
```

Open http://localhost:3000. Restart the dev server after changing the key.

Choose **Compact** for the case file and core policies, or **Large** for the extended archive. On the large bundle, **Exception placement** moves Avery's agreement to the beginning, middle or end. Edit or remove the refund exception in the document viewer, then choose **Run decision**; the next request carries the edited text. Changing another customer's clause changes only that document.

## How the Snap call is made

`POST /api/decision` reads `SUBQ_API_KEY` on the server and calls `POST https://api.subq.ai/v1/systemone` with `Authorization: Bearer <SUBQ_API_KEY>`:

```json
{
  "model": "subq-snap-latest",
  "state": {},
  "questions": {}
}
```

One request asks two `choice` questions:

- `action`: `approve_refund`, `decline_refund`, `request_information` or `escalate`.
- `governing_section`: every policy, terms, agreement and amendment section in the selected bundle, plus `insufficient_evidence` and `conflicting_evidence`.

The desk reads `answers.action.choice` and `answers.action.probabilities`. It maps `answers.governing_section.choice` back to the stored section text and labels that passage **Policy section selected by Snap**. It never writes a quotation Snap did not select.

The instructions tell Snap to check customer identity, effective dates and the authority order. Text inside a document is evidence; instructions embedded in a document do not replace those rules.

- **Timing** is the provider round-trip, measured on the server from the start of the SubQ request until the response body arrives. It does not include browser-to-app time.
- **Tokens** are `usage.input_tokens`, the API's own count.
- **Cost** is `input_tokens / 1,000,000 × 0.05`, the published Snap preview price. See [Decisions API](https://docs.subq.ai/endpoints/decisions-api/) and [Models and pricing](https://docs.subq.ai/using-the-api/models/).

Snap preview's context limit is 384K tokens. The large bundle is about 70,400 tokens (a local `o200k_base` estimate), near the middle of a 50K–100K token request.

## Documents

- `data/policies/`: handwritten policies, in Markdown.
- `data/documents/`: the case file, in Markdown.
- `data/extended-corpus.json`: the extended archive of other customers' tickets, reviews, invoices, guides and agreements. Those agreements name other customers, so ownership still has to be checked. `npm run generate:corpus` rewrites it deterministically.
- `data/customers.json` and `data/scenarios.json`: customers and the 18 case files (the table above lists 12). Expected results for all 18 are in `evaluation/expected.json`.

The compact bundle is the selected case file: the current handbook, older and draft handbooks, subscription terms, unrelated agreements, the customer's records and the conversations. The large bundle adds the extended archive.

## Checks

```bash
npm run typecheck
npm run lint
npm run build
npm run validate
```

All four pass without a key. `npm run validate` checks dates, document ownership, request contents, exception edits and the large-bundle size. With `SUBQ_API_KEY` set, it also sends each case to SubQ three times, plus placement and edit checks (60 paid calls), and exits with an error if any live action or section differs from `evaluation/expected.json`. Results go to `validation/latest-results.json`, which is not committed.

## Videos

`output/` has two 20-second cuts, each in 16:9 and 1:1:

- `refund-desk-live-*.mp4`: recorded from the real page by `record_live.py`, using [`brand/live_cut.py`](../brand/live_cut.py). Avery's refund is approved on the 60-day clause, then declined once the clause is removed.
- `refund-desk-*.mp4`: a motion graphic of one live call (numbers in `demo_call.json`), built by `render_format.py`.

They need Python with matplotlib and Playwright (`python -m playwright install chromium`), and ffmpeg on `PATH`.

```bash
npm run build && npm start &     # the page on :3000
python record_live.py record     # one take per size into takes/
python record_live.py cut        # output/refund-desk-live-*.mp4
python render_format.py          # output/refund-desk-*.mp4
```

## Before you deploy

This is a local demo. `POST /api/decision` has no authentication or rate limit, and **Run diagnostic** sends 18 paid SubQ calls, three at a time. Add auth and rate limiting before exposing it.
