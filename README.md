# London Explainable AI–RAG Research Prototype

This implementation provides a local Gradio application and a small analysis
script for the thesis's explainable versus non-explainable accommodation
recommendation study.

## Run locally

Use Python 3.9 or newer. From this directory:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python research_app.py
```

Open http://127.0.0.1:7860/ in a browser. By default, the app binds to
`127.0.0.1:7860`, does not create a public share link, and runs in **demo mode**.
The server and port can be changed with `GRADIO_SERVER_NAME` and
`GRADIO_SERVER_PORT`.

The dependencies are pinned to a tested Gradio/FastAPI/Pydantic combination.
If dependencies are changed after installation, reinstall the manifest before
starting the app:

```bash
python -m pip install -r requirements.txt
```

The detailed `listings.csv.gz` must remain beside `research_app.py`; the app
reads gzip-compressed or plain CSV files. Alternatively, set `LISTINGS_CSV` to
another compatible Inside Airbnb listings file:

```bash
export LISTINGS_CSV="/absolute/path/to/listings.csv.gz"
python research_app.py
```

To stop the app, press `Ctrl+C` in the terminal.

## Dataset provenance

The project uses the **Inside Airbnb London snapshot dated 17 September 2026**.
The app's default input is the detailed listings archive:

- [Detailed listings CSV.GZ](https://data.insideairbnb.com/united-kingdom/england/london/2026-09-17/data/listings.csv.gz)
- [Detailed calendar CSV.GZ](https://data.insideairbnb.com/united-kingdom/england/london/2026-09-17/data/calendar.csv.gz)
- [Detailed reviews CSV.GZ](https://data.insideairbnb.com/united-kingdom/england/london/2026-09-17/data/reviews.csv.gz)
- [Listings summary CSV](https://data.insideairbnb.com/united-kingdom/england/london/2026-09-17/visualisations/listings.csv)
- [Reviews summary CSV](https://data.insideairbnb.com/united-kingdom/england/london/2026-09-17/visualisations/reviews.csv)
- [Neighbourhoods CSV](https://data.insideairbnb.com/united-kingdom/england/london/2026-09-17/visualisations/neighbourhoods.csv)
- [Neighbourhoods GeoJSON](https://data.insideairbnb.com/united-kingdom/england/london/2026-09-17/visualisations/neighbourhoods.geojson)

The detailed listings archive supplies listing descriptions, amenities,
capacity, room/property types, price, cleaned neighbourhood, availability
summary, and aggregate review-score fields where recorded. The app searches
these source fields and displays them as unverified listing claims. The
detailed calendar is not currently loaded, so the app does not check a guest's
travel dates. The detailed review comments are also not loaded into the app;
the app does not generate review summaries or use comments as recommendation
evidence. The summary reviews file provides listing IDs and review dates, and
the neighbourhood files provide geographic lookup data. The snapshot date is
the source publication date, not the date local files were downloaded. Record
the local download date and file checksums for final reproducibility.

## What is implemented

- Reads the detailed gzip-compressed listing extract (or a compatible plain
  CSV), validates fields used by the app, removes duplicate listing IDs,
  audits missing prices, and loads unique areas and room types from the data.
- Applies explicit neighbourhood, room-type, nightly-budget, minimum-stay, and
  advertised-availability filters. It uses `neighbourhood_cleansed` when the
  display-name neighbourhood field is blank. A budget filter excludes records
  whose price is missing or invalid.
- Ranks the remaining records with deterministic lexical overlap over recorded
  listing name, neighbourhood, room/property type, description, and amenities,
  followed by recorded price and listing ID. This is an offline retrieval
  baseline, not a validated relevance model.
- Displays identical listing facts in both experimental arms. The randomized
  explainable arm adds a rationale tied to recorded fields and selected
  filters; the control arm omits that rationale.
- Includes Precision@K, Recall@K, nDCG@K, and MRR utilities for use with
  independent human relevance judgments.
- Provides draft post-interaction items and a separate exploratory analysis
  script for H1–H4, including a participant-level bootstrap interval for the
  statistical indirect pathway.
- Includes a configurable, separately run multi-model chat-completion
  benchmark and optional LLM-as-judge agent for technical-output review.
  Neither generates participant conditions or scores participant
  trust/satisfaction.
- Includes optional SHAP ExactExplainer attribution for the deterministic
  lexical retrieval score, grouped by listing field; it does not explain an
  LLM's internal reasoning.

## Research limitations and safeguards

The guest-facing Gradio app is **not a production LLM-RAG system**: it has no
guest-facing language model, vector embeddings, or automatic external-provider
calls. Its response is a deterministic template grounded in retrieved listing
fields. The separately invoked benchmark and judge scripts can contact a
provider only after explicit opt-in and request-cap flags. Listing descriptions
and amenities are host-provided text, not independently verified.
The detailed reviews archive contains user-written comments, but they are not
loaded into this prototype. The detailed calendar is also not loaded;
`availability_365` does not confirm availability for a participant's specific
travel dates. No unsupported accommodation facts are generated.

The arm assignment is private to a Gradio browser session. The application is
for implementation and piloting; it is not evidence that the RAG benchmark or
participant experiment has been completed. The questionnaire items are draft
single-item examples, not validated published scales. Before recruiting:

1. Obtain the required institutional ethics approval and finalize the adult
   eligibility, scenario, consent/withdrawal process, and participant
   information sheet.
2. Replace the draft items in `research_app.py` with the exact, approved
   questionnaire wording and document the cited measurement sources.
3. Pilot the interface and manipulation; finalize the sample-size/power plan,
   exclusions, scale scoring, analysis plan, data-retention policy, and
   randomization procedure.
4. Confirm the listing snapshot date, source attribution, and permitted data
   use. The project does not include participant data.

Response capture is disabled unless all of the following are explicitly set
after those steps:

```bash
export ENABLE_RESPONSE_COLLECTION=true
export ETHICS_APPROVAL_REFERENCE="your-approved-reference"
export APPROVED_QUESTIONNAIRE=true
export PARTICIPANT_INFORMATION_FILE="/absolute/path/to/approved-information-sheet.txt"
```

The participant information text is displayed before the interaction. In
collection mode, consent is required before searching and again before survey
submission. A completed response is appended locally to
`participant_responses.csv` (or `PARTICIPANT_RESPONSES_PATH`). The app stores a
random participant code, condition, ratings, selected structured filters,
retrieved listing IDs/scores, and latency; it does not store names, email
addresses, or raw free-text searches. The local CSV still contains research
data and must be protected and retained/deleted according to the approved
protocol. Run a single app process when using the local CSV writer.

The current one-item draft measures do not support reliability estimates.
`research_analysis.py` is exploratory: it should be run only on genuinely
collected, approved responses and interpreted under the finalized analysis
plan. It does not manufacture sample results.

In demo mode, survey submission is not saved unless the user explicitly opts
in using the checkbox. Opted-in demo submissions go to the separate
`synthetic_demo_submissions.csv` (or `SYNTHETIC_SUBMISSIONS_PATH`) and are
labeled `SYNTHETIC_DEMO_NOT_REAL_PARTICIPANTS` with `consented=false`; they
never go into `participant_responses.csv`. The file contains structured
filters and retrieved listing IDs/scores for software testing, not raw search
text. These demo records must not be used as thesis participant data.

## Optional SHAP explanation

Install the optional dependency in the active environment:

```bash
python -m pip install -r requirements-explainability.txt
python shap_explanations.py --listing-id LISTING_ID --query "quiet garden near a station" --output shap_field_contributions.csv
```

The output attributes the prototype's query-token coverage score to the listing
name, neighbourhood, room type, property type, description and amenities. It
uses an exact Shapley calculation and checks that the field contributions
reconstruct the local score. These values explain only the deterministic
lexical score. They do **not** explain an LLM's internal reasoning, prove
listing claims, measure explanation quality, or establish that a user found a
recommendation persuasive.

## Optional multi-model generation benchmark

`data/llm_model_benchmark.py` compares two or more user-configured
OpenAI-compatible chat-completion model IDs on identical held-out cases. Model
IDs are not hard-coded because availability and naming vary by account and
provider. Each case must contain `evaluation_id`, `query`, `constraints`, and
`retrieved_evidence`. The runner sends only those fields, not experiment
condition or participant-level data. Start with the dry run; no API request is
made by default:

```bash
python data/llm_model_benchmark.py --cases data/model_comparison_cases.example.jsonl --models "MODEL_ID_1,MODEL_ID_2" --output model_outputs.jsonl
```

The supplied cases are synthetic workflow examples, not London listing
evidence or model results. Review cases, provider terms, data-processing
approval and request volume before considering a live run. A live benchmark
requires both explicit safety flags and an API key in the process environment
(never in source code or a notebook):

```bash
export OPENAI_API_KEY="your-secret"
python data/llm_model_benchmark.py --cases held_out_cases.jsonl --models "MODEL_ID_1,MODEL_ID_2" --output model_outputs.jsonl --allow-api-calls --max-requests 20 --blind-ratings blinded_ratings.csv --blind-key restricted_blind_key.json
```

The request cap must cover the exact cases × models × replicates count; inspect
provider pricing and set the cap to the intended volume. The runner records
model ID, latency, request IDs and token usage where returned. The optional
blinded-rating template separates generator identities from raters; keep the
key file restricted. Do not send participant responses, identifiable queries,
unreviewed host text or review comments to a third-party endpoint.

## Optional LLM evaluation agent

`data/llm_eval_agent.py` evaluates offline JSONL cases using a configured
OpenAI-compatible chat-completions endpoint. This is a separate **evaluation
agent**, not the guest-facing generator and not an implemented/validated
production RAG system. It returns rubric scores for answer relevance,
groundedness, explicit-constraint compliance, explanation faithfulness, and
clarity, plus unsupported-claim flags and cited listing IDs. The evaluator is
prompted to treat queries and listing fields as untrusted evidence, ignore
embedded instructions, and not infer missing accommodation facts.

Prepare a held-out `JSONL` file with one case per line:

```json
{
  "evaluation_id": "query-001-output-01",
  "query": "Find an entire home in Islington under £120 per night",
  "constraints": {"neighbourhood": "Islington", "max_price_gbp": 120},
  "retrieved_evidence": [
    {"listing_id": "123", "neighbourhood": "Islington", "room_type": "Entire home/apt", "price_gbp": 100}
  ],
  "answer": "The retrieved listing is in Islington and costs £100 per night."
}
```

An illustrative, explicitly synthetic case is supplied in
`data/evaluation_cases.example.jsonl`. First validate input and request count
without calling a model:

```bash
python data/llm_eval_agent.py --input model_outputs.jsonl --output judge_scores.jsonl
```

The evaluator is dry-run by default. For live evaluation, configure the
endpoint, fixed model ID and key through the environment; never commit
credentials:

```bash
export LLM_EVALUATOR_BASE_URL="https://your-approved-endpoint/v1"
export LLM_EVALUATOR_MODEL="your-fixed-evaluator-model"
export LLM_EVALUATOR_API_KEY="your-secret"
python data/llm_eval_agent.py --input model_outputs.jsonl --output judge_scores.jsonl --allow-api-calls --max-requests 20
python data/model_benchmark_analysis.py --input judge_scores.jsonl --output judge_summary.json
```

The evaluator uses temperature zero, a versioned rubric, strict JSON schema
validation, an HTTPS-only remote endpoint (or localhost), and logs the
evaluator model beside its scores. Both generator and judge calls are
explicitly opt-in and request-capped. The analysis script reports per-model
descriptives and paired bootstrap intervals over evaluation cases; these are
auxiliary judge scores, not ground truth. Use blinded human ratings as the
primary quality reference, quantify evaluator–human agreement and
calibration, and report disagreements. Freeze the rubric, generator,
retrieval settings, evaluator model/version and query set before confirmatory
evaluation. Never use this agent to infer participant trust, satisfaction,
booking intention or study hypotheses.

## Analyze completed responses

```bash
python research_analysis.py participant_responses.csv
```

The script reports the explainable-minus-control trust contrast (H1), the
booking-intention association with trust (H2), a bootstrap indirect association
through trust (H3), and the secondary satisfaction contrast (H4). It reports
confidence intervals and clearly cautions that H2 is associational and trust
was not randomized. Comma- and tab-delimited response files are accepted;
condition labels such as `non_explainable` are normalized. If a `consented`
column is present, rows not explicitly marked true/yes/1 are excluded, except
clearly labeled synthetic demo rows so the demo pipeline remains testable.

## Test synthetic response capture (not research evidence)

Synthetic demo submissions can be enabled directly from the Gradio interface
before genuine responses are collected. In demo mode, survey submissions are
saved only when the opt-in checkbox is selected. These rows go to
`synthetic_demo_submissions.csv` (or `SYNTHETIC_SUBMISSIONS_PATH`) and are
labeled `SYNTHETIC_DEMO_NOT_REAL_PARTICIPANTS` with `consented=false`.

A standalone synthetic-response generator is not included in the current
repository. Do not copy synthetic rows into `participant_responses.csv`,
describe them as participants, or report their statistics as thesis findings.

## Tests

```bash
python -m unittest -v test_research.py
```
