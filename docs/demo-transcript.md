# DataLens demo – transcript

**Video:** [`demo.mp4`](demo.mp4) · **Length:** ~64 seconds · **Audio:** none (silent, with on-screen captions)

The video is silent. This file lists what appears on screen and gives a **suggested voice-over** you can read or
record. Timestamps are approximate (±1 second). A matching subtitle file is available as [`demo.srt`](demo.srt).

---

## Introduction: what is Fabric MCP and how does it help?

**MCP (Model Context Protocol)** is an open standard that lets an AI application discover and call external tools in a
consistent way, instead of every app writing its own custom connector for every data source.

**Fabric MCP** is Microsoft's MCP server for Microsoft Fabric / Power BI. DataLens connects to the remote Power BI MCP
endpoint (`https://api.fabric.microsoft.com/v1/mcp/powerbi`), which gives the AI a small, safe set of tools for working
with **semantic models**:

| Fabric MCP tool | What it does | How DataLens uses it |
| --- | --- | --- |
| `GetSemanticModelSchema` | Returns a model's tables, columns, measures, relationships and any author-provided AI descriptions | Grounds the AI so it only uses real names and the model's existing measures |
| `ExecuteQuery` | Runs a DAX query against the model and returns rows | Produces the numbers behind every insight, KPI card, chart and table |
| `GenerateQuery` *(optional, off by default)* | Uses Copilot in Power BI to draft DAX from a question | Disabled unless `ENABLE_GENERATE_QUERY=true`, because it consumes Copilot capacity |
| `GetReportMetadata` | Describes a report's pages and visuals | Not used by DataLens |

**How it helps**

- **No custom plumbing.** DataLens doesn't need its own database drivers, XMLA connections or Power BI REST code. It
  speaks MCP and gets schema and query results.
- **Answers grounded in your real model.** The AI reads the schema first, so it uses your measures and relationships
  instead of guessing. Numbers come from `ExecuteQuery`, not from the AI's memory.
- **Secure by design.** Queries run **as the signed-in user**, so Fabric **row-level security and Build permissions still
  apply**. The tools DataLens exposes are **read-only**.
- **One source of truth.** Business logic stays in the semantic model (measures, relationships, security), so everyone
  gets the same answer the reports show.
- **Reusable.** The same MCP server works with other MCP clients, so what you set up isn't locked to this app.

### Opening narration (optional, about 25 seconds)

The video's title card is only about 3 seconds long. To use this longer introduction, record it over the title card and
hold the first frame (or play it as a pre-roll before the demo).

> Business questions usually need someone who knows DAX, the model, and where the data lives. DataLens changes that.
>
> DataLens is a chatbot for your Microsoft Fabric semantic models. It talks to Fabric through MCP, the Model Context
> Protocol, an open standard that lets an AI app call tools in a consistent way.
>
> Fabric MCP gives the AI just two things it needs: the model's schema, so it knows your real tables, columns and
> measures, and a way to run a DAX query. That means the AI isn't guessing. Every number comes from your model.
>
> And because queries run as you, your permissions and row-level security still apply, and nothing can be changed. It's
> read-only.
>
> Let's see it in action.

---

## Timeline

| Time | On-screen caption / card | What happens | Suggested voice-over |
| --- | --- | --- | --- |
| 0:00 – 0:03 | **DataLens** intro card: *Chat with your Microsoft Fabric semantic models* (tags: Fabric MCP, Azure OpenAI, DAX, Live insights) | Title card fades out | "This is DataLens, a chatbot that lets you talk to your Microsoft Fabric semantic models." |
| 0:04 – 0:15 | **1 · Ask in plain English** | The camera zooms into the prompt box. The question is typed: *"Show United States sales by year in AdventureWorks with profit margin"*, then sent | "Just ask your question in plain English. No DAX needed." |
| 0:15 – 0:23 | **2 · Picks the model → reads schema → writes & runs DAX via Fabric MCP** | "DataLens is working on it…" (the wait is sped up in the video) | "Behind the scenes, DataLens picks the right semantic model. Through Fabric MCP it reads the model's schema with `GetSemanticModelSchema`, writes the DAX query, and runs it with `ExecuteQuery`, as you, so your permissions and row-level security still apply." |
| 0:23 – 0:53 | **3 · Answer built from real query results** | The camera zooms into each part of the answer in turn, with the rest of the screen blurred (details below) | "The answer is built from the real query results." |
| 0:24 – 0:28 | Label: **Your question** | Zoom on the user's message | "Here's the question." |
| 0:29 – 0:33 | Label: **Insight – key findings in plain language** | Zoom on the written insight: *U.S. sales peaked in 2019 at $23.23M, up from $19.64M in 2018, before falling to $12.27M in 2020. Profit margin was highest in 2017 (10.2%), dropped to 5.19% in 2018, and recovered to 9.86% by 2020.* | "First, a short written insight with the key findings." |
| 0:34 – 0:38 | Label: **KPI cards – headline numbers** | Zoom on four cards: **$63M** Total U.S. Sales · **$23.23M** Peak Annual Sales (2019) · **10.2%** Highest Profit Margin (2017) · **$12.27M** 2020 Sales | "Then KPI cards with the headline numbers." |
| 0:38 – 0:43 | Label: **Chart – type chosen from the data** | Zoom on the *United States Sales and Profit by Year* line chart (2017–2020) | "A chart type is picked to suit the data, here a line chart for the yearly trend." |
| 0:43 – 0:48 | Label: **Data table – exact figures from the DAX result** | Zoom on the *United States Annual Sales and Profit Margin* table (Year, Sales, Profit, Profit Margin for 2017–2020) | "And a table with the exact figures straight from the query result. The model only chooses the layout; it never makes up numbers." |
| 0:48 – 0:52 | Label: **Follow-ups – click to ask next** | Zoom on three follow-up suggestions, for example *Break down U.S. sales by product category*, *Compare U.S. performance with other countries* | "Follow-up suggestions keep the conversation going." |
| 0:53 – 0:58 | **4 · One click turns a suggestion into your next question** | The cursor moves to a suggestion and clicks it; the text appears in the prompt box, ready to edit and send | "One click puts a suggestion into the prompt box so you can ask the next question." |
| 0:58 – 1:04 | Outro card: **Ask. Visualize. Decide.** *Insights from your Fabric semantic models in seconds* (tags: FastAPI, Fabric MCP, Azure OpenAI, Entra ID – no keys) and the repo URL `github.com/nikunj11itdhm/datalens-fabric-chatbot` | Closing card | "DataLens: ask, visualize, decide. Built with FastAPI, Fabric MCP and Azure OpenAI, signed in with Microsoft Entra ID, so there are no keys to manage." |

---

## Full voice-over script (about 60 seconds)

> This is DataLens, a chatbot that lets you talk to your Microsoft Fabric semantic models.
>
> Just ask your question in plain English. No DAX needed.
>
> Behind the scenes, DataLens picks the right semantic model. Through Fabric MCP it reads the model's schema, writes the
> DAX query and runs it, as you, so your permissions and row-level security still apply.
>
> The answer is built from the real query results. First, a short written insight with the key findings. Then KPI cards
> with the headline numbers. A chart type is picked to suit the data, here a line chart for the yearly trend. And a
> table with the exact figures straight from the query result. The model only chooses the layout; it never makes up
> numbers.
>
> Follow-up suggestions keep the conversation going. One click puts a suggestion into the prompt box so you can ask the
> next question.
>
> DataLens: ask, visualize, decide. Built with FastAPI, Fabric MCP and Azure OpenAI, signed in with Microsoft Entra ID,
> so there are no keys to manage.

---

## Notes

- The demo uses the public **AdventureWorks Sales** sample model. The workspace ID and other model names are masked.
- The wait while the query runs (about 40 seconds in real time) is sped up to about 5 seconds.
- The figures shown are the real results returned by the model for this question.
