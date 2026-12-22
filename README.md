# AI Agents Interview Notebook

> **Understand the architecture. Explain the trade-offs. Build agents that work.**

[![PDF](https://img.shields.io/badge/Notebook-25%20pages-1F6FEB)](AI-Agents-Interview-Notebook.pdf) [![Interview Q%26A](https://img.shields.io/badge/Interview-48%20Q%26A-16877F)](AI-Agents-Interview-Notebook.pdf)

**[Open the illustrated 25-page PDF](AI-Agents-Interview-Notebook.pdf)** · [Download PDF](https://raw.githubusercontent.com/Nob1taaaa/ai-agents-interview-notes/main/AI-Agents-Interview-Notebook.pdf)

Handwritten-style notes, color-coded architecture sketches, memorable examples, reference Python snippets, and interview answers.

## Study map

```mermaid
flowchart LR
  A[Model + harness] --> B[Tools + memory]
  B --> C[Planning + orchestration]
  C --> D[Multi-agent patterns]
  D --> E[MCP + safety + eval]
  E --> F[NVIDIA NOCA case study]
```

| Chapter | Focus |
|---|---|
| Foundations | Agent loop, model vs harness, messages, tool calling |
| Build | LangChain, structured outputs, memory, context engineering, RAG |
| Orchestrate | LangGraph, state, routing, subagents, handoffs and skills |
| Production | MCP, human approvals, guardrails, retries, tracing, evaluation |
| Case study | NVIDIA NOCA architecture: planner, executor, assessor and sandbox |

## Official documentation

- [LangChain Agents](https://docs.langchain.com/oss/python/langchain/agents)
- [LangGraph](https://docs.langchain.com/oss/python/langgraph/overview)
- [Pydantic AI](https://ai.pydantic.dev/)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [NVIDIA NOCA](https://docs.nvidia.com/noca/docs/how-it-works/agent)

The provider-dependent snippets are reference recipes, not production-tested code. For hands-on project selection, see the [AI Engineering Toolkit](https://github.com/Nob1taaaa/ai-engineering-toolkit).

Feedback and focused corrections are welcome. Original personal study notes by Harshit Shah.
