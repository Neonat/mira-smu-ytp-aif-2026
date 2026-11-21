# Mira | AI-assisted research for bank internal auditors

An auditor investigating changes to Hong Kong's rules on anti-money laundering and countering the financing of terrorism (AML/CFT) needs to know which publication supports each finding. Mira prepares a draft from approved sources, links individual claims to their evidence, and leaves the decision to accept, amend, or reject them with the reviewer.

The team built Mira for the SMU run of the [Young Talent Programme for AI in Finance](https://www.ibf.org.sg/home/for-financial-institutions/talent-development-and-training-support/develop-young-talent). DBS Bank's Internal Audit team supplied the [External Driver Researcher project brief](docs/dbs_project_statement.md). Contributors include [@Neonat](https://github.com/Neonat), [@ewvnn](https://github.com/ewvnn), and [@SaaiAravindhRaja](https://github.com/SaaiAravindhRaja).

## Try the auditor's workflow

- [Read the Hong Kong AML/CFT demo report](https://neonat.github.io/mira-smu-ytp-aif-2026/report.html). It covers 4 November 2025 through 4 November 2026. Follow a finding to its publisher or an inference back to its supporting findings. The public edition contains 138 paraphrased factual entries and nine inferences. Codex added eight inferences for the proof of concept. Mira previously verified the ninth. Human evidence review is pending.
- [Play Review the Finding](https://neonat.github.io/mira-smu-ytp-aif-2026/). In three fictional Hong Kong cases, compare a draft with a source excerpt and a date cutoff. Choose **Approve**, **Send back**, or **Escalate** to see the suggested decision and reasoning. The game keeps your decisions in the browser session.
- [Inspect the 18-publication research sample](https://huggingface.co/datasets/natsim/mira-hong-kong-aml-cft) or [download the final presentation](slides/mira-final-presentation.pptx?raw=true). The deck's QR code points to the original ChatGPT demo.

## Research workflow and technology stack

The analyst chooses jurisdictions, approved sources, and a reporting period in the Streamlit console. The default **Prepared archive report** uses completed evidence snapshots. If a selected source is refreshing, the request waits. A reviewer can see which included facts still need human review in both the console and the downloaded HTML.

**Full research** can acquire new material. A Python worker coordinates discovery, extraction, analysis, and verification within the run's document, time, token, and spending limits. Exa can help discover publications, and Playwright can acquire permitted dynamic pages. Pydantic contracts define the records exchanged between stages. Anthropic and OpenAI clients return structured outputs for planning, source analysis, verification, and writing. Role-level configuration lets the workflow use either provider without changing the evidence contracts. The worker checks exact quotations and numeric details against the saved passages, then records semantic verification and corroboration separately.

Supabase Auth controls workspace access. PostgreSQL stores permitted source text, passages, findings, and review history. The writer selects and orders findings, and Python renders their saved wording and source links. A reviewed version freezes the evidence and reviewer decisions behind it. An experimental pgvector index adds semantic retrieval over eligible passages. The [archive comparison](eval/evidence/2026-11-10-archive-hybrid-validation.md) explains which searches changed and where usefulness still needs evaluation.

## Validation and prototype status

The final Hong Kong demo draft cited all 18 publications in its benchmark list. Some passages still had deferred or failed analysis, and reporting limits excluded other prepared items. Publication coverage measures how many listed sources appeared in the report. Individual claims still require evidence review. [Demo evidence and inference provenance](eval/evidence/2026-11-12-hk-poc-inference-download.md)

Full research has a separate record. An [earlier Hong Kong run](eval/evidence/2026-11-08-hk-authorized-followup-7be59cdf.md) acquired six of 18 benchmark publications and cited five. The scoped [Australia and federal UAE run](eval/evidence/2026-11-10-au-ae-uninterrupted-validation.md) produced a partial draft. Automated MAS acquisition remains inactive. Malaysia and DIFC/DFSA are outside the enabled sources.

The [prepared-report validation](docs/agent-handoffs/scheduled-evidence-reporting.md) covers refresh coordination, evidence review, and report assembly. The [local benchmark](eval/evidence/2026-11-10-prepared-report-benchmark.md) measures assembly from already prepared synthetic evidence. The [evaluation record](docs/mira_PRD_v3_draft.md#7-evaluation-and-release-evidence) describes publication recall and human citation checks.

## Run locally

The public report and review game open without credentials. To work on Mira itself, start with Python 3.11 or later and a local Supabase/PostgreSQL stack. Run these commands from the repository root.

```sh
python3 -m venv .venv
.venv/bin/pip install -e ".[dev,llm,ui]"
cp .env.example .env
```

For an offline check of claim grounding, run `.venv/bin/python -m pytest tests/test_claim_grounding.py`. For the authenticated app, configure the local environment and apply the migrations in the [database guide](supabase/README.md), then initialise the source catalogue with `.venv/bin/python -m mira seed`. Start the UI with `.venv/bin/streamlit run app/streamlit_app.py`. The root `app.py` opens a separate staging workbench.

The [research console runbook](docs/research-console.md) covers the separate worker, temporary per-request provider keys, spending allowances, and source permissions for live research. The [development guide](docs/development.md) lists test environments and code entry points. For the project requirements and recorded demonstration, see the [implementation PRD](docs/mira_PRD_v3_draft.md) and [workflow showcase](docs/demo/launch-production-handoff.md).
