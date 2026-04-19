# ⚡ AI Agent Workflow Visual Script Builder

> **Design AI agent pipelines with drag-drop simplicity — no code required.**

[![License: MIT](https://img.shields.io/badge/License-MIT-cyan.svg)](LICENSE)
[![Status](https://img.shields.io/badge/status-active%20development-7c3aed.svg)]()
[![Stack](https://img.shields.io/badge/stack-Node.js%20%7C%20Vanilla%20JS%20%7C%20LLM-00f5ff.svg)]()

---

![Workflow Visual Builder — Agency Content Pipeline](docs/workflow-visual.png)

---

## What is this?

AI Agent Workflow Visual Script Builder is a **node-based visual scripting engine** for AI agents. Connect agents, tools, and services into automated pipelines — visually. Run them against real LLMs with a single click.

Think of it as **n8n meets AI agents** — but built for multi-agent orchestration with LLM-native step types.

---

## Core Concepts

### Step Types

| Type | What it does |
|------|-------------|
| `agent` | Call an AI agent — passes context, gets LLM response |
| `service` | Call an external service (API, microstock, YouTube, social…) |
| `notify` | Emit a real-time event via Socket.io |
| `wait` | Pause execution for N seconds |

### Workflow Structure

```json
{
  "id": "agency-brief",
  "name": "Agency Content Pipeline",
  "trigger": "manual",
  "steps": [
    { "id": "s1", "type": "agent",   "agentId": "sari",  "input": "Analyze brief: {{brief}}" },
    { "id": "s2", "type": "agent",   "agentId": "dewi",  "input": "Create visual concept for: {{s1.output}}" },
    { "id": "s3", "type": "service", "service": "microstock", "action": "generate" },
    { "id": "s4", "type": "notify",  "event": "pipeline:done", "message": "{{s2.output}}" }
  ]
}
```

---

## Features

### Visual Editor
- Canvas-based node editor — drag, connect, arrange
- Node palette: agents, services, conditions, loops
- Live wire rendering between connected steps
- Import / export workflow JSON
- "Send to Engine" — runs workflow against live gateway

### Execution Engine
- Async step-by-step execution with real LLM calls
- `{{varName}}` template interpolation between steps
- Per-step output stored — each step can reference previous
- Real-time Socket.io events: `workflow:started` → `workflow:step` → `workflow:done`
- Cancel running workflows mid-execution
- Persistent run history (stored as JSON)

### Multi-Agent Orchestration
- Assign any step to any agent — per-agent model routing
- Agent identity follows the step (memory + personality + model)
- Chain unlimited agents in sequence or parallel
- Context accumulates across the chain

### Trigger Types
| Trigger | Description |
|---------|-------------|
| `manual` | Run on-demand via UI or API |
| `schedule` | Cron expression — daily, hourly, custom |
| `event` | Fire on Socket.io event (e.g. new inbox item) |
| `webhook` | HTTP POST from external service |

---

## Built-in Workflow Templates

| Template | Description |
|----------|-------------|
| `microstock-daily` | Generate → enhance metadata → upload to Adobe Stock |
| `agency-brief` | Brief → strategy → creative → copy → images → schedule |
| `content-calendar` | Research trends → plan → write → queue to backlog |
| `npc-morning-brief` | Daily briefing for all agents — context + tasks |
| `sidix-training` | Capture findings → format → push to SIDIX corpus |

---

## Architecture

```
Visual Editor (browser canvas)
    └── Nodes + Wires → Workflow JSON
            │
            ▼
Workflow Engine (Node.js)
    ├── loadAll()     — reads config/workflows/*.json
    ├── run(id, ctx)  — async execution loop
    ├── _executeStepAsync() — LLM call via ai-connector
    └── emit Socket.io events per step
            │
            ▼
AI Connector (multi-provider)
    Anthropic · OpenAI · Mistral · Gemini · OpenRouter · Ollama
```

---

## API

```
POST /api/workflow-engine/run
     body: { defId, context: { brief: "..." } }
     returns: { runId }

GET  /api/workflow-engine/runs
GET  /api/workflow-engine/runs/:runId
POST /api/workflow-engine/runs/:runId/cancel

GET  /api/workflow-engine/defs
POST /api/workflow-engine/defs/import
```

Real-time events via Socket.io:
```
workflow:started  → { runId, defId, defName }
workflow:step     → { runId, stepId, type, status, output }
workflow:done     → { runId, status, duration, steps }
```

---

## Getting Started

```bash
git clone https://github.com/fahmiwol/AI-agent-Workflow-visual-script-builder.git
cd AI-agent-Workflow-visual-script-builder
npm install
node server/gateway.js
# → Open browser → Admin Panel → Workflows tab
# → Or: http://localhost:8080 → SOP Editor button
```

---

## Roadmap

| Phase | Feature | Status |
|-------|---------|--------|
| 1 | Workflow engine (async LLM steps, JSON defs) | ✅ Done |
| 2 | Visual editor (node canvas, wire rendering) | ✅ Done |
| 3 | Send to Engine from visual editor | ✅ Done |
| 4 | Condition nodes (if/else branching) | 🔧 Planned |
| 5 | Loop nodes (forEach over array output) | 📋 Planned |
| 6 | Standalone SaaS (embed in any app) | 📋 Planned |

---

## Part of the NPC Agent AI Ecosystem

This repo is the SOP Builder module of:
👉 [NPC-Agent-AI-Ecosystem](https://github.com/fahmiwol/NPC-Agent-AI-Ecosystem)

Can also be used **standalone** — plug into any Node.js app with your own agent definitions.

---

## License

MIT — free to use, build on, and extend.  
Built by [Fahmi Ghani](https://github.com/fahmiwol) · Part of TIRANYX ecosystem

> *"Build once. Deploy agents everywhere."*
