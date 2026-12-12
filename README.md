# Hi, I'm Usman 👋

Agentic AI Engineer. I build AI agents, multi-agent systems and RAG pipelines in Python with LangGraph, LangChain, MCP and FastAPI. I'm open to remote AI Engineer and LLM Engineer roles.

My agents do more than chat. They call tools, run in sandboxes, and stop to ask a human when they're unsure. I also measure them. Every project below has an eval or tests, and I've kept the numbers I got, bad ones included.

## Projects

| Project | What it does | Result |
|---|---|---|
| [**LexGate**](https://github.com/connect-usman-m/legal-crag) | Corrective RAG for legal QA over GDPR and three EDPB guidelines. A LangGraph gate judges the evidence before the model answers. | 67% correct vs 33% for naive RAG on 15 frozen questions. The gate picked the right branch on 14 of 15. |
| [**supportflow-ai**](https://github.com/connect-usman-m/supportflow-ai) | Multi-agent support: a supervisor routes each ticket to 1 of 3 specialists, a judge checks the answer, and a human gets what's left. | Checkpoint memory, LangSmith traces on every step |
| [**RAGLens**](https://github.com/connect-usman-m/rag-lens) | Document Q&A with BM25 + vector hybrid retrieval and cross-encoder re-ranking. | Hit@3 1.00 vs 0.75 for vector only (20-question golden set) |
| [**Autonomous Research Agent**](https://github.com/connect-usman-m/autonomous-research-agent-hitl) | Plans searches, scores its own evidence, and pauses for human review when confidence is low. | [Live demo](https://ara-ui.onrender.com) |
| [**DevMCP-Agent**](https://github.com/connect-usman-m/dev-mcp-agent) | CLI developer agent with a custom MCP server. Shell commands run in a Docker sandbox with no network. | 3 MCP tools, allowlisted commands |
| [**HealFlow**](https://github.com/connect-usman-m/HealFlow) | Self-healing data pipeline agent. It detects, diagnoses and fixes ETL failures, and escalates when it can't. | Escalates after 2 failed fixes |

## Stack

Python · LangGraph · LangChain · LangSmith · MCP · RAG · FastAPI · Docker · Chroma · Groq · Streamlit · LLM Evaluation

Before AI, I spent 2 years as a Unity developer at The Gaminators Group, shipping games in C#.

## Find me

- LinkedIn: https://www.linkedin.com/in/connect-usman-m/
- Portfolio: https://connect-usman-m.vercel.app
