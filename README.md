# ✈️ AI Travel Booking System

A multi-agent AI travel planner built on **LangGraph**, orchestrating specialized agents for flights, hotels, weather, and itinerary generation — backed by real-time data via the **Model Context Protocol (MCP)** and persistent conversation memory in **PostgreSQL**.

### 🔗 Live Demo

**[Open the app →](PASTE_YOUR_STREAMLIT_DEPLOYED_LINK_HERE)**

*(Hosted on Streamlit Community Cloud. First load may take a few seconds while the app wakes up if it's been idle.)*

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
    U[User Query<br/>Streamlit UI] --> G[LangGraph StateGraph]

    G --> A1[Flight Agent]
    A1 --> A2[Hotel Agent]
    A2 --> A3[Weather Agent]
    A3 --> A4[Itinerary Agent]
    A4 --> R[Final Itinerary<br/>rendered + downloadable]

    A1 -.MCP stdio.-> MCP1[AviationStack<br/>MCP Server]
    A2 -.MCP HTTP.-> MCP2[Tavily<br/>MCP Server]
    A3 -.MCP stdio.-> MCP3[Custom Weather<br/>MCP Server]

    MCP1 -.-> EXT1[(AviationStack API)]
    MCP2 -.-> EXT2[(Tavily Search API)]
    MCP3 -.-> EXT3[(OpenWeather API)]

    A1 & A2 & A3 & A4 -.LLM calls.-> LLM[Groq API<br/>Llama 3.3 70B]

    G <--> CKPT[(PostgreSQL<br/>Checkpointer)]
```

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
- A PostgreSQL database (local or hosted — e.g. Neon, Supabase)
- API keys: [Groq](https://console.groq.com), [Tavily](https://tavily.com), [AviationStack](https://aviationstack.com), [OpenWeather](https://openweathermap.org/api)

### Installation

```bash
git clone <this-repo>
cd <this-repo>
python -m venv .venv
.venv\Scripts\activate        # Windows
pip install -r requirements.txt
```

### Configuration

Create a `.env` file in the project root:

```env
GROQ_API_KEY=...
TAVILY_API_KEY=...
AVIATIONSTACK_API_KEY=...
OPENWEATHER_API_KEY=...
DATABASE_URL=postgresql://user:password@host:5432/dbname
```

> Note: the AviationStack key is read under either `AVIATIONSTACK_API_KEY` or `AVIATION_STACK_API_KEY` — keep one consistent name across `.env` and any deployment secrets.

### Run locally

```bash
streamlit run app.py
```

---

## Deployment

This app is deployed on **Streamlit Community Cloud**:

[![Open in Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](PASTE_YOUR_STREAMLIT_DEPLOYED_LINK_HERE)

**Live app:** `PASTE_YOUR_STREAMLIT_DEPLOYED_LINK_HERE`

Notes on how the deployment is set up:

- Secrets (API keys, `DATABASE_URL`) are read via `st.secrets`, with local `.env` as a fallback for development — see `get_secret()` in `mcp_client.py`
- MCP stdio servers are launched via `sys.executable`, so they run inside whatever Python environment `requirements.txt` builds (no hardcoded local paths)
- `aviationstack-mcp` installs directly from PyPI as part of `requirements.txt`
- The compiled graph and Postgres connection are cached via `st.cache_resource` to avoid reconnecting on every UI rerun
- Python version is pinned via `runtime.txt` / Streamlit's Advanced Settings to satisfy `aviationstack-mcp`'s Python 3.13+ requirement

---

## Known limitations

- Each MCP stdio server call currently opens a fresh subprocess/session rather than reusing a long-lived connection — acceptable for this use case's latency budget, but a candidate for optimization at higher request volume.
- Destination extraction (`extract_destination`) relies on a single LLM call with no structured-output validation; ambiguous queries (e.g. multi-city trips) may resolve to an unintended single destination for the weather lookup.
- No automated test suite yet — agent behavior is currently validated manually via the Streamlit UI.