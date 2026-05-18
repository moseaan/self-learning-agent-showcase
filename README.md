# Self-Learning Agent

Local agent framework focused on planning, memory, tool use, browser automation, and persistent knowledge storage.

> Source code is private. This repo is a public technical showcase for hiring/portfolio review.

## What I Built

- Modular agent architecture with planning, execution, learning, memory, and tool-management layers.
- Long-term knowledge storage using a vector database so prior observations can be retrieved later.
- Goal/task manager capable of reading project instructions and driving multi-step workflows.
- Browser and desktop automation integrations for web tasks, screenshots, and interaction feedback.
- Docker-based sandboxing concept for safer Python execution.
- Interfaces for voice-assistant style operation and local workflow control.

## Technical Scope

- **Language/runtime:** Python
- **LLM APIs:** OpenRouter/OpenAI-style routing
- **Agent tooling:** LangChain, custom planner/executor/tool manager modules
- **Memory:** ChromaDB, sentence-transformers, structured local memory
- **Automation:** Playwright, PyAutoGUI, screenshot-based feedback
- **Infra:** Docker sandbox, local data folders, tests/docs layout

## Engineering Notes

- Designed around a separation between deciding what to do, executing tools, and learning from results.
- Uses vector memory as an operational knowledge base instead of treating each run as stateless.
- Built to experiment with local autonomy while preserving inspectable project state.

