# 🥚 NestEgg — Hyper-Secure Micro-Budgeting & Vendor Negotiator

**A privacy-first, two-agent AI concierge that audits every household subscription, then writes the negotiation scripts and cancellation letters to fight your bills.**

Built for the Kaggle **5-Day AI Agents** capstone · Powered by **Gemini 2.5 Flash** · Deployed on **Streamlit**

[![Kaggle Notebook](https://img.shields.io/badge/Kaggle-Notebook-20BEFF?logo=kaggle&logoColor=white)](#)
[![Streamlit App](https://img.shields.io/badge/Streamlit-Live%20App-FF4B4B?logo=streamlit&logoColor=white)](#)
[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)](#)
[![License](https://img.shields.io/badge/License-MIT-lightgrey)](#license)

---

## Table of contents

- [The problem](#the-problem-worth-solving)
- [The solution](#the-solution)
- [Why agents?](#why-agents-why-now)
- [Architecture](#architecture)
- [The privacy model](#the-privacy-model)
- [Results on the demo statement](#results-on-the-demo-statement)
- [Repository structure](#repository-structure)
- [Setup — Kaggle notebook](#setup--kaggle-notebook)
- [Setup — Streamlit app (local)](#setup--streamlit-app-local)
- [Setup — Streamlit Community Cloud](#setup--streamlit-community-cloud)
- [Course concepts demonstrated](#course-concepts-demonstrated)
- [Roadmap](#roadmap)
- [License](#license)

---

## The Problem Worth Solving

Subscription creep is one of the quietest financial crises in modern households. Services sign up, charge monthly, raise prices annually, and rarely get cancelled — because cancelling is friction, and friction wins. Citizens Advice estimates the average UK household wastes **£624 per year** on forgotten, unused, or overpriced services. A forgotten £12.99 streaming service running for three years is £467 quietly drained from a family's budget.

Existing tools fail in two predictable ways:

| Tool type | What it does | Where it stops |
|---|---|---|
| **Passive dashboards** (Money Dashboard, Emma, Plum) | Shows you a chart of what you pay | Never tells you what to *say* to cancel or negotiate |
| **Open banking aggregators** | Pull live transaction data via API | Requires granting a third party persistent access to your full transaction history |

**NestEgg closes both gaps.** It audits, prioritises, negotiates, and drafts cancellations — end to end — without a single raw transaction ever leaving the user's device.

## The Solution

Upload a bank statement (CSV or PDF). NestEgg:

1. **Parses it entirely locally** — no bank data touches the network during ingestion.
2. **Audits your subscriptions** with a heuristic pre-screen plus a Gemini-powered Audit Agent that flags what to cancel, consolidate, or negotiate.
3. **Negotiates on your behalf** with a second agent that writes personalised phone/email scripts and formal cancellation letters, backed by real competitor pricing.
4. **Hands you a savings report** — ranked actions, estimated monthly/annual savings, and one-click downloads for every script and letter.

Only anonymised vendor names and monthly averages ever reach the Gemini API — the same information you might share with a financial adviser over coffee.

---

## Why Agents? Why Now?

**1. The action side of the problem requires generation, not retrieval.** A static template can't write a negotiation script referencing this user's eight-month Netflix tenure, this month's UK Disney+ price, and a preference for a phone call over chat. That output must be generated, personalised, and current — the job an LLM does, and a rule-based system cannot.

**2. The privacy model requires a trust boundary between two agents.** The Audit Agent reads sensitive spending patterns; the Negotiation Agent makes external network calls. A monolithic function can't enforce that separation cleanly. Splitting into two agents behind a sandbox makes the trust model explicit and structural, not just documented.

**3. Multi-step, stateful reasoning across a privacy boundary is exactly what an agent framework is for.** Structured function calling and agent-to-agent handoffs aren't decoration on a chatbot — they're the core mechanism NestEgg relies on.

---

## Architecture

NestEgg runs a two-agent pipeline coordinated by an orchestrator, separated by a strict privacy boundary. Everything left of the boundary is local and never leaves the device; everything right of it is an anonymised signal sent to Gemini.

```mermaid
flowchart TD
    U["🏦 Household user<br/>bank statement (CSV or PDF)"] --> O["Streamlit / Kaggle Orchestrator"]

    O --> SB

    subgraph SB["🔒 MCP Sandbox Skill — local only, no network"]
        direction TB
        CSV["CSV parser<br/>23 UK banks"]
        PDFP["Gemini Vision PDF parser<br/>any bank layout"]
        NORM["Vendor normalisation<br/>90+ patterns"]
        MODEL["Structured SpendingModel"]
        CSV --> NORM
        PDFP --> NORM
        NORM --> MODEL
    end

    MODEL -- "get_audit_signal()<br/>full anonymised model" --> AA
    MODEL -- "get_negotiation_signal(flagged_vendors)<br/>flagged vendors only" --> NA

    subgraph BOUNDARY[" "]
        direction TB
        AA["🕵️ Subscription Audit Agent<br/>heuristic pre-screen + Gemini function-calling<br/>submit_audit_report"]
        NA["✍️ Negotiation Agent<br/>competitor pricing lookup + Gemini<br/>submit_negotiation_outputs"]
        AA -- "flagged vendor list<br/>(handoff)" --> NA
    end

    AA --> R["📊 Household Savings Report<br/>scripts + letters + JSON export"]
    NA --> R

    style SB fill:#eafaf1,stroke:#27ae60
    style AA fill:#eaf2fb,stroke:#2e86de
    style NA fill:#fdf2e9,stroke:#e67e22
    style R fill:#f4ecf7,stroke:#8e44ad
```

*(If diagrams don't render in your Markdown viewer, GitHub renders Mermaid natively on github.com.)*

### Component 1 — MCP Sandbox Skill

The privacy guarantee of the entire system. Accepts raw bank statements as CSV or PDF and processes them **entirely locally — no network calls during parsing.**

- **CSV parsing** auto-detects the bank from the header signature and routes to one of 23 bank-specific parsers (Barclays, HSBC, Lloyds, Halifax, NatWest, RBS, Santander, Nationwide, Monzo, Starling, Revolut, Chase UK, Tide, Wise, Kroo, Metro Bank, TSB, Co-op, Virgin Money, First Direct, Clydesdale/Yorkshire Bank, Atom), with a generic fallback for anything else. All UK date formats (`DD/MM/YYYY`, `DD MMM YY`, `DD MMM YYYY`, ISO) are normalised to `YYYY-MM-DD`.
- **PDF parsing** uses a two-mode strategy: pages with a usable text layer are extracted with `pdfplumber` and sent to Gemini as plain text; scanned/image-only pages are rendered at 150 DPI and sent via **Gemini Vision**. One approach handles every UK bank PDF layout with no bank-specific regex rules.
- Builds a `SpendingModel`: a ledger keyed by vendor, holding only the normalised vendor, category, monthly-equivalent amount, and date range. Raw narratives, account numbers, and bank references are stripped at ingest.
- Exposes exactly two access-controlled methods:
  - `get_audit_signal()` — full anonymised spending model, for the Audit Agent
  - `get_negotiation_signal(flagged_vendors)` — filtered subset, flagged vendors only, for the Negotiation Agent

The filtering is **structural, not advisory** — there is no code path by which the Negotiation Agent can see data for a vendor it wasn't explicitly asked about.

### Component 2 — Subscription Audit Agent

Two-phase analysis over the anonymised spending model:

- **Phase 1 — Heuristic pre-screening (zero LLM cost).** Rule-based flags for high monthly spend (≥ £15/mo), 28 catalogued overlapping-service pairs (iCloud + Dropbox, Netflix + Disney+, Spotify + Apple Music, etc.), and inactivity (subscribed 3+ months, last charge 60+ days ago). Flagged items get `pre_flag: true` before reaching the model.
- **Phase 2 — Gemini function-calling.** The annotated list is sent to **Gemini 2.5 Flash** with a `submit_audit_report` tool enforcing a strict JSON schema (vendor, action type, plain-language reason, priority rank 1–5, realistic monthly saving estimate). `tool_config` with `mode="ANY"` forces the function call every run — no free-text parsing, no non-determinism.

Output: a ranked audit report, projected total monthly saving, and a plain-English household summary.

### Component 3 — Negotiation Agent

The only component that makes outbound network requests. Receives the filtered sandbox signal (flagged vendors only) and enriches it with a curated static competitor-pricing dataset covering 35 vendors across streaming, energy, broadband, gyms, cloud storage, and mobile.

Using **Gemini 2.5 Flash** and a `submit_negotiation_outputs` tool, it generates:

- **Negotiation scripts** (phone + email variants) — personalised per vendor, naming specific competitor prices, referencing the user's tenure, closing with a concrete ask.
- **Cancellation letters** — formally structured, with vendor address, subject line, 30-day notice reference, and a realistic effective date.

### Deployment — Streamlit

A four-step sequential UI: **upload → overview → audit → negotiate**. Both agent calls are decorated with `@st.cache_data`, keyed on the JSON string of their input signal, so Gemini is called exactly once per unique statement. Users paste their own API key in the sidebar — no shared credentials required. Every script and letter has a one-click download; a full JSON savings report is downloadable at the end of the workflow.

---

## The Privacy Model

| Data | Location | Crosses network? |
|---|---|---|
| Raw bank statement file | User's browser session | Never |
| Transaction narratives | Stripped at ingest | Never |
| Account numbers / references | Never stored | Never |
| Vendor name + category | Passed to agents | No |
| Monthly amount (average) | Passed to agents | No |
| Competitor pricing | Static dataset / web | Inbound only |
| Anonymised agent prompt | Sent to Gemini API | Outbound |

The prompt sent to Gemini contains **no account numbers, no transaction narratives, no bank identifiers** — only vendor names and monthly averages.

This is tested, not just documented. Eight privacy/correctness checks run in the Kaggle notebook (no API key required):

1. Netflix narrative normalises to `STREAMING` category
2. Unknown vendor (e.g. Tesco) returns `None`
3. Monzo / Starling / HSBC / Lloyds / Revolut headers detected correctly
4. Date formats `DD/MM/YYYY`, `DD MMM YYYY`, `DD MMM YY` all normalise to ISO
5. Audit signal contains all recognised vendors
6. Negotiation signal filters strictly to flagged vendors — no unflagged data leaks
7. Raw bank narratives never appear in the audit signal
8. All monthly amounts in the signal are positive

`get_negotiation_signal()` is written so it **physically cannot** return unflagged vendor data — the boundary is enforced in code, not in prompting.

---

## Results on the Demo Statement

Running the built-in demo statement (48 transactions, 3 months, £357.82/month across 18 recognised subscriptions):

**Audit Agent** flagged 9 subscriptions:

| Vendor | Action | Priority | Est. saving |
|---|---|---|---|
| Adobe CC | Negotiate → Canva Pro (£13) | 1 | £22/mo |
| BT Broadband | Negotiate → TalkTalk (£24.95) | 2 | £20/mo |
| British Gas | Negotiate → Octopus Energy (£75) | 3 | £14/mo |
| Netflix + Disney+ + Prime | Consolidate | 4 | £9–14/mo |
| iCloud + Dropbox | Consolidate → Google One (£1.59) | 5 | £9/mo |
| LinkedIn Premium | Cancel (Free tier sufficient) | 6 | £40/mo |

**Estimated total monthly saving:** £89–114 · **Estimated annual saving:** £1,068–1,368

**Negotiation Agent:** 7 scripts (phone + email variants), 2 cancellation letters. Total pipeline runtime: ~45–90 seconds from upload to complete report.

---

## Repository structure

```
nestegg-final/
├── app.py                       # Streamlit app (production deployment)
├── nestegg_kaggle_notebook.py   # Kaggle submission notebook / script
├── requirements.txt             # Python dependencies
├── .streamlit/
│   └── config.toml              # Streamlit theme config
├── data/                        # (optional) sample statements for local testing
└── README.md                    # This file
```

> If your local file/folder names differ, adjust the paths above and in the commands below to match.

---

## Setup — Kaggle notebook

1. Open the notebook on Kaggle: `nestegg_kaggle_notebook.py` (or its `.ipynb` equivalent) under **Kaggle → Code**.
2. Add your Gemini API key as a Kaggle Secret named `GEMINI_API_KEY` (**Add-ons → Secrets**), or run in `--demo` mode, which needs no API key.
3. Run all cells top to bottom. Cell 10 runs the eight privacy/correctness tests and requires no API key.
4. The notebook builds the `MCPSandbox`, runs the Audit Agent and Negotiation Agent against the bundled demo statement, and prints the full savings report.

Get a free Gemini API key at [aistudio.google.com/apikey](https://aistudio.google.com/apikey).

---

## Setup — Streamlit app (local)

**Prerequisites:** Python 3.10+, a free [Gemini API key](https://aistudio.google.com/apikey).

```bash
# 1. Clone the repository
git clone https://github.com/vishukulkarni/nestegg-final.git
cd nestegg-final

# 2. Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run the app
streamlit run app.py
```

The app opens at **http://localhost:8501**.

**Providing your API key** — either option works:

- Paste it directly into the **⚙️ Settings** panel in the app sidebar (`AIza...`), or
- Set it as an environment variable before launching:

  ```bash
  export GEMINI_API_KEY="your-key-here"     # Windows: set GEMINI_API_KEY=your-key-here
  streamlit run app.py
  ```

**Try it without a key first:** click **▶ Demo data** on the upload step to load the bundled demo statement and preview the flow. An API key is only required once you click **🔍 Audit my subscriptions**.

**Try it with your own statement:** upload a CSV or PDF export from any of the 23 supported UK banks (or any bank via PDF — Gemini Vision handles the rest), then walk through **Upload → Overview → Audit → Negotiate**.

---

## Setup — Streamlit Community Cloud

1. Push this repository to GitHub (already at [vishukulkarni/nestegg-final](https://github.com/vishukulkarni/nestegg-final)).
2. Go to [share.streamlit.io](https://share.streamlit.io) → **New app** → select this repo, branch, and `app.py` as the entry point.
3. In **App settings → Secrets**, add:

   ```toml
   GEMINI_API_KEY = "your-key-here"
   ```

4. Deploy. The app will be reachable at `https://<your-app-name>.streamlit.app`.

No secret is required for visitors to explore the app with **▶ Demo data** — it's only needed to call the live Gemini agents.

---

## Course Concepts Demonstrated

Built to demonstrate all five days of the **5-Day AI Agents** course in one coherent project:

- **Day 1 — Agents over chatbots:** goal-directed, end-to-end — upload a statement, get a complete action plan, no turn-by-turn prompting.
- **Day 2 — Tool use for reliable structured output:** `submit_audit_report` and `submit_negotiation_outputs` with enforced JSON schemas and `tool_config mode="ANY"`, eliminating free-text parsing and retry logic.
- **Day 3 — Agent skills and stateful context:** the MCP sandbox is a persistent, scoped skill; the Audit Agent's flagged-vendor output gates what the Negotiation Agent can read.
- **Day 4 — Evaluation, security, and quality:** the privacy model is tested, not just documented (8 unit tests); heuristic pre-screening catches high-value cases deterministically even if LLM reasoning is imperfect; `@st.cache_data` doubles as a schema-validity signal.
- **Day 5 — Production-ready deployment:** `requirements.txt`, `.streamlit/config.toml`, `st.secrets`-based key management (no hardcoded keys), and zero-configuration reviewer evaluation via `--demo` mode / **▶ Demo data**.

---

## Roadmap

- **Trend analysis across months** — detect annual price creep automatically by comparing spend across statement periods.
- **Outcome tracking** — a 30-day follow-up prompt asking whether a negotiation succeeded, building a dataset of what actually works per vendor.
- **Broader geographic support** — the vendor pattern library and competitor dataset are currently UK-specific; Gemini 2.5 Flash's multilingual support and the sandbox's geography-agnostic design mean EU/US/AU expansion only needs new vendor patterns and competitor data, not core architecture changes.

---

## License

MIT — see `LICENSE` for details.

---

*NestEgg was built for the Kaggle 5-Day AI Agents capstone. It demonstrates that the agent pattern isn't a technology choice for this problem — it's the only architecture capable of doing the job: a passive dashboard can surface the problem, an agent can solve it.*
