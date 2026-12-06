# Agent instructions — Enterprise AI Risk Console

This file is the source of truth for agents working in this repository. `.cursor/rules/00-project-guardrails.mdc` only points here.

## Purpose and architecture

FastAPI service and a static console for third-party AI vendor governance. It is a demo / proof of concept, not a multi-tenant production control plane.

The deterministic rules engine in `app/scoring.py` sets the score and the triage decision from validated YAML profiles in `rules/`. Missing evidence never reduces residual risk. `app/llm.py` may explain a result in chat when `OPENAI_API_KEY` is set. It must not choose the score, the triage decision, or whether a gate is closed.

Jira orchestration (`app/jira_workflow.py`) opens an Epic and department Tasks. Humans approve in Jira. Inbound webhooks close gates. `app/store.py` keeps a SQLite assessment store and a hash-chained audit ledger. The chain is tamper-evident, not WORM. External anchors live in `app/audit_anchor.py`.

There is no SSO, RBAC, or tenant isolation. The live Render service is a demo.

## Layout and entry points

| Path | Role |
| --- | --- |
| `app/main.py` | FastAPI app. Run with `uvicorn app.main:app --port 8000`. |
| `app/scoring.py` | Deterministic governance engine. |
| `rules/*.yaml` | Decision profiles. |
| `app/llm.py` | Chat explanation only. |
| `app/store.py` | SQLite persistence and audit ledger. |
| `static/` | Console. No SPA build. |
| `scripts/export_evidence_pack.py` | JSON evidence pack plus SHA-256 sidecar. |
| `tests/` | pytest, including golden intakes and an LLM mock. |
| `.github/workflows/ci.yml` | Test gate (`--cov-fail-under=80`), evidence-pack job, production deploy gate. |

## Commands

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt -r requirements-dev.txt
copy .env.example .env
uvicorn app.main:app --reload --port 8000
pytest --cov=app --cov-report=term-missing --cov-fail-under=80
```

CI installs both requirements files, runs that pytest invocation, exports `tests/golden/personal_no_dpa.intake.json`, and checks `evidence-pack.sha256`. The deploy job runs only on a push to `main`, rebuilds the image, and checks `engine_version == "deterministic-rules-v1"`. It does not push the image to a registry.

## Design rules

- Inspect the current module and its tests before editing.
- Do not invent routes, settings, or engine fields. Read `app/models.py` and `docs/ARCHITECTURE.md`.
- Keep scoring, triage, and gate closure in deterministic code. Do not move those decisions into the chat model.
- A change to a YAML profile needs a regression test or an update to the golden intake expectation, with the reason stated in the commit.
- Do not change `engine_version` unless the CI deploy-gate assertion is updated in the same change.
- Do not lower `--cov-fail-under=80` or delete tests to make CI pass.
- Do not describe SQLite, dry-run Jira, or the Render demo as production multi-tenant governance.

## Security, privacy, and secrets

- Copy `.env.example` to `.env`. Never commit `.env`, API keys, webhook secrets, or lead emails.
- `JIRA_WEBHOOK_SECRET` in CI is a fixture string for the export script, not a production credential.
- Redact secrets in logs and chat transcripts. Follow `tests/test_redaction.py` and `tests/test_llm.py`.
- Do not trust `X-Forwarded-For` unless `TRUSTED_PROXIES` is set.
- Do not run model- or tool-generated code. This service does not execute untrusted code.
- Outbound Jira errors must not be turned into a silent pass of a risk gate. Read the resilience notes before changing that path.

## Validation before accepting generated code

1. The diff matches an existing function or route. No new capability is described unless the code and a test both exist.
2. Scoring tests still show that missing evidence does not lower residual risk.
3. `pytest --cov=app --cov-report=term-missing --cov-fail-under=80` passes when the change touches `app/` or `rules/`.
4. An evidence-pack change still verifies with `sha256sum -c evidence-pack.sha256`.
5. README and `docs/` stay aligned with the code. Limitations stay explicit.

## Known limits

- Demo / PoC. No tenant isolation.
- Chat is optional and explanatory.
- Local hash chain is not a legal WORM archive.
- PostgreSQL, SSO, and real Jira account mapping are documented as future work, not as current behavior.
