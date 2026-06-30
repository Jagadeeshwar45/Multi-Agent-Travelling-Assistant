# ✈️ AI Travel Booking System

A multi-agent AI travel planner built on **LangGraph**, orchestrating specialized agents for flights, hotels, weather, and itinerary generation — backed by real-time data via the **Model Context Protocol (MCP)** and persistent conversation memory in **PostgreSQL**.

### 🔗 Live Demo

**[Open the app →](https://jagadeeshwar45-multi-agent-travelling-assistant-app-njzj3n.streamlit.app/)**

---

## Overview

This system takes a single natural-language travel request (e.g. *"Plan a 7-day Japan trip under ₹2 lakhs"*) and runs it through a pipeline of four cooperating agents, each grounded in live external data rather than the LLM's own (often stale or hallucinated) knowledge of flights, hotels, and weather. The result is a complete, structured travel itinerary delivered through a Streamlit web interface.

**Core capabilities:**

- Real-time flight/airport/airline data via the AviationStack MCP server
- Live hotel search via the Tavily MCP server
- Current weather and 5-period forecast via a custom OpenWeather MCP server
- LLM-generated itinerary synthesis (Groq · Llama 3.3 70B)
- Persistent, per-user conversation memory via LangGraph's Postgres checkpointer
- Streamed, step-by-step agent execution visible live in the UI

---

## Architecture

### High-level flow

```mermaid
flowchart TD
    U["🧑 User Query<br/>Streamlit UI"] --> G["🔗 LangGraph StateGraph"]
    G <--> CKPT[("🐘 PostgreSQL<br/>Checkpointer")]

    subgraph AGENTS["Agent Pipeline"]
        direction TB
        A1["✈️ Flight Agent"] --> A2["🏨 Hotel Agent"] --> A3["🌦️ Weather Agent"] --> A4["🗓️ Itinerary Agent"]
    end

    G --> A1
    A4 --> R["✅ Final Itinerary<br/>rendered + downloadable"]

    subgraph MCP["MCP Servers"]
        direction TB
        M1["AviationStack<br/>MCP Server"]
        M2["Tavily<br/>MCP Server"]
        M3["Custom Weather<br/>MCP Server"]
    end

    A1 -- "MCP · stdio" --> M1
    A2 -- "MCP · HTTP" --> M2
    A3 -- "MCP · stdio" --> M3

    subgraph APIS["External APIs"]
        direction TB
        E1[("AviationStack API")]
        E2[("Tavily Search API")]
        E3[("OpenWeather API")]
    end

    M1 --> E1
    M2 --> E2
    M3 --> E3

    LLM["🧠 Groq API<br/>Llama 3.3 70B"]
    A1 -. "LLM call" .-> LLM
    A4 -. "LLM call" .-> LLM

    classDef userNode fill:#1a3a5c,stroke:#4ea8f0,stroke-width:2px,color:#ffffff
    classDef graphNode fill:#0d4a8a,stroke:#4ea8f0,stroke-width:2px,color:#ffffff
    classDef agentNode fill:#0e1a2e,stroke:#3a7bd5,stroke-width:2px,color:#ffffff
    classDef mcpNode fill:#1e3050,stroke:#7ab8f5,stroke-width:2px,color:#ffffff
    classDef apiNode fill:#2a1a4a,stroke:#b08aff,stroke-width:2px,color:#ffffff
    classDef llmNode fill:#0a3d2a,stroke:#4ed68f,stroke-width:2px,color:#ffffff
    classDef resultNode fill:#1a6b3a,stroke:#4ed68f,stroke-width:2px,color:#ffffff
    classDef dbNode fill:#3a2a0a,stroke:#e0b35a,stroke-width:2px,color:#ffffff

    class U userNode
    class G graphNode
    class A1,A2,A3,A4 agentNode
    class M1,M2,M3 mcpNode
    class E1,E2,E3 apiNode
    class LLM llmNode
    class R resultNode
    class CKPT dbNode
```

**Legend:** solid arrows = sequential pipeline flow · dashed arrows = LLM calls · `MCP · stdio` / `MCP · HTTP` labels indicate the transport each agent uses to reach its MCP server.

### Agent pipeline

The graph is a linear pipeline (`StateGraph` in LangGraph), where each node enriches a shared `TravelState` object that flows through the chain:

| Order | Node | Responsibility | Data source |
|---|---|---|---|
| 1 | `flight_agent` | Resolves likely departure/arrival airports, airlines, fare ranges, booking advice | AviationStack MCP (`list_airports`, `list_airlines`) + Groq LLM |
| 2 | `hotel_agent` | Finds and summarizes relevant hotel options | Tavily MCP (`tavily_search`) |
| 3 | `weather_agent` | Extracts destination from the query, fetches current conditions + 5-step forecast | Custom Weather MCP (`get_current_weather`, `get_forecast`) |
| 4 | `itinerary_agent` | Synthesizes all prior results into a final, structured itinerary | Groq LLM |

Each node returns a partial state update; LangGraph merges these via the `TravelState` reducer (`operator.add` on the `messages` list) and passes the accumulated state to the next node. The Streamlit UI consumes this via `app.stream(..., stream_mode="updates")`, rendering each agent's output live as it completes.

### MCP integration

All external data access goes through the **Model Context Protocol**, via `langchain-mcp-adapters`' `MultiServerMCPClient`, which manages three independent MCP servers:

- **`tavily`** — remote, `streamable_http` transport, hosted by Tavily directly
- **`aviationstack`** — local subprocess, `stdio` transport, running the `aviationstack-mcp` PyPI package as `python -m aviationstack_mcp mcp run`
- **`weather`** — local subprocess, `stdio` transport, running this repo's own `custom_weather_mcp_server.py` (built with `FastMCP`), wrapping the OpenWeather REST API as two tools: `get_current_weather` and `get_forecast`

Tools are discovered dynamically at runtime via `client.get_tools()` and dispatched by name, decoupling agent logic from the specific MCP server implementation.

### Memory & persistence

LangGraph's `PostgresSaver` checkpointer persists full conversation/state history per `thread_id` (mapped to a user-supplied "User ID" in the sidebar), enabling:

- Multi-turn context across separate queries from the same user
- Resilience to app restarts/redeploys (state lives in Postgres, not in-process)
- Isolated session history per user, keyed by thread ID

The connection and compiled graph are cached process-wide via `st.cache_resource`, so a single Postgres connection is reused across Streamlit reruns rather than reopened per interaction.

---

## Tech stack

| Layer | Technology |
|---|---|
| Orchestration | LangGraph (`StateGraph`, Postgres checkpointer) |
| LLM | Groq API — Llama 3.3 70B Versatile |
| Tool protocol | Model Context Protocol (MCP) via `langchain-mcp-adapters` |
| Frontend | Streamlit |
| Persistence | PostgreSQL |
| External APIs | AviationStack, Tavily, OpenWeather |

---

## Project structure

```
.
├── app.py                        # Streamlit UI — query input, live agent pipeline view, results
├── main.py                       # LangGraph graph definition, agent node logic, Postgres checkpointer
├── mcp_client.py                 # MultiServerMCPClient setup, tool discovery, secret loading
├── custom_weather_mcp_server.py  # Custom FastMCP server wrapping the OpenWeather API
└── requirements.txt              # Pinned dependencies (LangChain/LangGraph 1.x line, MCP, Streamlit)
```

---

## Setup

### Prerequisites

- Python 3.13+
- A hosted PostgreSQL database (free tier works — Supabase or Neon; see *Database setup* below)
- API keys: [Groq](https://console.groq.com), [Tavily](https://tavily.com), [AviationStack](https://aviationstack.com), [OpenWeather](https://openweathermap.org/api)

### Installation

```bash
git clone <this-repo>
cd <this-repo>
python -m venv .venv
.venv\Scripts\activate        # Windows
pip install -r requirements.txt
```

### Database setup (Supabase, free tier)

This app needs a real, internet-reachable PostgreSQL instance — `localhost` will not work once deployed, and Streamlit Cloud cannot host Postgres itself.

1. Create a free project at [supabase.com](https://supabase.com) and set a database password.
2. Open **Connect** on your project dashboard → select the **Direct** tab (connection string) → choose **Session pooler** mode (not "Direct connection" — Supabase's direct connection is IPv6-only on the free tier, and Streamlit Cloud is IPv4-only, so the session pooler is required for this deployment).
3. Copy the connection string and substitute your real password:
   ```
   postgresql://postgres.xxxxxxxxxxxxx:<password>@aws-0-<region>.pooler.supabase.com:5432/postgres?sslmode=require
   ```
4. Use this as `DATABASE_URL` below (and in Streamlit secrets when deployed).

> Free-tier Supabase projects pause after a week of inactivity — if the app suddenly can't connect after being idle, check the dashboard for a "resume" prompt; the connection string stays the same after resuming.

### Configuration

Create a `.env` file in the project root:

```env
GROQ_API_KEY=...
TAVILY_API_KEY=...
AVIATIONSTACK_API_KEY=...
OPENWEATHER_API_KEY=...
DATABASE_URL=postgresql://postgres.xxxxxxxxxxxxx:<password>@aws-0-<region>.pooler.supabase.com:5432/postgres?sslmode=require
```

> Note: the AviationStack key is read under either `AVIATIONSTACK_API_KEY` or `AVIATION_STACK_API_KEY` — keep one consistent name across `.env` and any deployment secrets.
>
> `main.py` validates `DATABASE_URL` at startup and raises a clear error if it's missing or still points at `localhost`/`127.0.0.1`, instead of failing deep inside a `psycopg` connection error.

### Run locally

```bash
streamlit run app.py
```

---

## Deployment

This app is deployed on **Streamlit Community Cloud**:

[![Open in Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://jagadeeshwar45-multi-agent-travelling-assistant-app-njzj3n.streamlit.app/)

### Secrets

Streamlit Cloud does not read `.env` files — secrets are configured separately via the dashboard (**App → Settings → Secrets**), in TOML format:

```toml
GROQ_API_KEY = "..."
TAVILY_API_KEY = "..."
AVIATIONSTACK_API_KEY = "..."
OPENWEATHER_API_KEY = "..."
DATABASE_URL = "postgresql://postgres.xxxxxxxxxxxxx:<password>@aws-0-<region>.pooler.supabase.com:5432/postgres?sslmode=require"
```

`get_secret()` in `mcp_client.py` reads from `st.secrets` first, falling back to `os.getenv()` for local development — so the same code path works in both environments.

### How the deployment is set up

- MCP stdio servers are launched via `sys.executable`, so they run inside whatever Python environment `requirements.txt` builds (no hardcoded local paths)
- `aviationstack-mcp` installs directly from PyPI as part of `requirements.txt`
- `DATABASE_URL` must point to a hosted Postgres instance (e.g. Supabase **session pooler**, port 5432) reachable over IPv4 — see *Database setup* above
- The compiled graph and Postgres connection are cached via `st.cache_resource` to avoid reconnecting on every UI rerun
- Python version is pinned via `runtime.txt` / Streamlit's Advanced Settings to satisfy `aviationstack-mcp`'s Python 3.13+ requirement

---

## Known limitations

- Each MCP stdio server call currently opens a fresh subprocess/session rather than reusing a long-lived connection — acceptable for this use case's latency budget, but a candidate for optimization at higher request volume.
- Destination extraction (`extract_destination`) relies on a single LLM call with no structured-output validation; ambiguous queries (e.g. multi-city trips) may resolve to an unintended single destination for the weather lookup.
- No automated test suite yet — agent behavior is currently validated manually via the Streamlit UI.
- Supabase's free tier pauses inactive projects after ~7 days; the first request after a long idle period may briefly fail or time out while the database resumes.

