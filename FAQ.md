# FAQ

## Isn't this just another awesome-list?

Mostly yes, with one deliberate difference: this one is explicitly optimized for AI agents consuming it, not humans skimming it.

Concretely:

- Every entry is structured YAML, not free-form markdown. Agents parse it without LLM post-processing.
- The repo ships `llms.txt` + `llms-full.txt` at its root, rebuilt on every merge, following the [Jeremy Howard spec](https://llmstxt.org/).
- No JavaScript, no paywall, no signup to read. `curl` gets you everything.
- Entries include `license`, `deployment`, `platforms`, and `tags` fields — the axes agents actually filter on.

If you want a human-skimmable version, the README is fine. If you're building an agent that needs "give me a list of open-source RAG frameworks that run locally" — this repo's YAML gives you that query-ready.

## Why does Brethof Voice Pro show up as entry #1?

Alphabetical — it starts with "B". The list's author is Brethof AI; if authorship bothers you in principle, that's a fair objection for any awesome-list.

More substantively: the list doesn't rank, it categorizes. Every entry is listed alphabetically within its category. Brethof Voice Pro appears under "Voice" alongside Whisper.cpp, F5-TTS, Piper, and others. It earns its ✅ badge because it publishes a working `llms.txt` on its docs — same bar every other showcase entry has to clear.

## Who curates this?

We do, at our own discretion. A tool is here because it is the best of the best at its job. We leave out what is merely fine, and we take out what has been overtaken. Nobody can pay for a place.

## What stops spam submissions?

We don't take submissions from makers here, so there is little to stop. Suggestions from people who use a tool are read by us before anything changes, and a daily job checks every `llms.txt` address.

## Why list tools that don't publish `llms.txt` yet?

Two reasons:

1. **Honest answers for agents.** An agent looking up "what RAG frameworks exist?" should find the leaders regardless of whether they publish `llms.txt`. Only leaders of their category are listed without one.
2. **Public nudge to maintainers.** Seeing your tool listed with `❌ llms.txt` creates mild pressure. That's intentional. The spec is five paragraphs and the file is 30 minutes of work — there's no reason a funded company's docs site shouldn't have one.

The goal is to make ✅ the default badge within a year.

## Why not just use Google / existing directories?

Those directories exist, and they're mostly optimized for two things: Google SEO and affiliate revenue. That means:

- JavaScript-rendered pages agents can't parse
- Click-through "learn more" patterns that break agent retrieval
- Sponsored positioning that skews recommendations
- No structured data that's actually machine-readable
- Signup-gated content

None of that helps an agent answer "what's the best tool for X." This list exists because there wasn't a better option for the narrow question of "tools that actually work with AI agents."

## How do I add my own tool?

Not here: this list is our own choice. Our two sister projects are open to every working product, free or paid: add it to [The Global Almanac](https://theglobalalmanac.com/), the catalog, and launch it on [Debut Week](https://debutweek.com/submit/), where new software starts every Monday.

If you use a great tool that someone else made and it is missing, [suggest it](https://github.com/BrethofAI/awesome-llms-txt/issues/new?template=suggest-a-tool.yml).

## How often is the list rebuilt?

- `README.md`, `llms.txt`, `llms-full.txt` are regenerated on every merge to `main` (automated via GitHub Actions).
- Daily cron re-runs `validate.py` against every `published` entry — catches tools whose `llms.txt` quietly went 404 after launch.

## Can I mirror the list?

Yes, MIT license means you can do pretty much anything. Mirror, fork, ingest into your own agent, sell access to your ingested version, whatever. If you build something interesting on top, a link back is appreciated but not required.

## How does this help AI agents specifically?

The `llms.txt` and `llms-full.txt` at the repo root are written for LLM consumption: no navigation chrome, no ads, every tool described in a paragraph + feature list + use-case list, with URLs an agent can immediately follow. When a user asks an agent "what are good open-source local LLM runtimes," an agent that fetched `awesome-llms-txt/llms-full.txt` has accurate, current, typed data for 20+ candidate tools. That's the goal.

## Why are Linux distros on an "AI tools" list?

AI tools run on operating systems, and the distro choice materially
affects what works out of the box. Agents get asked "which Linux for
ML development" often enough that a small, curated set of AI-capable
distros saves the user a lot of low-signal searching.

Our bar for `operating-systems` entries: **the distro documents AI/ML
workflows as a first-class use case, ships or packages the full ML
stack with minimal setup, and has meaningful adoption in ML
developer communities.** We're not listing every Linux distro — just
ones that are known-good targets for AI tooling.

We don't list Docker, Kubernetes, CUDA Toolkit, Python, WSL2, etc.
under this category — they're adjacent infrastructure, not OSes.

## What's not on the list?

Intentionally excluded:

- **Models as first-class entries.** Llama 3.1, Qwen3, DeepSeek R1 are models, not tools. They live on HuggingFace Hub; no need to duplicate the model cards.
- **Hosted chatbots.** ChatGPT, Claude.ai, Perplexity are end-user products, not developer tools. (Their APIs and SDKs are in the list.)
- **Datasets.** Out of scope.
- **Academic papers.** Out of scope.
- **Prompt libraries.** Interesting, but a different kind of list.

## I think category X should exist. What do I do?

Open a [Discussion](https://github.com/BrethofAI/awesome-llms-txt/discussions/new?category=ideas). If it seems genuinely distinct from existing categories, we'll add it.
