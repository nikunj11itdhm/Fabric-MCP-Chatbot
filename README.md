# DataLens – Fabric Semantic Model Chatbot

A FastAPI chat app that answers questions about the semantic models in a Microsoft Fabric workspace, with
Copilot-style answers: written insight, KPI cards, charts and data tables.

![Welcome screen](docs/screenshots/01-welcome.png)

▶ **[Watch the ~1-minute demo](docs/demo.mp4)** – question → Fabric MCP → insight, KPI cards, chart and table.

| | |
|---|---|
| ![Trend answer with KPI cards and line chart](docs/screenshots/02-trend-line-chart.png) | ![Table and follow-up suggestions](docs/screenshots/03-table-and-followups.png) |
| ![Category share donut chart](docs/screenshots/04-category-share-donut.png) | |

Screenshots use the public AdventureWorks sample model; workspace identifiers are masked.

```
Browser chat UI ──► FastAPI (/api/chat) ──► Azure OpenAI (tool calling)
                                   └──────► Fabric MCP server (https://api.fabric.microsoft.com/v1/mcp/powerbi)
                                              GetSemanticModelSchema · ExecuteQuery (DAX)
                                   └──────► Fabric REST API (list semantic models in the workspace)
```

For each question the LLM picks the best-matching semantic model from the workspace, reads its schema via MCP,
writes DAX, runs it with `ExecuteQuery`, and summarizes the result. Queries run as the signed-in user (RLS applies).

## Setup

```powershell
python -m venv .venv
.\.venv\Scripts\pip install -r requirements.txt
copy .env.example .env      # then edit .env
az login --tenant <tenant-of-the-workspace-owner>   # or set AUTH_MODE=browser
.\.venv\Scripts\python -m uvicorn app.main:app --port 8000
```

Open http://127.0.0.1:8000.

## Configuration (`.env`)

| Variable | Purpose |
|---|---|
| `FABRIC_WORKSPACE_ID` | Workspace GUID from the `/groups/<id>/` part of the Fabric URL |
| `AUTH_MODE` | Fabric sign-in: `cli` (az login), `browser`, `default`, or `managed_identity` |
| `AZURE_TENANT_ID` | Tenant of the account that owns the workspace |
| `AZURE_OPENAI_ENDPOINT` / `AZURE_OPENAI_DEPLOYMENT` / `AZURE_OPENAI_API_VERSION` | Chat model deployment (an endpoint ending in `/openai/v1` is also supported) |
| `AZURE_OPENAI_AUTH_MODE` | `same` (reuse `AUTH_MODE` credential) or `managed_identity`. Keyless: Entra ID only, needs *Cognitive Services OpenAI User* |
| `MANAGED_IDENTITY_CLIENT_ID` | Client ID of a user-assigned managed identity (empty = system-assigned) |
| `ENABLE_GENERATE_QUERY` | `true` lets the model use the MCP `GenerateQuery` tool (consumes Copilot capacity) |

## Answer format (Copilot-style)

Each answer is rendered like Microsoft 365 Copilot: a short written **insight**, **KPI cards**, a **chart** (column, bar,
line or donut, drawn as inline SVG) and a **data table**, followed by "Show how I got this" (the tool calls and DAX) and
clickable **follow-up pills** that fill the input box. The model only chooses the layout; every number in the cards,
chart and table is taken from the actual DAX result rows (see `app/visuals.py`), so visuals cannot contain invented values.

## Skills (domain context)

All semantic-model guidance lives in one file, `skills/SKILL.md` (the repo ships a starter template with one example
section; delete it and run the generator below for your own models), with one `## Model: <name>` section per model.
Each section starts with `id:`, `description:` (what questions it covers; this is how the LLM routes) and `keywords:`
lines, followed by the glossary, preferred measures, DAX rules, example DAX and schema reference. Only the
name/description/keywords of every model go into the prompt; the bot calls `load_skill` to read the full section of the
matching model. To teach the bot about a new model or domain, add or edit a section in that file.

Generate or refresh the sections for every semantic model in the workspace (schema read via MCP, LLM-written
glossary/rules, example DAX validated by running it; existing sections are kept unless `--force`):

```powershell
.\.venv\Scripts\python -m tools.generate_skills [--force] [--only "Model name"]
```

Review and refine the generated sections with your own business terms; models that can't be queried get a stub section saying why.

## Requirements

- Fabric tenant setting **Users can use the Power BI Model Context Protocol server endpoint** enabled.
- At least **Build** permission on the semantic models you want to query.
- Models with Copilot/AI metadata (descriptions, synonyms, AI instructions) give noticeably better answers.
