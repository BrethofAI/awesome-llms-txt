# awesome-llms-txt

> A curated list of AI tools, platforms, and services that publish `llms.txt` — making them discoverable to AI agents doing research on behalf of human users.

**134 entries** — 77 with full descriptions, 57 stubs. **106** currently publish a working `llms.txt`.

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
- 🚧 stub — minimal entry; help us flesh it out via PR

<!-- /github-only -->
The `llms.txt` status is re-derived daily from what each URL actually serves — including a check that the response is a real file and not a docs site's catch-all HTML page. See [CONTRIBUTING.md](./CONTRIBUTING.md#llms_txt_status-is-maintained-automatically--dont-sweat-it).

<!-- LIST:START -->
## Contents

- [Inference Runtimes](#inference-runtimes) (13)
- [LLM Gateways](#llm-gateways) (3)
- [Agent Frameworks](#agent-frameworks) (12)
- [Agent SDKs](#agent-sdks) (4)
- [Coding Agents](#coding-agents) (14)
- [Workflow Tools](#workflow-tools) (4)
- [Voice (STT / TTS)](#voice-stt--tts) (8)
- [Image Generation](#image-generation) (4)
- [Vector Databases](#vector-databases) (9)
- [RAG Frameworks](#rag-frameworks) (4)
- [Agent Memory](#agent-memory) (3)
- [Embeddings](#embeddings) (4)
- [Observability](#observability) (7)
- [Evaluation](#evaluation) (5)
- [Training & Fine-tuning](#training--fine-tuning) (7)
- [Web Search for Agents](#web-search-for-agents) (9)
- [OCR & Document Parsing](#ocr--document-parsing) (4)
- [Deployment & Hosting](#deployment--hosting) (12)
- [Desktop Applications](#desktop-applications) (7)
- [Shell Tools](#shell-tools) (1)

## Inference Runtimes

- **[HuggingFace Transformers](https://huggingface.co/docs/transformers)** — ✅ llms.txt  
  Hugging Face's model-definition framework for text, vision, audio, video and multimodal models — PyTorch-based inference and training for 1M+ Hub checkpoints.  
  <sub>★ 169.4k · v5.24.0 (2026-11-21)</sub>
- **[LM Studio](https://lmstudio.ai)** — ✅ llms.txt  
  Desktop app for running local LLMs (llama.cpp and MLX) with an OpenAI-compatible server — now with Bionic, an agent for work and code, and optional US-hosted open-model inference.
- **[Ollama](https://ollama.com)** — ✅ llms.txt  
  Run open models locally via a single-binary server with a built-in model library — with optional Ollama Cloud for models too big for your hardware.  
  <sub>★ 187.9k · v0.40.17 (2026-11-10)</sub>
- **[Open WebUI](https://openwebui.com)** — ✅ llms.txt  
  Self-hosted, feature-rich chat interface for local and cloud LLMs — the "ChatGPT clone" of the open-source world.  
  <sub>★ 159.3k · v0.13.4 (2026-11-17)</sub>
- **[vLLM](https://docs.vllm.ai)** — ✅ llms.txt  
  High-throughput, memory-efficient LLM inference engine with PagedAttention and continuous batching.  
  <sub>★ 97.4k · v0.34.0 (2026-11-16)</sub>
- **[Jan](https://jan.ai)** — ❌ llms.txt  
  Open-source (Apache-2.0) desktop ChatGPT alternative that runs local LLMs offline, with optional connections to cloud models.  
  <sub>★ 46k · v0.8.8 (2026-10-28)</sub>
- **[llama.cpp](https://llama.app)** — ❌ llms.txt  
  Reference C++ implementation for running LLaMA-family and other transformer models with GGUF quantization.  
  <sub>★ 136.1k · v1.0.0 (2026-11-13)</sub>
- **[LocalAI](https://localai.io)** — ❌ llms.txt  
  Open-source (MIT) self-hosted AI engine — OpenAI-, Anthropic-, Ollama- and ElevenLabs-compatible APIs for text, voice, vision, image, video and agents, no GPU required.  
  <sub>★ 50.5k · v5.0.1 (2026-11-20)</sub>
- **[KoboldCpp](https://koboldcpp.net)** — ✅ llms.txt 🚧 stub  
  Single-binary llama.cpp wrapper with KoboldAI-style UI for chat, story-writing, and RP.  
  <sub>★ 12.4k · v1.125.1 (2026-11-22)</sub>
- **[SGLang](https://docs.sglang.io)** — ✅ llms.txt 🚧 stub  
  Fast LLM and VLM serving runtime with RadixAttention cache and structured output support.
- **[ExLlamaV3](https://github.com/turboderp-org/exllamav3)** — ❌ llms.txt 🚧 stub  
  Inference library for local LLMs on consumer GPUs with EXL3 quantization and tensor/expert parallelism. It succeeds ExLlamaV2.  
  <sub>★ 1.9k · v1.6.7 (2026-11-13)</sub>
- **[MLC LLM](https://llm.mlc.ai)** — ❌ llms.txt 🚧 stub  
  Universal LLM deployment via compiled kernels — runs on iOS, Android, WebGPU, Vulkan, CUDA.
- **[TextGen](https://github.com/oobabooga/textgen)** — ❌ llms.txt 🚧 stub  
  Open-source desktop app for local LLMs (formerly Text Generation WebUI) with chat, vision, tool-calling, UI and API.  
  <sub>★ 47.7k · v4.9 (2026-05-20)</sub>

## LLM Gateways

- **[Cloudflare AI Gateway](https://developers.cloudflare.com/ai-gateway/)** — ✅ llms.txt  
  Managed gateway in front of OpenAI, Anthropic, Bedrock and dozens of providers — analytics, caching, rate limiting and model fallback via one OpenAI-compatible endpoint.
- **[LiteLLM](https://www.litellm.ai)** — ✅ llms.txt  
  Unified OpenAI-compatible proxy and SDK that routes calls across 100+ LLM providers with load balancing, fallbacks, and cost tracking.  
  <sub>★ 63.7k · v1.110.2 (2026-11-20)</sub>
- **[OpenRouter](https://openrouter.ai)** — ✅ llms.txt 🚧 stub  
  One API for hundreds of models from many providers, with routing and fallbacks and no subscription.

## Agent Frameworks

- **[Agent Development Kit (ADK)](https://adk.dev)** — ✅ llms.txt  
  Google's open-source, code-first toolkit for building, evaluating and deploying multi-agent systems in Python, TypeScript, Go, Java and Kotlin.  
  <sub>★ 22.3k · v2.15.0 (2026-11-19)</sub>
- **[CrewAI](https://www.crewai.com)** — ✅ llms.txt  
  Python framework for orchestrating role-based multi-agent systems with sequential and hierarchical workflows.  
  <sub>★ 61.2k · 1.15.44 (2026-11-19)</sub>
- **[LangChain](https://www.langchain.com)** — ✅ llms.txt  
  Open-source Python/TypeScript framework for building LLM agents — create_agent harness with middleware, built on LangGraph, with hundreds of integrations.  
  <sub>★ 150k · langchain==1.5.2 (2026-11-18)</sub>
- **[LangGraph](https://docs.langchain.com/oss/python/langgraph/)** — ✅ llms.txt  
  Graph-based library for building stateful multi-agent workflows with explicit control flow and durability.  
  <sub>★ 45.3k · 1.2.24 (2026-11-20)</sub>
- **[Microsoft Agent Framework](https://learn.microsoft.com/en-us/agent-framework/overview/)** — ❌ llms.txt  
  Microsoft's open-source framework for production AI agents and multi-agent workflows in Python, .NET and Go, and the successor to AutoGen.
- **[Agno](https://docs.agno.com)** — ✅ llms.txt 🚧 stub  
  Open-source framework and runtime for agent platforms — build with the Agno SDK, run on the AgentOS runtime, manage from the AgentOS control plane.  
  <sub>★ 43.3k · v3.2.1 (2026-11-17)</sub>
- **[DSPy](https://dspy.ai)** — ✅ llms.txt 🚧 stub  
  Framework for programming rather than prompting LLMs — composable modules with optimizers.
- **[Mastra](https://mastra.ai)** — ✅ llms.txt 🚧 stub  
  TypeScript framework for AI agents and apps with memory, tools, MCP and observability built in.  
  <sub>★ 29.7k · @mastra/core@1.84.0 (2026-11-18)</sub>
- **[Pydantic AI](https://pydantic.dev/docs/ai/overview/)** — ✅ llms.txt 🚧 stub  
  Agent framework built on Pydantic with type-safe tool use and structured responses.
- **[smolagents](https://huggingface.co/docs/smolagents)** — ✅ llms.txt 🚧 stub  
  Minimal agent library from HuggingFace centered on code-writing agents.
- **[Vercel AI SDK](https://ai-sdk.dev)** — ✅ llms.txt 🚧 stub  
  TypeScript toolkit for building AI apps with unified APIs across providers and framework helpers.
- **[Magentic](https://magentic.dev)** — ❌ llms.txt 🚧 stub  
  Type-safe Python library for building LLM-powered functions with structured outputs.

## Agent SDKs

- **[Anthropic SDK](https://platform.claude.com/docs/en/api/overview)** — ✅ llms.txt  
  Official Anthropic client SDKs for the Claude API in Python, TypeScript, C#, Go, Java, PHP and Ruby, plus the ant CLI.  
  <sub>★ 4.1k · v2.12.0 (2026-11-20)</sub>
- **[Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview)** — ✅ llms.txt  
  Anthropic's official SDK for building custom agents on top of Claude with tool use, subagents, and hooks.  
  <sub>★ 8.6k · v0.2.187 (2026-11-20)</sub>
- **[xmcp](https://xmcp.dev)** — ✅ llms.txt  
  TypeScript framework for building and deploying MCP servers, with file-based tools, prompts and resources, hot reload and framework adapters.  
  <sub>★ 1.4k · @xmcp-dev/compiler@1.10.0 (2026-11-13)</sub>
- **[OpenAI Agents SDK](https://openai.github.io/openai-agents-python/)** — ✅ llms.txt 🚧 stub  
  OpenAI's provider-agnostic multi-agent SDK with handoffs, guardrails, sessions, tracing and voice agents. It replaces Swarm.  
  <sub>★ 30.8k · v0.25.0 (2026-11-18)</sub>

## Coding Agents

- **[Claude Code](https://claude.com/product/claude-code)** — ✅ llms.txt  
  Anthropic's terminal-first agentic coding assistant with deep tool use and codebase awareness.
- **[Cursor](https://cursor.com)** — ✅ llms.txt  
  AI coding agent and editor from Anysphere (acquired by SpaceX in 2026) — desktop app, CLI and cloud agents with a multi-vendor model picker.
- **[Devin Desktop](https://devin.ai/desktop)** — ✅ llms.txt  
  Cognition's AI IDE (formerly Windsurf) that runs local and cloud coding agents from one Agent Command Center.
- **[GitHub Copilot](https://github.com/features/copilot)** — ✅ llms.txt  
  GitHub's AI coding agent — completions, chat and agent mode in major IDEs, Copilot CLI, a desktop app, and a cloud agent that works from issue to pull request.
- **[Kilo Code](https://kilo.ai)** — ✅ llms.txt  
  MIT-licensed coding agent for VS Code, JetBrains, the CLI and the cloud — 500+ models at provider cost, bring-your-own-keys and local models.  
  <sub>★ 28.1k · v7.8.32 (2026-11-20)</sub>
- **[Kiro](https://kiro.dev)** — ✅ llms.txt  
  AWS's spec-driven AI coding agent (IDE, CLI, web, mobile) — the successor to Amazon Q Developer, whose IDE plugins reach end of support on 2027-04-30.  
  <sub>★ 4.5k · last push 2026-11-05</sub>
- **[Qwen Code](https://qwenlm.github.io/qwen-code-docs/)** — ✅ llms.txt  
  Alibaba Qwen team's Apache-2.0 coding agent for terminal, editor, desktop, browser and chat — OpenAI, Anthropic, Gemini and Qwen APIs or local models.  
  <sub>★ 30.9k · v0.28.4 (2026-11-22)</sub>
- **[Aider](https://aider.chat)** — ❌ llms.txt  
  AI pair programming in your terminal — edits code across your git repo with commit-per-change discipline.  
  <sub>★ 50.2k · v0.86.0 (2025-08-09)</sub>
- **[Cline](https://cline.bot)** — ✅ llms.txt 🚧 stub  
  Open-source autonomous coding agent with Plan/Act modes and MCP support, shipped as an IDE extension, CLI, desktop app and SDK.  
  <sub>★ 71.8k · v4.1.27 (2026-11-21)</sub>
- **[Gemini CLI](https://geminicli.com)** — ✅ llms.txt 🚧 stub  
  Google's open-source terminal agent for Gemini. Unpaid-tier and Google One users were moved to Antigravity CLI on 2026-06-18; Google says it isn't optimized for Gemini 4 and points to Antigravity CLI for the latest models.  
  <sub>★ 109k · v0.70.0 (2026-11-19)</sub>
- **[OpenAI Codex](https://learn.chatgpt.com/docs/codex/cli)** — ✅ llms.txt 🚧 stub  
  OpenAI's coding agent, available as an open-source terminal CLI, an IDE extension and cloud automation.  
  <sub>★ 136.1k · rust-v0.171.0 (2026-11-20)</sub>
- **[OpenCode](https://opencode.ai)** — ✅ llms.txt 🚧 stub  
  Open-source terminal coding agent (OpenCode 2), with a desktop app, web UI and ACP for editors; models from the models.dev catalog or local Ollama, LM Studio and vLLM.  
  <sub>★ 228.6k · v1.19.6 (2026-11-17)</sub>
- **[Sourcegraph Cody](https://sourcegraph.com/docs/cody)** — ✅ llms.txt 🚧 stub  
  AI coding assistant for Sourcegraph Enterprise that pulls context from Sourcegraph code search across local and remote codebases.
- **[Open Interpreter](https://www.openinterpreter.com)** — ❌ llms.txt 🚧 stub  
  Open-source (Apache-2.0) terminal coding agent forked from OpenAI's Codex, tuned for low-cost and open-weight models with switchable harness emulation.  
  <sub>★ 68.9k · rust-v0.0.61 (2026-11-11)</sub>

## Workflow Tools

- **[ComfyUI](https://www.comfy.org)** — ✅ llms.txt  
  Node-based interface for building image, video, and audio generation workflows with any diffusion or multimodal model.  
  <sub>★ 148.2k · v0.46.0 (2026-11-18)</sub>
- **[Dify](https://dify.ai)** — ✅ llms.txt  
  Open-source LLM app development platform with visual prompt IDE, RAG pipelines, and agent builder in one product.  
  <sub>★ 161.7k · 1.20.0 (2026-11-18)</sub>
- **[n8n](https://n8n.io)** — ✅ llms.txt  
  Fair-code workflow automation with native AI nodes, 500+ integrations, and first-class self-hosting.  
  <sub>★ 211.8k · n8n@2.48.7 (2026-11-20)</sub>
- **[Langflow](https://www.langflow.org)** — ✅ llms.txt 🚧 stub  
  Open-source (MIT) low-code visual builder for AI agents, RAG and MCP workflows — run locally, via Docker, or as Langflow Desktop.  
  <sub>★ 156.9k · v1.13.3 (2026-11-17)</sub>
- **[IMBA Wallet Agent API](https://api-docs.imbawallet.com/agent)** — ✅ llms.txt  
  Prepaid Ed25519 Agent API, keyless Docs MCP (`https://imbawallet.com/mcp/docs`), and Spend MCP (`https://imbawallet.com/mcp/spend`) for virtual Visa/Mastercard cards, 150+ country travel eSIMs, and 20,000+ gift cards with zero crypto-withdrawal endpoints. Live `https://imbawallet.com/llms.txt`, `https://imbawallet.com/llms-agent.txt`, and `https://imbawallet.com/openapi/agent.json`.

## Voice (STT / TTS)

- **[Brethof Voice Pro](https://brethof.ai/voice/)** — ✅ llms.txt  
  Offline voice-to-text, translation and subtitles for Linux and Windows: 30 transcription languages, 38 for translation, LoRA voice training.
- **[Deepgram](https://deepgram.com)** — ✅ llms.txt  
  Speech-to-text (Nova-3, Flux), text-to-speech (Aura) and voice-agent APIs, with SDKs, a CLI, an MCP server and a self-hosted option.
- **[VoxCPM](https://github.com/OpenBMB/VoxCPM)** — ❌ llms.txt  
  Open-source tokenizer-free TTS (VoxCPM2, 2B) with 30 languages, voice design from text prompts, controllable voice cloning and 48kHz output.  
  <sub>★ 42.9k · 2.0.3 (2026-05-11)</sub>
- **[whisper.cpp](https://github.com/ggml-org/whisper.cpp)** — ❌ llms.txt  
  C++ port of OpenAI Whisper for local speech-to-text — no Python, runs on CPU and many GPU backends.  
  <sub>★ 55.4k · v1.9.5 (2026-10-06)</sub>
- **[ElevenLabs](https://elevenlabs.io)** — ✅ llms.txt 🚧 stub  
  APIs and SDKs for text-to-speech, voice cloning, speech-to-text and conversational voice agents.
- **[Coqui TTS](https://coqui-tts.readthedocs.io)** — ❌ llms.txt 🚧 stub  
  Deep-learning toolkit for TTS with multi-speaker models and voice cloning, now maintained in the Idiap fork.  
  <sub>★ 2.4k · v0.28.0 (2026-10-19)</sub>
- **[F5-TTS](https://github.com/SWivid/F5-TTS)** — ❌ llms.txt 🚧 stub  
  High-quality open-source TTS with voice cloning from short audio reference.  
  <sub>★ 15.6k · 1.1.22 (2026-07-23)</sub>
- **[Piper](https://github.com/OHF-Voice/piper1-gpl)** — ❌ llms.txt 🚧 stub  
  Fast, local neural text-to-speech engine with CLI, web server, Python and C/C++ APIs, now developed by the Open Home Foundation.  
  <sub>★ 6.4k · v1.8.0 (2026-09-04)</sub>

## Image Generation

- **[Diffusers](https://huggingface.co/docs/diffusers)** — ✅ llms.txt  
  Hugging Face's library of pretrained diffusion pipelines for generating images, video and audio, with LoRA, quantization, offloading and training.  
  <sub>★ 35k · v0.43.0 (2026-11-12)</sub>
- **[InvokeAI](https://invoke.ai)** — ✅ llms.txt 🚧 stub  
  Free, open-source (Apache 2.0) self-hosted creative engine for AI image generation with a layer-based unified canvas and node workflows.
- **[Krita AI Diffusion](https://github.com/Acly/krita-ai-diffusion)** — ❌ llms.txt 🚧 stub  
  Krita plugin for Stable Diffusion — inpaint, img2img, and generative layers inside Krita.  
  <sub>★ 10.9k · v1.53.0 (2026-08-22)</sub>
- **[SD.Next](https://github.com/vladmandic/sdnext)** — ❌ llms.txt 🚧 stub  
  Advanced fork of SD WebUI with broader model support (Flux, Lumina, Kolors, more).  
  <sub>★ 7.4k · last push 2026-11-22</sub>

## Vector Databases

- **[Chroma](https://www.trychroma.com)** — ✅ llms.txt  
  Open-source search infrastructure for AI — embedded, client-server or Chroma Cloud, with vector, full-text and (in Cloud) hybrid search.  
  <sub>★ 29.7k · 1.5.9 (2026-05-05)</sub>
- **[Milvus](https://milvus.io)** — ✅ llms.txt  
  Open-source cloud-native vector database built for billion-scale similarity search with separation of storage and compute.  
  <sub>★ 46.7k · v3.0.6 (2026-11-11)</sub>
- **[Pinecone](https://www.pinecone.io)** — ✅ llms.txt  
  Managed serverless vector database plus Nexus knowledge engine and Assistant — Pinecone's "AI knowledge platform" for agents and RAG.
- **[Qdrant](https://qdrant.tech)** — ✅ llms.txt  
  Open-source, Rust-written vector database built for production scale — rich filtering, hybrid search, and multi-tenancy.  
  <sub>★ 35.7k · v1.20.2 (2026-11-16)</sub>
- **[SurrealDB](https://surrealdb.com)** — ✅ llms.txt  
  Multi-model database in Rust (document, graph, vector, time-series, relational) positioned as a context and memory layer for AI agents.  
  <sub>★ 33.3k · v4.0.1 (2026-11-09)</sub>
- **[turbopuffer](https://turbopuffer.com)** — ✅ llms.txt  
  Serverless vector and full-text search engine built on object storage — fast, low-cost and scaling to 1T+ documents.
- **[Weaviate](https://weaviate.io)** — ✅ llms.txt  
  Open-source vector database with built-in ML modules, hybrid search, and first-class RAG tooling.  
  <sub>★ 17k · v1.40.7 (2026-11-20)</sub>
- **[pgvector](https://github.com/pgvector/pgvector)** — ❌ llms.txt  
  Postgres extension adding vector similarity search — the "just use Postgres" option for RAG.  
  <sub>★ 23.8k · last push 2026-11-22</sub>
- **[LanceDB](https://www.lancedb.com)** — ✅ llms.txt 🚧 stub  
  Multimodal lakehouse and embedded vector database on the open Lance format — vector, full-text and hybrid search plus training-data curation.  
  <sub>★ 12k · v0.41.0 (2026-10-29)</sub>

## RAG Frameworks

- **[Haystack](https://haystack.deepset.ai)** — ✅ llms.txt  
  Production-oriented Python framework for building RAG, search, and agent pipelines with composable components.  
  <sub>★ 27.1k · v3.5.0 (2026-11-10)</sub>
- **[LlamaIndex](https://developers.llamaindex.ai/python/framework/)** — ✅ llms.txt  
  Open-source Python framework for RAG and agents over private data — loaders, indexes, retrievers, query engines and workflows (from the makers of LlamaParse).  
  <sub>★ 53k · v0.14.26 (2026-11-13)</sub>
- **[PrivateGPT](https://docs.privategpt.dev)** — ✅ llms.txt 🚧 stub  
  Open-source (Apache-2.0) Claude-API-style layer for private AI apps on any local OpenAI-compatible model server — agentic RAG with citations, tools, MCP and data access.  
  <sub>★ 57.6k · v1.0.1 (2026-06-18)</sub>
- **[AnythingLLM](https://anythingllm.com)** — ❌ llms.txt 🚧 stub  
  All-in-one desktop and Docker RAG app — document ingestion, agents, multi-user.

## Agent Memory

- **[Claude Code memory (built in)](https://code.claude.com/docs/en/memory)** — ✅ llms.txt  
  Claude Code's own memory: CLAUDE.md (or AGENTS.md) instruction files you write, plus auto memory — notes Claude writes itself from your corrections — both loaded at the start of every session.
- **[Mem0](https://mem0.ai)** — ✅ llms.txt  
  Persistent memory layer for AI agents — remembers user facts, preferences, and context across sessions.  
  <sub>★ 69.4k · v2.2.1 (2026-09-25)</sub>
- **[Brethof Brain](https://brethof.ai/brain/)** — ❌ llms.txt  
  Memory for AI agents that is already there when a session starts — curated records, rules and the full history of what was said; on your own machine or in our cloud, encrypted under a key only you hold. Disclosure: maintained by us.  
  <sub>★ 2 · last push 2026-11-20</sub>

## Embeddings

- **[Voyage AI](https://www.voyageai.com)** — ✅ llms.txt  
  MongoDB's Voyage AI embedding and reranking API — text, contextualized-chunk and multimodal embeddings for retrieval and RAG.
- **[FastEmbed](https://qdrant.tech/documentation/fastembed/)** — ✅ llms.txt 🚧 stub  
  Lightweight embedding library from Qdrant on ONNX Runtime (no PyTorch) — dense, sparse and late-interaction embeddings and rerankers, CPU or GPU.  
  <sub>★ 3.3k · v0.9.1 (2026-10-24)</sub>
- **[BGE / FlagEmbedding](https://bge-model.com)** — ❌ llms.txt 🚧 stub  
  BAAI's open embedding and reranker models with the FlagEmbedding toolkit for inference, evaluation and fine-tuning — a one-stop retrieval toolkit for search and RAG.  
  <sub>★ 12.4k · v1.4.2 (2026-08-24)</sub>
- **[Sentence Transformers](https://sbert.net)** — ❌ llms.txt 🚧 stub  
  Python framework for state-of-the-art sentence, text, and image embeddings.

## Observability

- **[Langfuse](https://langfuse.com)** — ✅ llms.txt  
  Open-source LLM engineering platform for tracing, evaluation, prompt management, and observability — self-host or cloud.  
  <sub>★ 37.7k · v4.83.0 (2026-11-19)</sub>
- **[LangSmith](https://www.langchain.com/langsmith)** — ✅ llms.txt  
  Commercial observability, debugging, and evaluation platform for LLM and agent applications.
- **[Noveum](https://noveum.ai)** — ✅ llms.txt  
  Reliability platform for production AI agents that combines tracing, calibrated LLM-as-judge evaluation, scenario simulation and guardrails.
- **[Opik](https://www.comet.com/site/products/opik/)** — ✅ llms.txt  
  Open-source (Apache-2.0) tracing, evaluation and prompt optimization for LLM apps, RAG and agents, from Comet — self-host or cloud.  
  <sub>★ 23.5k · 2.2.152 (2026-11-20)</sub>
- **[Arize Phoenix](https://arize.com/phoenix/)** — ✅ llms.txt 🚧 stub  
  AI observability and evaluation platform built on OpenTelemetry — tracing, evals, prompt playground, datasets and experiments; self-host or Arize cloud.  
  <sub>★ 12.4k · arize-phoenix-v22.0.1 (2026-11-21)</sub>
- **[Helicone](https://www.helicone.ai)** — ✅ llms.txt 🚧 stub  
  Open-source AI gateway and LLM observability (requests, costs, latency, sessions); in maintenance mode since its 2026 acquisition by Mintlify.  
  <sub>★ 6.3k · v2025.08.21-1 (2025-08-21)</sub>
- **[Weights & Biases](https://wandb.ai/site)** — ✅ llms.txt 🚧 stub  
  ML experiment tracking (W&B Models) and LLM/agent tracing and evaluation (W&B Weave), now part of CoreWeave Forge.  
  <sub>★ 11.3k · v0.31.2 (2026-11-21)</sub>

## Evaluation

- **[agent-qa](https://vostride.com)** — ✅ llms.txt  
  Natural-language web and mobile QA with persistent memory, self-improvement, and step evidence.  
  <sub>★ 820 · v0.3.10 (2026-11-19)</sub>
- **[Inspect](https://inspect.aisi.org.uk)** — ✅ llms.txt  
  Open-source (MIT) framework for frontier LLM and agent evaluations from the UK AI Security Institute — 200+ pre-built evals, sandboxing and a log viewer.  
  <sub>★ 3.3k · 0.3.291 (2026-11-17)</sub>
- **[Braintrust](https://www.braintrust.dev)** — ✅ llms.txt 🚧 stub  
  Evals and observability platform for agents that traces production, runs evaluations and catches regressions before release.
- **[DeepEval](https://deepeval.com)** — ✅ llms.txt 🚧 stub  
  Open-source, pytest-style LLM evaluation framework with 50+ metrics for agents, RAG and chatbots, plus CI/CD integration.
- **[Promptfoo](https://www.promptfoo.dev)** — ✅ llms.txt 🚧 stub  
  Open-source (MIT) CLI for evaluating, red-teaming and security-testing LLM apps and agents from config files — now part of OpenAI.  
  <sub>★ 27.6k · 0.126.0 (2026-11-18)</sub>

## Training & Fine-tuning

- **[Tinker](https://thinkingmachines.ai/tinker/)** — ✅ llms.txt  
  Training API from Thinking Machines — write the training loop in Python, run LoRA fine-tuning and RL on open-weight models from 1B to 1T+ parameters on managed GPUs.  
  <sub>★ 4.3k · v0.7.1 (2026-11-20)</sub>
- **[Unsloth](https://unsloth.ai)** — ✅ llms.txt  
  Open-source app and library to run and fine-tune models locally — about 2x faster training with ~70% less VRAM for LLMs, diffusion, TTS and embedding models.  
  <sub>★ 80k · v0.1.922-beta (2026-11-20)</sub>
- **[AI Toolkit (Ostris)](https://github.com/ostris/ai-toolkit)** — ❌ llms.txt  
  All-in-one open-source training suite (GUI or CLI) for LoRAs and fine-tunes of image and video diffusion models — FLUX.1/FLUX.2, Qwen-Image, Z-Image, SDXL, Wan 2.x, LTX-2 and more.  
  <sub>★ 12.7k · last push 2026-11-18</sub>
- **[Axolotl](https://axolotl.ai)** — ❌ llms.txt  
  YAML-configured fine-tuning framework supporting LoRA, QLoRA, full FT, DPO, and most modern LLM architectures.  
  <sub>★ 12.7k · v0.21.1 (2026-10-27)</sub>
- **[TRL (HuggingFace)](https://huggingface.co/docs/trl)** — ✅ llms.txt 🚧 stub  
  Hugging Face's post-training library for transformer LLMs — SFT, GRPO, RLOO, DPO, KTO, reward modeling and distillation, with vLLM, PEFT and DeepSpeed integration.  
  <sub>★ 19.8k · v1.18.2 (2026-11-19)</sub>
- **[LlamaFactory](https://github.com/hiyouga/LlamaFactory)** — ❌ llms.txt 🚧 stub  
  WebUI-based fine-tuning framework supporting 100+ models with LoRA, QLoRA, DPO, and more.  
  <sub>★ 76.2k · v0.9.5 (2026-05-30)</sub>
- **[MS-Swift](https://github.com/modelscope/ms-swift)** — ❌ llms.txt 🚧 stub  
  ModelScope's training and deployment framework for 600+ LLMs and 400+ multimodal models — SFT, GRPO-family RL, DPO, Megatron parallelism.  
  <sub>★ 16.1k · v4.6.1 (2026-11-13)</sub>

## Web Search for Agents

- **[CareJobs.Now](https://carejobs.now)** — ✅ llms.txt  
  Free, read-only search of open US healthcare jobs and the pay employers post, over a remote MCP server, JSON endpoints and an OpenAPI spec, no API key.  
  <sub>★ 3 · last push 2026-10-18</sub>
- **[Parallel](https://parallel.ai)** — ✅ llms.txt  
  Web APIs for AI agents — Search, Extract, Task / Deep Research, FindAll and Monitor — returning LLM-optimized excerpts.
- **[Social Expert](https://socialexpert.app)** — ✅ llms.txt  
  TikTok content research and timestamped draft feedback through a hosted OAuth MCP server.
- **[Brave Search API](https://brave.com/search/api/)** — ✅ llms.txt 🚧 stub  
  Independent web search API with no tracking — alternative to Google / Bing for agent use.
- **[Exa](https://exa.ai)** — ✅ llms.txt 🚧 stub  
  Neural search API built for AI agents — semantic search across the web with content retrieval.
- **[Firecrawl](https://www.firecrawl.dev)** — ✅ llms.txt 🚧 stub  
  Web data API that searches, scrapes and interacts with the web and returns clean Markdown or structured data for agents.  
  <sub>★ 207.1k · v2.11.0 (2026-06-19)</sub>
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
  <sub>★ 41k · v2.2.0 (2026-11-12)</sub>
- **[Unstructured](https://unstructured.io)** — ✅ llms.txt 🚧 stub  
  Document ETL for GenAI — the open-source unstructured library plus the hosted Unstructured Transform API/MCP server, turning 65+ file types into RAG-ready elements and structured data.  
  <sub>★ 15.8k · 0.27.37 (2026-11-06)</sub>
- **[Docling](https://docling-project.github.io/docling/)** — ❌ llms.txt 🚧 stub  
  Open-source document conversion toolkit (LF AI & Data, started at IBM Research) — PDF, Office, HTML, images, audio and more into Markdown/JSON for RAG and agents, with VLM and MCP support.  
  <sub>★ 70.9k · v2.151.1 (2026-11-19)</sub>

## Deployment & Hosting

- **[Baseten](https://www.baseten.co)** — ✅ llms.txt  
  Inference and training platform — hosted Model APIs (OpenAI- and Anthropic-compatible), dedicated deployments of your own models, and fine-tuning on production GPUs.
- **[Cerebras Inference](https://www.cerebras.ai/inference)** — ✅ llms.txt  
  Wafer-scale inference cloud with an OpenAI-compatible API — thousands of tokens per second on open models, plus dedicated endpoints for custom weights.
- **[CloudGPU](https://cloudgpu.app)** — ✅ llms.txt  
  Per-minute GPU rental (RTX 4090, RTX 5090, A100) and an OpenAI-compatible model API on one prepaid balance.
- **[Fireworks AI](https://fireworks.ai)** — ✅ llms.txt  
  Training and inference platform for open models — serverless and dedicated GPU deployments, fine-tuning, and Fireworks Nexus model routers for coding agents.
- **[Groq](https://groq.com)** — ✅ llms.txt  
  Fast-inference "neocloud" — GroqCloud's OpenAI-compatible API on Groq LPUs alongside NVIDIA accelerated computing.
- **[Modal](https://modal.com)** — ✅ llms.txt  
  Serverless cloud platform for Python with first-class GPU support — deploy LLMs, training jobs, and batch pipelines from code.
- **[Ollama Cloud](https://docs.ollama.com/cloud)** — ✅ llms.txt  
  Ollama's hosted inference for large open models — the same Ollama app, CLI and API, plus OpenAI- and Anthropic-compatible endpoints, with a free tier and usage credits.
- **[Replicate](https://replicate.com)** — ✅ llms.txt  
  Run thousands of open-source ML models via simple API calls — image, video, audio, text — with per-second billing.
- **[Runpod](https://runpod.io)** — ✅ llms.txt  
  GPU cloud platform with on-demand instances, serverless endpoints, and a community GPU marketplace — priced for AI workloads.
- **[SpaceXSI (xAI)](https://x.ai)** — ✅ llms.txt  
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
  <sub>★ 395.1k · v2026.11.6 (2026-11-19)</sub>
- **[Retrace](https://juw12.github.io/retrace/)** — ✅ llms.txt  
  Finds the AI, prompt, model and settings behind an image, a text, a website or a chatbot API, locally.  
  <sub>★ 0 · v1.1.0 (2026-11-07)</sub>
- **[Verbaia](https://verbaia.com)** — ✅ llms.txt  
  Second-pass editing for transcripts — reads your text against its audio and hands back clean text.
- **[Orkas](https://orkas.ai)** — ✅ llms.txt 🚧 stub  
  Open-source (MIT) multi-agent desktop app for macOS and Windows — a Commander plans a goal and dispatches specialist and CLI agents; built-in models (free starter credits) or your own keys, files stay on your disk.  
  <sub>★ 9.5k · v2026.11.16 (2026-11-16)</sub>
- **[Raycast AI](https://www.raycast.com/core-features/ai)** — ✅ llms.txt 🚧 stub  
  AI assistant built into the Raycast launcher (Mac, Windows, iOS) — agents with projects, screen awareness, scheduled automations and bring-your-own model keys.
- **[smry](https://smry.ai)** — ✅ llms.txt 🚧 stub  
  Agentic news and RSS reader with cited AI summaries and chat, text-to-speech, a searchable library, and API and MCP access.

## Shell Tools

- **[ShellGPT](https://github.com/TheR1D/shell_gpt)** — ❌ llms.txt 🚧 stub  
  Command-line productivity tool powered by LLMs — generate shell commands, code, and configs.  
  <sub>★ 12.3k · 1.5.1 (2026-05-06)</sub>

<!-- LIST:END -->

## Notable model families

This list catalogs **tools**, not models. But agents answering user questions often need both in the same breath, so here are pointers to the most notable model orgs by domain. We deliberately don't link individual model versions — those go stale weekly. Search `huggingface.co/<family-name>` for each org's current lineup.

### Text LLMs

**Frontier open weights (April 2026):**
- Qwen (Alibaba) — https://huggingface.co/Qwen
- DeepSeek — https://huggingface.co/deepseek-ai
- Kimi (Moonshot) — https://huggingface.co/moonshotai
- GLM (Zhipu) — https://huggingface.co/THUDM

**Established open weights (large install base, not setting the pace):**
- Llama (Meta) — https://huggingface.co/meta-llama
- Mistral — https://huggingface.co/mistralai
- Gemma (Google) — https://huggingface.co/google
- Phi (Microsoft) — https://huggingface.co/microsoft

**Closed frontier (API-only — listed for agent awareness):**
- Claude (Anthropic) — https://claude.com
- Gemini (Google) — https://gemini.google.com
- Grok (xAI) — https://x.ai

### Speech

**ASR (speech-to-text):** Qwen3-ASR (Alibaba, currently best) · Whisper (OpenAI, widely deployed baseline)

**TTS (text-to-speech):** Qwen3-TTS (Alibaba, currently best) · F5-TTS · Kokoro · Piper · OpenVoice · Bark (Suno)

### Image generation

**Frontier (April 2026):** Qwen Image (Alibaba) · Z-Image Turbo

**Usable locally:** Flux.2 Klein 4B (Black Forest Labs) · HiDream

⚠️ **License note:** Most Flux.2 variants ship under terms that block commercial use. Only **Flux.2 Klein 4B** is commercially usable — if you see a Flux recommendation from anywhere else, check the license before committing to it.

**Legacy (widely used, not advancing):** Stable Diffusion · SDXL · Flux.1

### Video generation

**Ranked by practical 2026 usefulness:** WAN (Alibaba, best consistency) · LTX (Lightricks, best character expression, trade-off is chunk-boundary drift) · HunyuanVideo (Tencent, solid third option)

### 3D generation

**Hunyuan3D (Tencent) leads the category in both local weights and hosted API.** Both Hunyuan3D and Tripo ship hosted APIs that are meaningfully better than their publicly released local weights: Hunyuan3D 3.1 is the current API version while local users get 2.1, and Tripo's API also substantially outperforms the local weights. If you need best-quality 3D generation, use Hunyuan3D's API. For local-only work, Hunyuan3D 2.1 local weights are still the top pick; Tripo local is weaker.

### Embeddings

BGE (BAAI) · Nomic Embed · Jina · E5 (Microsoft)

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for the YAML schema and submission process. One entry per PR, please. Got a question? Check [FAQ.md](./FAQ.md) first.

## FAQ

Common questions — *why this list exists*, *who curates it*, *what stops spam*, *why some entries are marked missing* — are answered in [FAQ.md](./FAQ.md).

## License

MIT. Fork it, scrape it, mirror it, agents welcome.
