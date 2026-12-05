# Maker Agent

<img src="frontend/public/maker-logo.png" alt="Maker Agent logo" width="112">

**A bilingual 3D printing assistant** for visual troubleshooting, material guidance, and print cost estimates.

Maker Agent combines a React interface with a Python backend, OpenAI chat and image analysis, a document search system (RAG), guided diagnostic questions, and calculation tools. The existing `harness.py` is a separate workshop coding harness; it is not the website runtime.

## Features

- **Visual inspection:** upload a JPEG, PNG, or WebP photo (up to 5 MB). The response separates visible observations, possible causes, suggested safe checks, and unknowns. Highlighted regions are approximate.
- **Guided troubleshooting:** answer short questions for stringing, bed adhesion, under-extrusion, warping, and layer shifting. Reports distinguish user answers from causes that remain unverified.
- **Knowledge search:** retrieve passages from `Maker_Data/` with source citations.
- **Materials and cost:** check supported printer/material compatibility; estimate filament and optional electricity cost, production totals, profit, and margin. The tool asks for missing values and does not assume an electricity tariff.
- **Arabic and English:** switch language and page direction. New chat and diagnosis requests follow the selected language; saved content retains its original language.
- **Reports and UI:** save report text in the current browser, reopen or print it, use light or dark mode, and view the responsive interface on mobile or desktop. Uploaded photos are not saved in reports.

## Run locally on Windows

Install Python dependencies and create a local `.env` from the example:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
Copy-Item .env.example .env
```

Add your `OPENAI_API_KEY` to `.env`. Keep this file private; it is ignored by Git. From the project root, start the backend:

```powershell
$env:PORT='18793'
.\.venv\Scripts\python.exe chat_server.py
```

In a second terminal, start the frontend:

```powershell
Set-Location frontend
npm install
$env:MAKER_API_URL='http://127.0.0.1:18793'
npm run dev -- --host 127.0.0.1 --port 5174
```

Open <http://127.0.0.1:5174/>. The backend indexes the knowledge documents at startup, which can take a while on the first run.

## Project map

| Path | Purpose |
| --- | --- |
| `frontend/` | React UI, bilingual text, report storage, themes, and logo |
| `chat_server.py` | HTTP API for chat and diagnosis |
| `agent.py`, `tools.py`, `llm.py` | Chat agent, tool calling, and model client |
| `visual_diagnostics.py`, `diagnostic_session.py` | Photo analysis and guided checks |
| `rag.py`, `Maker_Data/` | Document indexing and retrieval |
| `eval/questions.json`, `tests/` | Maker Agent evaluation cases and automated checks |
| `harness.py` | Separate coding harness retained from the workshop |

The backend provides `GET /api/health`, `POST /api/chat`, `POST /api/visual-diagnosis`, and `POST /api/diagnosis`. `config.py` selects the OpenAI chat model and `text-embedding-3-small` for RAG.

## Checks

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s tests
.\.venv\Scripts\python.exe tests/test_make_main.py
.\.venv\Scripts\python.exe scripts/smoke_test.py --only 'Session 3: loading' --only 'Session 3: chunks' --only 'Session 1: tools'
Set-Location frontend
npm test
npm run build
```

Image tests use mocked model output. Validate region accuracy on real, permission-cleared printer photos before claiming precise localization. The text-only `Maker_Data/visual_fault_guide.md` summarizes a user-provided guide; its screenshots are omitted because their original sources and image licenses have not been verified. Photo analysis suggests possibilities and cannot confirm a mechanical fault. Cost estimates can omit waste, labor, taxes, and fees.
