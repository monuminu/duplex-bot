# VoiceAgent — Full-Duplex Voice Agent SaaS

A multi-tenant platform for building production-grade, full-duplex voice agents
for customer support. Small businesses sign up, build a voice agent (prompt +
providers + tools + knowledge), bring their own provider keys, and talk to it
live in the browser.

The full-duplex voice core (VAD → STT → LLM → TTS with barge-in, auto-truncation,
async function-calling that survives interrupts, semantic end-of-turn detection,
and false-positive resume) is unchanged — this is the SaaS shell around it.

## Deploy: one container, zero config

The entire product — SPA, REST API, and voice WebSocket — ships as a **single
container** that serves everything from **one port** with **no external
dependencies**. State persists in an embedded SQLite database under `/data`.

```bash
docker build -t voiceagent .
docker run -p 8000:8000 -v voiceagent-data:/data voiceagent
# open http://localhost:8000  → sign up → build an agent → talk to it
```

or with Compose:

```bash
docker compose up --build
```

Because the SPA derives its API/WebSocket URLs from the browser's own origin and
the database/secret key auto-initialize on first boot, the **same image is
portable across any cloud** (Azure Container Apps, Cloud Run, ECS, Fly, Render,
a bare VM) with nothing to configure. Mount a volume at `/data` to persist.

### Scaling out (optional)

To use a managed Postgres instead of embedded SQLite, set one env var — the same
image switches over, no code change. `postgres://` / `postgresql://` DSNs are
auto-normalized to the psycopg driver:

```bash
docker run -p 8000:8000 \
  -e DATABASE_URL="postgresql+psycopg://user:pass@host:5432/db" \
  -e SECRET_KEY="<stable-shared-secret>" \
  voiceagent
```

Pin `SECRET_KEY` in production so JWTs and encrypted provider credentials survive
redeploys and are shared across replicas.

## What a tenant gets

- **Accounts & workspaces** — email/password signup + login (JWT). Every agent is
  scoped to the tenant; data is isolated between customers.
- **Voice agent builder** — name, system prompt, welcome message, STT/TTS provider
  selection, VAD/turn-detection/barge-in tuning, and runtime controls.
- **Bring-your-own keys** — per-agent provider credentials (OpenAI/Azure/ElevenLabs)
  stored **encrypted at rest** (Fernet). The API only ever reports whether a key is
  set, never its value.
- **Knowledge base** — upload PDF/Word/Markdown/text; files are parsed, chunked, and
  indexed. The agent answers from them through a built-in `search_knowledge` tool.
- **MCP tools** — connect Model Context Protocol servers (HTTP/SSE/stdio). Their
  tools are loaded per call and run through the existing async function-calling path,
  so they survive barge-in.
- **Playground** — connect a mic and talk to any saved agent live.

## Project structure

```text
backend/   FastAPI: voice core (unchanged) + auth, tenants, agents, knowledge, MCP, SPA serving
frontend/  Next.js SPA (static export): login, agent builder, playground
Dockerfile, docker-compose.yml   single-container build
```

## Architecture

```mermaid
flowchart LR
  subgraph clients["Clients"]
    browser["Browser<br/>Next.js SPA · microphone and playback"]
    exotel["Exotel<br/>telephony"]
  end

  subgraph app["Single application container · FastAPI"]
    server["REST API · auth · agents<br/>Static SPA serving"]
    ws["WebSocket routes<br/>/ws/browser · /ws/exotel"]
    resolve["Resolve tenant and agent<br/>Build effective runtime config"]
    adapter["Session adapter<br/>Browser PCM · Exotel μ-law"]

    subgraph voice["Per-connection VoiceSession · asyncio queues"]
      session["VoiceSession<br/>session-local task graph"]
      audio["Inbound audio"] --> vad["Silero VAD"]
      vad --> stt["Azure Fast Transcription"]
      stt --> turn["Noise filter<br/>End-of-turn gate"]
      turn --> history["Conversation history"]
      history --> llm["Configured LLM<br/>Responses or Realtime API"]
      llm --> text["Stream text"]
      text --> tts["Azure Speech or ElevenLabs"]
      tts --> output["Outbound audio"]
      vad -. "speech onset" .-> interrupt["Barge-in handler"]
      interrupt -. "clear playback · cancel LLM/TTS<br/>truncate unheard response" .-> history
      interrupt -.-> output
      llm -. "tool calls" .-> functions["Async function executor"]
      functions -. "results" .-> history
    end

    server --> ws
    ws --> resolve --> session --> adapter
    adapter --> audio
    output --> adapter
  end

  browser <-->|"HTTPS · SPA and REST"| server
  browser <-->|"WebSocket · PCM and control"| ws
  exotel <-->|"WebSocket · media events and μ-law"| ws

  subgraph persistence["Persistence"]
    db["SQLite by default<br/>Managed PostgreSQL optional"]
    files["Persistent volume<br/>Database · knowledge uploads · secret key"]
  end
  server --> db
  resolve --> db
  functions -->|"search_knowledge"| db
  db -. "SQLite data" .-> files

  stt --> azure["Azure Speech STT"]
  llm --> llmProvider["Configured LLM provider"]
  tts --> ttsProvider["Azure Speech / ElevenLabs"]
  functions -. "MCP tools" .-> mcp["Configured MCP servers"]
  server -->|"upload and ingest"| files
  session -. "tracing and metrics" .-> langfuse["Langfuse"]
```

The SPA, REST API, and voice WebSockets are served from one FastAPI container.
Each WebSocket connection creates an isolated `VoiceSession`; agent settings and
encrypted provider credentials are loaded when the session starts. Barge-in
cancels generation and truncates assistant history to audio already heard, while
async tool calls continue and return their results to the conversation.

## Local development (split mode)

Backend:

```bash
cd backend
uv sync --extra dev
uv run python -m duplex_bot.main      # serves API + WS on :8000 (SQLite auto-created under ./data)
```

Frontend:

```bash
cd frontend
npm install
cp .env.example .env.local            # points at http://localhost:8000 for split dev
npm run dev                           # http://localhost:3000
```

The optional Alembic migrations live in `backend/alembic` for managed-Postgres
deployments. For the default SQLite container, tables are created automatically
at startup — no migration step needed.

## Checks

```bash
cd backend && uv run pytest && uv run ruff check .
cd frontend && npm run lint && npm run build
```
