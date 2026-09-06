# ✈️ TripMate AI — A Multi-Agent Travel Planner with LangGraph

An open-source AI travel planner that turns a natural-language trip request into a practical travel plan with flight guidance, hotel ideas, weather advice, a budget assessment, and a day-by-day itinerary. The project uses a supervisor-routed multi-agent workflow built with LangGraph, LangChain, MCP, and FastAPI.

## Why this project?

Planning a trip usually means jumping between multiple websites, tools, and spreadsheets. This project brings that flow into one experience by combining specialist agents that a supervisor selects per request, with live data pulled through Model Context Protocol (MCP) servers and a human review step before the final answer.

## Features

- 🧭 **Supervisor routing** — an LLM supervisor picks only the agents a request actually needs
- 🛡️ **Input guardrail** — non-travel and unsafe requests are rejected before any work starts
- ✈️ **Flight guidance** using the AviationStack MCP server
- 🏨 **Hotel research** using the Tavily MCP server
- 🌦️ **Weather and forecast** using a custom OpenWeather MCP server
- 💰 **Budget analysis** against the constraints extracted from your request
- 📝 **Itinerary generation** integrating whichever specialists ran
- 🙋 **Human-in-the-loop** — the draft pauses for your approval or revision feedback
- 💾 **Durable state** — every step is checkpointed to PostgreSQL, so a paused plan survives a restart
- 🌐 FastAPI backend with a simple web interface

## Architecture

```text
                    START
                      │
                 ┌────▼─────┐
                 │supervisor│  guardrail + agent selection
                 └────┬─────┘
              blocked │ allowed
        ┌─────────────┴──────────────┐
        │                            │
┌───────▼────────┐        ┌──────────▼──────────┐
│guardrail_blocked│        │  selected agents,   │
└───────┬────────┘        │  in fixed order:    │
        │                 │  flight → hotel →   │
        │                 │  weather → budget   │
        │                 └──────────┬──────────┘
        │                            │
        │                  ┌─────────▼────────┐
        │                  │ itinerary_agent  │
        │                  └─────────┬────────┘
        │                            │
        │                  ┌─────────▼────────┐
        │                  │ human_approval   │  ← interrupt()
        │                  └─────────┬────────┘
        │                            │
        │                  ┌─────────▼────────┐
        │                  │   final_agent    │
        │                  └─────────┬────────┘
        └────────────┬───────────────┘
                     ▼
                    END
```

The supervisor returns a `selected_agents` list; conditional edges skip any agent it did not choose. `itinerary_agent` always runs.

## Tech Stack

- Python 3.11
- FastAPI + Uvicorn
- Jinja2 + HTML/CSS/JavaScript frontend
- LangGraph (state graph, checkpointing, `interrupt()` for HITL)
- LangChain + `langchain-mcp-adapters`
- Groq LLMs (`openai/gpt-oss-120b`)
- PostgreSQL (LangGraph `PostgresSaver`)
- MCP servers: Tavily, AviationStack, custom OpenWeather

## Project Structure

```text
.
├── app.py                        # FastAPI app entry point
├── backend.py                    # LangGraph multi-agent workflow
├── mcp_client.py                 # MCP server configuration and tool wrappers
├── custom_weather_mcp_server.py  # Local OpenWeather MCP server
├── test.py                       # CLI harness for a single request
├── Dockerfile                    # Container image definition
├── requirements.txt              # Python dependencies
├── static/                       # Static frontend assets
├── templates/                    # HTML templates
└── tools/                        # Legacy direct-API integrations (superseded by MCP)
```

## Prerequisites

- Python 3.11
- A PostgreSQL database (local, or a hosted one such as Render)
- [`uv`](https://docs.astral.sh/uv/) installed — the AviationStack MCP server is launched with `uvx`
- API keys for Groq, Tavily, AviationStack, and OpenWeather

## Environment Variables

Create a `.env` file in the project root:

```env
DATABASE_URL=postgresql://user:password@host:5432/dbname
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
AVIATIONSTACK_API_KEY=your_aviationstack_api_key
OPENWEATHER_API_KEY=your_openweather_api_key
```

`sslmode=require` is appended to `DATABASE_URL` automatically if it is not already present, which hosted providers generally require.

## Installation

```bash
python -m venv .venv
source .venv/bin/activate   # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Checkpointer tables are created automatically on first run.

## Running the App

```bash
python app.py
```

Then open <http://127.0.0.1:8000/>.

To try a single request from the terminal instead:

```bash
python test.py
```

## Running with Docker

```bash
docker build -t tripmate .
docker run -p 8000:8000 --env-file .env tripmate
```

Secrets are passed at run time with `--env-file`; they are never baked into the image.

## API Endpoints

- `GET /health` — health check
- `POST /api/travel` — submit a travel request
- `POST /api/travel/approve` — approve or revise a pending draft

Submit a request:

```bash
curl -X POST http://127.0.0.1:8000/api/travel \
  -H "Content-Type: application/json" \
  -d '{"message":"Plan a 5 day trip from Delhi to Tokyo under 2 lakh"}'
```

The response includes a `thread_id` and, when the draft is awaiting review, `requires_approval: true`. Approve or revise it with:

```bash
curl -X POST http://127.0.0.1:8000/api/travel/approve \
  -H "Content-Type: application/json" \
  -d '{"thread_id":"<thread_id>","approved":true}'
```

Pass `"approved": false` with a `feedback` field to request a revision instead.

## How the Workflow Works

1. The supervisor runs an input guardrail, then extracts trip constraints and selects the specialist agents the request needs.
2. The selected specialists run in order — flight, hotel, weather, budget — each writing its results into shared state.
3. The itinerary agent integrates whichever results are present into a draft plan.
4. The workflow pauses for human approval. You approve the draft or send revision feedback.
5. The final agent formats everything into the finished response.

Because the graph is checkpointed to PostgreSQL against a `thread_id`, a plan waiting for approval can be resumed later.

## Notes and Limitations

- **Flight prices are not live.** AviationStack provides flight status and reference data, not fares; airfare figures in the output are model estimates and are labeled as approximate.
- **Groq free tier caps requests at 8000 tokens per minute.** Accumulated state is truncated before it is interpolated into prompts to stay under that limit. Longer trips may still hit rate limits on the free tier.
- **`tools/` is legacy.** Those direct-API modules were superseded by the MCP servers in `mcp_client.py` and are no longer imported.

## Contributing

Contributions are welcome. If you want to improve the app, add new travel features, or fix issues:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Open a pull request

## Acknowledgments

This project is built with the help of modern LLM tooling, MCP servers, and travel APIs, and it is intended as a practical example of combining LangGraph agents with real-world applications.
