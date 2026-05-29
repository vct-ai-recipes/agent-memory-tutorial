# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A tutorial that builds a **memory-enabled travel agent** with Redis + LangGraph. Essentially all the code lives in a single Jupyter notebook; there is no application package, test suite, or lint config. `main.py` is an unused `uv` stub.

- **`agent_memory_tutorial_v2.ipynb`** is the active notebook. `agent_memory_tutorial_v1.ipynb` is an earlier snapshot — edit v2 unless told otherwise.

## Environment & commands

Uses **`uv`** (Python ≥ 3.13). The venv lives in `.venv`.

```bash
uv sync                 # install deps from pyproject.toml / uv.lock
uv add <pkg>            # add a dependency (updates pyproject + uv.lock)
uv run python -c "..."  # run Python in the project venv
uv run rvl index info -i agent_memories -u "$REDIS_URL"   # inspect the RedisVL index
```

There are no `test`/`lint`/`build` commands — verify notebook code by extracting a cell's source and running it under `uv run` with stubs (see "Verifying notebook code" below).

## Secrets & connections

- Secrets load from **`.env`** via `python-dotenv` (`load_dotenv()` in the first setup cell). `.env` is gitignored; `.env.example` is the template. Required keys: `OPENAI_API_KEY`, `REDIS_URL`.
- The notebook connects to **Redis Cloud** (or local). `REDIS_URL` must be exported to the environment (not just a Python variable) so the `rvl` CLI subprocess can see it — otherwise it defaults to `localhost:6379` and fails.
- **Before committing, scan the notebook source AND cell outputs for secrets** (the Redis URL embeds a password; cell outputs can capture it). A live connection means outputs may contain credentials.

## Architecture (dual-memory agent)

- **Short-term memory:** `RedisSaver` (langgraph-checkpoint-redis) checkpoints conversation state per `thread_id`.
- **Long-term memory:** a RedisVL `SearchIndex` (`agent_memories`, JSON storage, 1536-dim OpenAI embeddings) storing episodic + semantic memories, with vector similarity search and in-line dedup (`similar_memory_exists`).
- **The agent:** built with `create_agent` from `langchain.agents` (NOT the deprecated `langgraph.prebuilt.create_react_agent`). It runs its own internal tool-calling loop.
- **The graph:** a `StateGraph` wraps the agent as a node — `respond_to_user` → conditional (`execute_tools` | `summarize_conversation`) → END. Because `create_agent` already executes tools internally, `respond_to_user` returns *all* of the agent's new messages (tool-call AIMessages, ToolMessages, final reply) so the outer state/UI can observe tool activity. `summarize_conversation` collapses history via `RemoveMessage` once it exceeds `MESSAGE_SUMMARIZATION_THRESHOLD` (6).
- **In-notebook UI:** `TravelChatUI` (ipywidgets) — chat column + a memory/activity panel. It drives `graph.stream(..., stream_mode="values")` and accumulates tool-call/summarization activity **across snapshots**, because summarization removes those messages before the final snapshot.

## Critical, non-obvious gotchas

- **Memory tools' config injection:** LangChain only injects the `RunnableConfig` into a tool parameter typed *exactly* `RunnableConfig` (NOT `Optional[RunnableConfig]`, which silently stays `None`). Per-run identity lives under `config["configurable"]` — read `config["configurable"]["user_id"]`, not `config["user_id"]`. Getting this wrong makes every memory silently store under the `system` default.
- **Editing a notebook the user has open in VS Code:** disk edits do NOT reach the running kernel automatically. The user must `File: Revert File` (without saving first, which would overwrite disk edits), then **Restart Kernel → Run All**. Re-running one upstream cell is not enough — the compiled `graph` and `create_agent` agent capture old function/tool objects. Stale cell outputs can masquerade as live results; confirm what's loaded with `inspect.getsource(obj)`.

## Verifying notebook code

To test a cell without a full kernel run, extract its source and exec it against stubs:

```python
import json
nb = json.load(open('agent_memory_tutorial_v2.ipynb'))
src = next(''.join(c['source']) for c in nb['cells']
          if c.get('cell_type') == 'code' and 'class TravelChatUI' in ''.join(c['source']))
```

For graph/reducer behavior, build the real compiled `StateGraph` with a `MemorySaver` checkpointer and stub only the LLM/agent/Redis index.
