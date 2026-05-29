# Agent Memory with Redis

Memory-enabled AI travel agent with Redis and LangGraph: checkpointing, vector memory, chat UI.

This project builds a travel assistant that remembers user preferences across a conversation and
recalls them in future turns. It uses Redis for both kinds of agent memory:

- **Short-term memory** — conversation state is checkpointed per thread with `RedisSaver`.
- **Long-term memory** — episodic and semantic memories are embedded and stored in a RedisVL
  vector index, with semantic search and in-line deduplication.
- **Interactive chat UI** — an in-notebook `ipywidgets` interface with a live panel showing the
  memories stored and the tool calls / summarization happening each turn.

## Credits

This project started from the **"Agent Memory with Redis"** tutorial in Nir Diamant's
[*Agents Towards Production*](https://github.com/NirDiamant/agents-towards-production) repository:
[the original notebook](https://github.com/NirDiamant/agents-towards-production/blob/main/tutorials/agent-memory-with-redis/agent_memory_tutorial.ipynb).

I found the sample via the Redis whitepaper
[*Mastering Agent Memory with LangGraph and Redis*](https://redis.io/guides/mastering-agent-memory-with-langgraph-and-redis/).

This version updates the sample to current libraries (LangChain `create_agent`, LangGraph 1.x),
loads secrets from a `.env` file, and replaces the terminal `input()` loop with an in-notebook
chat UI.

## Setup

Requires [`uv`](https://docs.astral.sh/uv/) and Python 3.13+.

```bash
uv sync
```

Copy `.env.example` to `.env` and fill in your values:

```bash
cp .env.example .env
```

- `OPENAI_API_KEY` — OpenAI API key (used for the LLM and embeddings).
- `REDIS_URL` — a Redis connection URL. Use [Redis Cloud](https://redis.io/try-free/) (free tier)
  or a local Redis Stack instance (`redis://localhost:6379`).

## Run

Open `agent_memory_tutorial_v2.ipynb` in your notebook environment (VS Code, JupyterLab, Jupyter
Notebook, or Google Colab), select the project's `.venv` as the kernel, and run the cells top to
bottom. To use JupyterLab from the CLI, add it first:

```bash
uv add jupyterlab
uv run jupyter lab
```

`agent_memory_tutorial_v2.ipynb` is the current notebook; `agent_memory_tutorial_v1.ipynb` is an
earlier snapshot.
