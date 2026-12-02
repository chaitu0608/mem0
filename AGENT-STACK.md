# Mem0 in the Agent Stack

> Guide written by **Chaitanya Dhamdhere** for [Agent Stack](https://github.com/chaitu0608/agent-stack).
> Upstream project: [mem0ai/mem0](https://github.com/mem0ai/mem0) by Mem0 · License: Apache-2.0 (see LICENSE).

**Layer:** Memory — What lets a swarm stop starting from zero: project context, user memory, structured facts.

## What it is

Extracts durable facts from conversations, stores them in a vector store (plus optional graph), deduplicates and updates them, and returns the relevant ones on search. Works self-hosted or as a managed platform, from Python, TypeScript or a CLI.

## Its job in a swarm

Episodic and user memory. Agents call add() after a run and search() before the next one, so preferences and decisions carry across sessions and across agents.

## Install

```bash
pip install mem0ai   # or: npm install mem0ai
```

## Quick start

```python
from mem0 import Memory

m = Memory()
m.add([{"role": "user", "content": "I deploy everything on Vercel."}], user_id="chaitanya")

hits = m.search("Where do I deploy?", filters={"user_id": "chaitanya"})
print(hits)
```

## Wiring it in, step by step

1. pip install mem0ai (Python 3.10–3.13) and set OPENAI_API_KEY (the default model; configurable to Gemini).
2. Call add() with messages and user_id / agent_id / run_id.
3. Call search(query, filters={"user_id": ...}) before generating and inject hits into the prompt. Passing user_id directly to search() is rejected in current versions.
4. Choose a vector store (Qdrant, pgvector, Chroma…) for production.

## Works well with

- **Conductor** — Spec-driven development: project context lives in the repo, so every agent starts out knowing it. ([mirror](https://github.com/chaitu0608/conductor))
- **Genkit (AI Flow Kit)** — Open-source framework for AI apps and agents in TypeScript, Go and Python. ([mirror](https://github.com/chaitu0608/ai-flow-kit))
- **LangExtract** — Turns messy text into structured data and links every field to its exact source span. ([mirror](https://github.com/chaitu0608/langextract))

## Check it is connected

Run `npx github:chaitu0608/agent-stack doctor` — it runs `python3 -c "import mem0"` and reports this tool on the Agent Stack dashboard.

## Official documentation

https://docs.mem0.ai
