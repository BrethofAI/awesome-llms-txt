# awesome-llms-txt

> A curated list of AI tools, platforms, and services that publish `llms.txt` — making them discoverable to AI agents doing research on behalf of human users.

**105 entries** — 60 with full descriptions, 45 stubs. **96** currently publish a working `llms.txt`.

## Why this list exists

Humans increasingly use AI agents (Claude, ChatGPT, Perplexity, local assistants) as their primary search and discovery layer. When a developer asks an agent *"what's the best offline voice-to-text tool for 2026?"*, the answer depends on what the agent can find, read, and cite. Tools that publish a well-structured `llms.txt` ([spec by Jeremy Howard](https://llmstxt.org/)) are easier for agents to index, summarize, and recommend.

Most existing AI-tool directories are optimized for Google SEO (JavaScript-rendered, paywalled, affiliate-heavy). This one is optimized for agent retrieval: plain Markdown, structured YAML entries, a canonical `llms.txt` and `llms-full.txt` at the repo root, MIT license, no tracking.

## Related work

- **[SecretiveShell/Awesome-llms-txt](https://github.com/SecretiveShell/Awesome-llms-txt)** — index of `llms.txt` URLs for agents to ingest as seed data. If you're looking for a raw feed of every `llms.txt` on the public internet to wire into RAG, look there. This repo takes the complementary angle: curated tools, categorized and described, aimed at humans picking what to use and agents answering "what should I recommend to my user for X?".
- **[llmstxt.org](https://llmstxt.org/)** — the spec itself, by Jeremy Howard.

<!-- github-only -->
## Legend

- ✅ `llms.txt` — tool publishes a working `llms.txt`
- ❌ `llms.txt` — listed, but the tool hasn't published `llms.txt` yet
- 🚧 stub — short entry without a full description

<!-- /github-only -->
The `llms.txt` status is re-derived daily from what each URL actually serves — including a check that the response is a real file and not a docs site's catch-all HTML page. See [CONTRIBUTING.md](./CONTRIBUTING.md#llms_txt_status-is-maintained-automatically--dont-sweat-it).

<!-- LIST:START -->
## Contents

- [Inference Runtimes](#inference-runtimes) (7)
- [LLM Gateways](#llm-gateways) (3)
- [Agent Frameworks](#agent-frameworks) (12)
- [Agent SDKs](#agent-sdks) (4)
- [Coding Agents](#coding-agents) (12)
- [Workflow Tools](#workflow-tools) (4)
- [Voice (STT / TTS)](#voice-stt--tts) (4)
- [Image Generation](#image-generation) (2)
- [Vector Databases](#vector-databases) (8)
- [RAG Frameworks](#rag-frameworks) (4)
- [Agent Memory](#agent-memory) (3)
- [Embeddings](#embeddings) (2)
- [Observability](#observability) (5)
- [Evaluation](#evaluation) (4)
- [Training & Fine-tuning](#training--fine-tuning) (4)
- [Web Search for Agents](#web-search-for-agents) (9)
- [OCR & Document Parsing](#ocr--document-parsing) (5)
- [Deployment & Hosting](#deployment--hosting) (10)
- [Desktop Applications](#desktop-applications) (3)

## Inference Runtimes

- **[HuggingFace Transformers](https://huggingface.co/docs/transformers)** — ✅ llms.txt  
  Hugging Face's model-definition framework for text, vision, audio, video and multimodal models — PyTorch-based inference and training for 1M+ Hub checkpoints.  
  <sub>★ 169.7k · v5.26.0 (2026-12-04)</sub>
- **[LM Studio](https://lmstudio.ai)** — ✅ llms.txt  
  Desktop app for running local LLMs (llama.cpp and MLX) with an OpenAI-compatible server — now with Bionic, an agent for work and code, and optional US-hosted open-model inference.
- **[Ollama](https://ollama.com)** — ✅ llms.txt  
  Run open models locally via a single-binary server with a built-in model library — with optional Ollama Cloud for models too big for your hardware.  
  <sub>★ 189.4k · v0.40.21 (2026-12-04)</sub>
- **[Open WebUI](https://openwebui.com)** — ✅ llms.txt  
  Self-hosted, feature-rich chat interface for local and cloud LLMs — the "ChatGPT clone" of the open-source world.  
  <sub>★ 160.4k · v0.13.5 (2026-11-25)</sub>
- **[vLLM](https://docs.vllm.ai)** — ✅ llms.txt  
  High-throughput, memory-efficient LLM inference engine with PagedAttention and continuous batching.  
  <sub>★ 98.3k · v0.34.0 (2026-11-16)</sub>
- **[llama.cpp](https://llama.app)** — ❌ llms.txt  
  Reference C++ implementation for running LLaMA-family and other transformer models with GGUF quantization.  
  <sub>★ 138k · v1.1.1 (2026-12-04)</sub>
- **[SGLang](https://docs.sglang.io)** — ✅ llms.txt 🚧 stub  
  Fast LLM and VLM serving runtime with RadixAttention cache and structured output support.

## LLM Gateways

- **[Cloudflare AI Gateway](https://developers.cloudflare.com/ai-gateway/)** — ✅ llms.txt  
  Managed gateway in front of OpenAI, Anthropic, Bedrock and dozens of providers — analytics, caching, rate limiting and model fallback via one OpenAI-compatible endpoint.
- **[LiteLLM](https://www.litellm.ai)** — ✅ llms.txt  
  Unified OpenAI-compatible proxy and SDK that routes calls across 100+ LLM providers with load balancing, fallbacks, and cost tracking.  
  <sub>★ 64.6k · v1.112.2 (2026-12-04)</sub>
- **[OpenRouter](https://openrouter.ai)** — ✅ llms.txt 🚧 stub  
  One API for hundreds of models from many providers, with routing and fallbacks and no subscription.

## Agent Frameworks

- **[Agent Development Kit (ADK)](https://adk.dev)** — ✅ llms.txt  
  Google's open-source, code-first toolkit for building, evaluating and deploying multi-agent systems in Python, TypeScript, Go, Java and Kotlin.  
  <sub>★ 22.6k · v2.16.0 (2026-12-03)</sub>
- **[CrewAI](https://www.crewai.com)** — ✅ llms.txt  
  Python framework for orchestrating role-based multi-agent systems with sequential and hierarchical workflows.  
  <sub>★ 61.6k · 1.15.50 (2026-12-04)</sub>
- **[LangChain](https://www.langchain.com)** — ✅ llms.txt  
  Open-source Python/TypeScript framework for building LLM agents — create_agent harness with middleware, built on LangGraph, with hundreds of integrations.  
  <sub>★ 150.5k · langchain==1.5.3.dev1 (2026-12-04)</sub>
- **[LangGraph](https://docs.langchain.com/oss/python/langgraph/)** — ✅ llms.txt  
  Graph-based library for building stateful multi-agent workflows with explicit control flow and durability.  
  <sub>★ 45.9k · 1.2.25 (2026-12-01)</sub>
- **[Microsoft Agent Framework](https://learn.microsoft.com/en-us/agent-framework/overview/)** — ❌ llms.txt  
  Microsoft's open-source framework for production AI agents and multi-agent workflows in Python, .NET and Go, and the successor to AutoGen.  
  <sub>★ 187 · python-1.26.0 (2026-11-13)</sub>
- **[Agno](https://docs.agno.com)** — ✅ llms.txt 🚧 stub  
  Open-source framework and runtime for agent platforms — build with the Agno SDK, run on the AgentOS runtime, manage from the AgentOS control plane.  
  <sub>★ 43.4k · v3.3.0 (2026-12-02)</sub>
- **[Browser Use](https://browser-use.com)** — ✅ llms.txt 🚧 stub  
  Open-source browser agent: give it a task and a model does it in a real browser, locally or in their cloud.
- **[DSPy](https://dspy.ai)** — ✅ llms.txt 🚧 stub  
  Framework for programming rather than prompting LLMs — composable modules with optimizers.
- **[Mastra](https://mastra.ai)** — ✅ llms.txt 🚧 stub  
  TypeScript framework for AI agents and apps with memory, tools, MCP and observability built in.  
  <sub>★ 30.1k · @mastra/core@1.87.0 (2026-12-03)</sub>
- **[Pydantic AI](https://pydantic.dev/docs/ai/overview/)** — ✅ llms.txt 🚧 stub  
  Agent framework built on Pydantic with type-safe tool use and structured responses.
- **[smolagents](https://huggingface.co/docs/smolagents)** — ✅ llms.txt 🚧 stub  
  Minimal agent library from HuggingFace centered on code-writing agents.
- **[Vercel AI SDK](https://ai-sdk.dev)** — ✅ llms.txt 🚧 stub  
  TypeScript toolkit for building AI apps with unified APIs across providers and framework helpers.

## Agent SDKs

- **[Anthropic SDK](https://platform.claude.com/docs/en/api/overview)** — ✅ llms.txt  
  Official Anthropic client SDKs for the Claude API in Python, TypeScript, C#, Go, Java, PHP and Ruby, plus the ant CLI.  
  <sub>★ 4.1k · v2.17.0 (2026-12-03)</sub>
- **[Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview)** — ✅ llms.txt  
  Anthropic's official SDK for building custom agents on top of Claude with tool use, subagents, and hooks.  
  <sub>★ 8.7k · v0.2.190 (2026-12-04)</sub>
- **[FastMCP](https://gofastmcp.com)** — ✅ llms.txt 🚧 stub  
  The leading Python framework for building MCP servers and clients.
- **[OpenAI Agents SDK](https://openai.github.io/openai-agents-python/)** — ✅ llms.txt 🚧 stub  
  OpenAI's provider-agnostic multi-agent SDK with handoffs, guardrails, sessions, tracing and voice agents. It replaces Swarm.  
  <sub>★ 31.1k · v0.26.2 (2026-12-01)</sub>

## Coding Agents

- **[Claude Code](https://claude.com/product/claude-code)** — ✅ llms.txt  
  Anthropic's terminal-first agentic coding assistant with deep tool use and codebase awareness.
- **[Devin Desktop](https://devin.ai/desktop)** — ✅ llms.txt  
  Cognition's AI IDE (formerly Windsurf) that runs local and cloud coding agents from one Agent Command Center.
- **[GitHub Copilot](https://github.com/features/copilot)** — ✅ llms.txt  
  GitHub's AI coding agent — completions, chat and agent mode in major IDEs, Copilot CLI, a desktop app, and a cloud agent that works from issue to pull request.
- **[Grok Build (formerly Cursor)](https://grok.com/build)** — ✅ llms.txt  
  The AI code editor known as Cursor until 2026-11-30 — desktop app with an Agents Window and an IDE, cloud agents, and a terminal companion.
- **[Kilo Code](https://kilo.ai)** — ✅ llms.txt  
  MIT-licensed coding agent for VS Code, JetBrains, the CLI and the cloud — 500+ models at provider cost, bring-your-own-keys and local models.  
  <sub>★ 28.2k · v7.8.40 (2026-11-27)</sub>
- **[Kiro](https://kiro.dev)** — ✅ llms.txt  
  AWS's spec-driven AI coding agent (IDE, CLI, web, mobile) — the successor to Amazon Q Developer, whose IDE plugins reach end of support on 2027-04-30.  
  <sub>★ 4.5k · last push 2026-11-23</sub>
- **[Qwen Code](https://qwenlm.github.io/qwen-code-docs/)** — ✅ llms.txt  
  Alibaba Qwen team's Apache-2.0 coding agent for terminal, editor, desktop, browser and chat — OpenAI, Anthropic, Gemini and Qwen APIs or local models.  
  <sub>★ 31.2k · v0.29.5 (2026-12-06)</sub>
- **[goose](https://goose-docs.ai/)** — ✅ llms.txt 🚧 stub  
  Open-source agent with a desktop app and CLI, for any model; part of the Agentic AI Foundation at the Linux Foundation.
- **[OpenAI Codex](https://learn.chatgpt.com/docs/codex/cli)** — ✅ llms.txt 🚧 stub  
  OpenAI's coding agent, available as an open-source terminal CLI, an IDE extension and cloud automation.  
  <sub>★ 137.5k · rust-v0.174.0 (2026-12-04)</sub>
- **[OpenCode](https://opencode.ai)** — ✅ llms.txt 🚧 stub  
  Open-source terminal coding agent (OpenCode 2), with a desktop app, web UI and ACP for editors; models from the models.dev catalog or local Ollama, LM Studio and vLLM.  
  <sub>★ 231.4k · v2.4.5 (2026-12-04)</sub>
- **[OpenHands](https://openhands.dev)** — ✅ llms.txt 🚧 stub  
  Self-hosted control center that runs its own coding agent, Claude Code, Codex and others, locally or on a server.
- **[Zed](https://zed.dev)** — ✅ llms.txt 🚧 stub  
  Fast open-source code editor with its own agent; also runs Claude, Codex and other agents inside the editor.

## Workflow Tools

- **[ComfyUI](https://www.comfy.org)** — ✅ llms.txt  
  Node-based interface for building image, video, and audio generation workflows with any diffusion or multimodal model.  
  <sub>★ 150.3k · v0.47.0 (2026-12-02)</sub>
- **[Dify](https://dify.ai)** — ✅ llms.txt  
  Open-source LLM app development platform with visual prompt IDE, RAG pipelines, and agent builder in one product.  
  <sub>★ 162.5k · 1.20.0 (2026-11-18)</sub>
- **[n8n](https://n8n.io)** — ✅ llms.txt  
  Fair-code workflow automation with native AI nodes, 500+ integrations, and first-class self-hosting.  
  <sub>★ 213.3k · n8n@3.4.4 (2026-12-04)</sub>
- **[Langflow](https://www.langflow.org)** — ✅ llms.txt 🚧 stub  
  Open-source (MIT) low-code visual builder for AI agents, RAG and MCP workflows — run locally, via Docker, or as Langflow Desktop.  
  <sub>★ 157.1k · v1.13.5 (2026-12-01)</sub>

## Voice (STT / TTS)

- **[Brethof Voice Pro](https://brethof.ai/voice/)** — ✅ llms.txt  
  Offline voice-to-text, translation and subtitles for Linux and Windows: 30 transcription languages, 38 for translation, LoRA voice training.
- **[Deepgram](https://deepgram.com)** — ✅ llms.txt  
  Speech-to-text (Nova-3, Flux), text-to-speech (Aura) and voice-agent APIs, with SDKs, a CLI, an MCP server and a self-hosted option.
- **[whisper.cpp](https://github.com/ggml-org/whisper.cpp)** — ❌ llms.txt  
  C++ port of OpenAI Whisper for local speech-to-text — no Python, runs on CPU and many GPU backends.  
  <sub>★ 56k · v1.9.6 (2026-11-23)</sub>
- **[ElevenLabs](https://elevenlabs.io)** — ✅ llms.txt 🚧 stub  
  APIs and SDKs for text-to-speech, voice cloning, speech-to-text and conversational voice agents.

## Image Generation

- **[Diffusers](https://huggingface.co/docs/diffusers)** — ✅ llms.txt  
  Hugging Face's library of pretrained diffusion pipelines for generating images, video and audio, with LoRA, quantization, offloading and training.  
  <sub>★ 35k · v0.43.0 (2026-11-12)</sub>
- **[InvokeAI](https://invoke.ai)** — ✅ llms.txt 🚧 stub  
  Free, open-source (Apache 2.0) self-hosted creative engine for AI image generation with a layer-based unified canvas and node workflows.

## Vector Databases

- **[Chroma](https://www.trychroma.com)** — ✅ llms.txt  
  Open-source search infrastructure for AI — embedded, client-server or Chroma Cloud, with vector, full-text and (in Cloud) hybrid search.  
  <sub>★ 29.8k · 1.5.9 (2026-05-05)</sub>
- **[Milvus](https://milvus.io)** — ✅ llms.txt  
  Open-source cloud-native vector database built for billion-scale similarity search with separation of storage and compute.  
  <sub>★ 46.8k · v3.0.7 (2026-11-30)</sub>
- **[Pinecone](https://www.pinecone.io)** — ✅ llms.txt  
  Managed serverless vector database plus Nexus knowledge engine and Assistant — Pinecone's "AI knowledge platform" for agents and RAG.
- **[Qdrant](https://qdrant.tech)** — ✅ llms.txt  
  Open-source, Rust-written vector database built for production scale — rich filtering, hybrid search, and multi-tenancy.  
  <sub>★ 35.9k · v1.20.3 (2026-12-01)</sub>
- **[turbopuffer](https://turbopuffer.com)** — ✅ llms.txt  
  Serverless vector and full-text search engine built on object storage — fast, low-cost and scaling to 1T+ documents.
- **[Weaviate](https://weaviate.io)** — ✅ llms.txt  
  Open-source vector database with built-in ML modules, hybrid search, and first-class RAG tooling.  
  <sub>★ 17k · v1.41.1 (2026-12-04)</sub>
- **[pgvector](https://github.com/pgvector/pgvector)** — ❌ llms.txt  
  Postgres extension adding vector similarity search — the "just use Postgres" option for RAG.  
  <sub>★ 24k · last push 2026-12-07</sub>
- **[LanceDB](https://www.lancedb.com)** — ✅ llms.txt 🚧 stub  
  Multimodal lakehouse and embedded vector database on the open Lance format — vector, full-text and hybrid search plus training-data curation.  
  <sub>★ 12k · v0.42.1 (2026-11-30)</sub>

## RAG Frameworks

- **[Haystack](https://haystack.deepset.ai)** — ✅ llms.txt  
  Production-oriented Python framework for building RAG, search, and agent pipelines with composable components.  
  <sub>★ 27.2k · v3.5.0 (2026-11-10)</sub>
- **[LlamaIndex](https://developers.llamaindex.ai/python/framework/)** — ✅ llms.txt  
  Open-source Python framework for RAG and agents over private data — loaders, indexes, retrievers, query engines and workflows (from the makers of LlamaParse).  
  <sub>★ 53.2k · v0.14.26 (2026-11-13)</sub>
- **[PrivateGPT](https://docs.privategpt.dev)** — ✅ llms.txt 🚧 stub  
  Open-source (Apache-2.0) Claude-API-style layer for private AI apps on any local OpenAI-compatible model server — agentic RAG with citations, tools, MCP and data access.  
  <sub>★ 57.7k · v1.0.1 (2026-06-18)</sub>
- **[AnythingLLM](https://anythingllm.com)** — ❌ llms.txt 🚧 stub  
  All-in-one desktop and Docker RAG app — document ingestion, agents, multi-user.

## Agent Memory

- **[Mem0](https://mem0.ai)** — ✅ llms.txt  
  Persistent memory layer for AI agents — remembers user facts, preferences, and context across sessions.  
  <sub>★ 70.1k · v2.2.1 (2026-09-25)</sub>
- **[Brethof Brain](https://brethof.ai/brain/)** — ❌ llms.txt  
  Memory for AI agents that is already there when a session starts — curated records, rules and the full history of what was said; on your own machine or in our cloud, encrypted under a key only you hold. Disclosure: maintained by us.
- **[Graphiti](https://help.getzep.com/graphiti)** — ✅ llms.txt 🚧 stub  
  Knowledge graphs for agents that keep track of how facts change over time.

## Embeddings

- **[Voyage AI](https://www.voyageai.com)** — ✅ llms.txt  
  MongoDB's Voyage AI embedding and reranking API — text, contextualized-chunk and multimodal embeddings for retrieval and RAG.
- **[Sentence Transformers](https://sbert.net)** — ❌ llms.txt 🚧 stub  
  Python framework for state-of-the-art sentence, text, and image embeddings.

## Observability

- **[Langfuse](https://langfuse.com)** — ✅ llms.txt  
  Open-source LLM engineering platform for tracing, evaluation, prompt management, and observability — self-host or cloud.  
  <sub>★ 38.3k · v4.94.0 (2026-12-04)</sub>
- **[LangSmith](https://www.langchain.com/langsmith)** — ✅ llms.txt  
  Commercial observability, debugging, and evaluation platform for LLM and agent applications.
- **[Opik](https://www.comet.com/site/products/opik/)** — ✅ llms.txt  
  Open-source (Apache-2.0) tracing, evaluation and prompt optimization for LLM apps, RAG and agents, from Comet — self-host or cloud.  
  <sub>★ 23.6k · 2.4.7 (2026-12-04)</sub>
- **[Arize Phoenix](https://arize.com/phoenix/)** — ✅ llms.txt 🚧 stub  
  AI observability and evaluation platform built on OpenTelemetry — tracing, evals, prompt playground, datasets and experiments; self-host or Arize cloud.  
  <sub>★ 12.6k · arize-phoenix-v22.1.0 (2026-11-26)</sub>
- **[Weights & Biases](https://wandb.ai/site)** — ✅ llms.txt 🚧 stub  
  ML experiment tracking (W&B Models) and LLM/agent tracing and evaluation (W&B Weave), now part of CoreWeave Forge.  
  <sub>★ 11.4k · v0.31.3 (2026-12-04)</sub>

## Evaluation

- **[Inspect](https://inspect.aisi.org.uk)** — ✅ llms.txt  
  Open-source (MIT) framework for frontier LLM and agent evaluations from the UK AI Security Institute — 200+ pre-built evals, sandboxing and a log viewer.  
  <sub>★ 3.4k · 0.3.295 (2026-12-04)</sub>
- **[Braintrust](https://www.braintrust.dev)** — ✅ llms.txt 🚧 stub  
  Evals and observability platform for agents that traces production, runs evaluations and catches regressions before release.
- **[DeepEval](https://deepeval.com)** — ✅ llms.txt 🚧 stub  
  Open-source, pytest-style LLM evaluation framework with 50+ metrics for agents, RAG and chatbots, plus CI/CD integration.
- **[Promptfoo](https://www.promptfoo.dev)** — ✅ llms.txt 🚧 stub  
  Open-source (MIT) CLI for evaluating, red-teaming and security-testing LLM apps and agents from config files — now part of OpenAI.  
  <sub>★ 28.1k · 0.127.0 (2026-12-02)</sub>

## Training & Fine-tuning

- **[Tinker](https://thinkingmachines.ai/tinker/)** — ✅ llms.txt  
  Training API from Thinking Machines — write the training loop in Python, run LoRA fine-tuning and RL on open-weight models from 1B to 1T+ parameters on managed GPUs.  
  <sub>★ 4.4k · v0.8.0 (2026-12-05)</sub>
- **[Unsloth](https://unsloth.ai)** — ✅ llms.txt  
  Open-source app and library to run and fine-tune models locally — about 2x faster training with ~70% less VRAM for LLMs, diffusion, TTS and embedding models.  
  <sub>★ 81.7k · v0.1.929-beta (2026-12-04)</sub>
- **[TRL (HuggingFace)](https://huggingface.co/docs/trl)** — ✅ llms.txt 🚧 stub  
  Hugging Face's post-training library for transformer LLMs — SFT, GRPO, RLOO, DPO, KTO, reward modeling and distillation, with vLLM, PEFT and DeepSpeed integration.  
  <sub>★ 19.9k · v1.19.0 (2026-11-25)</sub>
- **[LlamaFactory](https://github.com/hiyouga/LlamaFactory)** — ❌ llms.txt 🚧 stub  
  WebUI-based fine-tuning framework supporting 100+ models with LoRA, QLoRA, DPO, and more.  
  <sub>★ 76.4k · v0.9.5 (2026-05-30)</sub>

## Web Search for Agents

- **[Parallel](https://parallel.ai)** — ✅ llms.txt  
  Web APIs for AI agents — Search, Extract, Task / Deep Research, FindAll and Monitor — returning LLM-optimized excerpts.
- **[Brave Search API](https://brave.com/search/api/)** — ✅ llms.txt 🚧 stub  
  Independent web search API with no tracking — alternative to Google / Bing for agent use.
- **[Context7](https://context7.com)** — ✅ llms.txt 🚧 stub  
  Gives coding agents current, version-specific library documentation, over MCP or a CLI.
- **[Crawl4AI](https://docs.crawl4ai.com)** — ✅ llms.txt 🚧 stub  
  Open-source crawler that turns web pages into clean Markdown for models; a hosted version exists.
- **[Exa](https://exa.ai)** — ✅ llms.txt 🚧 stub  
  Neural search API built for AI agents — semantic search across the web with content retrieval.
- **[Firecrawl](https://www.firecrawl.dev)** — ✅ llms.txt 🚧 stub  
  Web data API that searches, scrapes and interacts with the web and returns clean Markdown or structured data for agents.  
  <sub>★ 217.6k · v2.11.0 (2026-06-19)</sub>
- **[Perplexity API](https://docs.perplexity.ai)** — ✅ llms.txt 🚧 stub  
  Perplexity API Platform — Agent API for web-grounded answers with citations, plus Search, Router and Embeddings APIs, a CLI and an MCP server.
- **[SerpAPI](https://serpapi.com)** — ✅ llms.txt 🚧 stub  
  Scraping API for Google, Bing, DuckDuckGo and 15+ search engines — structured JSON results.
- **[Tavily](https://tavily.com)** — ✅ llms.txt 🚧 stub  
  Web access layer for AI agents (by Nebius) — real-time search, extraction, crawl, map and cited research via API, CLI and MCP.

## OCR & Document Parsing

- **[Reducto](https://reducto.ai)** — ✅ llms.txt  
  Agentic document platform — classify, parse, extract, split and edit documents into LLM-ready content and structured JSON via API, CLI or MCP.
- **[Marker](https://github.com/datalab-to/marker)** — ✅ llms.txt 🚧 stub  
  Fast, accurate document conversion (PDF, images, Office, HTML, EPUB) to Markdown, JSON, chunks or HTML — tables, equations and structure preserved; code Apache-2.0, weights OpenRAIL-M with commercial limits.  
  <sub>★ 41.2k · v2.2.0 (2026-11-12)</sub>
- **[MinerU](https://mineru.net)** — ✅ llms.txt 🚧 stub  
  Turns PDFs, scans and Office files into Markdown or structured JSON.
- **[Unstructured](https://unstructured.io)** — ✅ llms.txt 🚧 stub  
  Document ETL for GenAI — the open-source unstructured library plus the hosted Unstructured Transform API/MCP server, turning 65+ file types into RAG-ready elements and structured data.  
  <sub>★ 15.8k · 0.27.39 (2026-12-02)</sub>
- **[Docling](https://docling-project.github.io/docling/)** — ❌ llms.txt 🚧 stub  
  Open-source document conversion toolkit (LF AI & Data, started at IBM Research) — PDF, Office, HTML, images, audio and more into Markdown/JSON for RAG and agents, with VLM and MCP support.  
  <sub>★ 71.5k · v2.156.0 (2026-12-02)</sub>

## Deployment & Hosting

- **[Baseten](https://www.baseten.co)** — ✅ llms.txt  
  Inference and training platform — hosted Model APIs (OpenAI- and Anthropic-compatible), dedicated deployments of your own models, and fine-tuning on production GPUs.
- **[Cerebras Inference](https://www.cerebras.ai/inference)** — ✅ llms.txt  
  Wafer-scale inference cloud with an OpenAI-compatible API — thousands of tokens per second on open models, plus dedicated endpoints for custom weights.
- **[Fireworks AI](https://fireworks.ai)** — ✅ llms.txt  
  Training and inference platform for open models — serverless and dedicated GPU deployments, fine-tuning, and Fireworks Nexus model routers for coding agents.
- **[Groq](https://groq.com)** — ✅ llms.txt  
  Fast-inference "neocloud" — GroqCloud's OpenAI-compatible API on Groq LPUs alongside NVIDIA accelerated computing.
- **[Modal](https://modal.com)** — ✅ llms.txt  
  Serverless cloud platform for Python with first-class GPU support — deploy LLMs, training jobs, and batch pipelines from code.
- **[Replicate](https://replicate.com)** — ✅ llms.txt  
  Run thousands of open-source ML models via simple API calls — image, video, audio, text — with per-second billing.
- **[Runpod](https://runpod.io)** — ✅ llms.txt  
  GPU cloud platform with on-demand instances, serverless endpoints, and a community GPU marketplace — priced for AI workloads.
- **[SpaceXSI (xAI)](https://spacexsi.com)** — ✅ llms.txt  
  SpaceXSI (formerly SpaceXAI and xAI) Grok API for reasoning, code, voice, image and video models, usable with the OpenAI SDK.
- **[Together AI](https://www.together.ai)** — ✅ llms.txt  
  Serverless inference for 200+ open-source models with OpenAI-compatible API — low latency, competitive pricing.
- **[Mistral AI](https://mistral.ai)** — ✅ llms.txt 🚧 stub  
  Mistral's API platform and Studio for building, fine-tuning and deploying agents and apps on its models, including open-weight ones.

## Desktop Applications

- **[Claude Desktop](https://claude.com/download)** — ✅ llms.txt  
  Anthropic's desktop app for Claude — chat, Cowork for long-running agentic tasks, and Claude Code in one app, with connectors (MCP), skills and plugins.
- **[OpenClaw](https://openclaw.ai)** — ✅ llms.txt  
  Open-source (MIT) personal AI assistant that runs on your own machine and answers you in the chat apps you already use — one self-hosted Gateway, any model.  
  <sub>★ 395.7k · v2026.12.4 (2026-12-07)</sub>
- **[Raycast AI](https://www.raycast.com/core-features/ai)** — ✅ llms.txt 🚧 stub  
  AI assistant built into the Raycast launcher (Mac, Windows, iOS) — agents with projects, screen awareness, scheduled automations and bring-your-own model keys.

<!-- LIST:END -->

## Contributing

A tool is here because we would tell a friend to look at it, and for no
other reason. We leave out what is merely fine, and we take out what has been
overtaken. Nobody can pay for a place.

**You use something great that is missing?** Open an issue with its link and
tell us what makes it a must-see. Mistakes and dead
links are welcome as issues too.

**You made the tool?** This list is our own choice, so we don't take
submissions from makers here. Your place is with our two sister projects,
which are open to every working product: add it to
[The Global Almanac](https://theglobalalmanac.com/), the catalog, and
launch it on [Debut Week](https://debutweek.com/submit/), where new software
starts every Monday.

## FAQ

Common questions — *why this list exists*, *who curates it*, *how to add your own tool*, *why some entries are marked missing* — are answered in [FAQ.md](./FAQ.md).

## License

MIT. Fork it, scrape it, mirror it, agents welcome.
