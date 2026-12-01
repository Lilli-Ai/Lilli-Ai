# AI Automation Engineer
### NeuralNomad | Travel Tech | Yerevan, Armenia

I build AI automation that runs in production: omnichannel lead pipelines, support assistants and multi-agent systems, self-hosted end to end. 10+ years in IT and operations.

---

## ⭐ Featured Projects

| Project | What it does | Stack |
|---------|--------------|-------|
| **[Omnichannel AI Lead Automation](https://github.com/Lilli-Ai/omnichannel-ai-presentation)**<br>[Presentation](https://lilli-ai.github.io/omnichannel-ai-presentation/) · [Demo site](https://travel.lilia.am/) | Answers clients across website chat, Telegram (text and voice) and email in Armenian, Russian and English, scores the lead HOT / WARM / COLD and hands it to a manager. Every AI answer passes a validator; fallbacks were tested by breaking the primary service. **1.8 s** median reply (text), **3.7 s** (voice), **100%** complete leads, **0** duplicates, **8/8** key scenarios. | Chatwoot, n8n, Groq, OpenRouter, ElevenLabs Scribe, Whisper, PostgreSQL, NocoDB, Telegram Bot API, Docker, UptimeRobot |
| **[Self-Hosted AI Automation Lab](https://github.com/Lilli-Ai/vps-automation-lab)**<br>[Live status page](https://stats.uptimerobot.com/lEI3HjdPhI) | Production server that runs my projects 24/7: **10** Docker containers, only ports 22/80/443 open, key-only SSH, fail2ban. Found and fixed **3** real security issues (Docker bypassing ufw, SSH password login re-enabled by cloud-init, nginx2root). Reboot-tested, monitored, databases backed up. | Ubuntu 24.04, Docker, Nginx, Let's Encrypt, PostgreSQL 16 (pgvector), UFW, fail2ban, UptimeRobot, Ollama |
| **Chatwoot Support Automation**<br>*in production at work, private code* | Support platform for a hosting provider, in production for almost a year: LLM assistant, knowledge-base search via embeddings, request routing and automatic WHMCS ticket creation. Night shift reduced from **3 agents to 1**. | Chatwoot, Docker, PostgreSQL, Redis, Flask, Embeddings, Telegram, WHMCS, LLM |
| **[Business Decision Lab](https://github.com/Lilli-Ai/business-decision-lab)**<br>*code on request* | Multi-agent assistant that decides whether a local business idea is worth pursuing: Planner, Researcher, Analyst and Skeptic agents plus a human review step. Separates sourced facts from assumptions, runs financial scenarios with exact decimal math (the model never computes the numbers) and returns GO / PIVOT / KILL / INSUFFICIENT EVIDENCE. **525** automated tests. | Python, FastAPI, Pydantic, LangGraph, Claude API, Tavily, Next.js, TypeScript, SSE, pytest |
| **[Startup Idea Validator](https://github.com/Lilli-Ai/startup-idea-validator)**<br>*code on request* | Agentic RAG that checks a startup idea against **6,232** Y Combinator companies and the live web. Dense retrieval in Qdrant, then cross-encoder reranking to separate direct competitors from noise; every competitor name is checked against the retrieved sources. Runs on a local LLM (Qwen 2.5 3B via Ollama) on a CPU-only VPS, no paid LLM APIs. | LangGraph, LlamaIndex, Qdrant, FastEmbed, Ollama, Tavily, Langfuse, Gradio |
| **[GitHub MCP Server](https://github.com/Lilli-Ai/github-mcp-server)** | MCP server built from scratch with direct HTTP calls: **4** tools to list repos, read issues and create issues, so an AI assistant can work with GitHub. | Python, MCP SDK, httpx, GitHub REST API |
| **LangGraph Agents**<br>[Receipt Splitter](https://github.com/Lilli-Ai/langgraph-receipt-splitter) · [Business Card Agent](https://github.com/Lilli-Ai/langgraph-business-card-agent) · [Tour Price Agent](https://github.com/Lilli-Ai/langgraph-tour-price-agent) | ReAct agents with tool calling: receipt image → bill split with tip; business card image → contact saved to CSV, with field-level evaluation; tour price in AMD at today's exchange rate. | LangGraph, LangChain, Gemini (multimodal) |
| **[Travel Insights Assistant](https://github.com/Lilli-Ai/traveltech-ai-insights)**<br>[Dashboard](https://huggingface.co/spaces/liliaavagyan/TravelTech-AI-Insights) · [Case study](https://ai-insights-travel.netlify.app/) | Pipeline that collects travel tech AI news: SerpApi search → Firecrawl scraping → Airtable → Gradio dashboard, plus a Typebot chat assistant on Llama 3.3 70B. | n8n, SerpApi, Firecrawl, Airtable, Gradio, Typebot, Groq |

<details>
<summary><b>📂 More projects</b> (click to expand)</summary>

### 🤖 AI Automation & Agents

| Project | Description | Stack |
|---------|-------------|-------|
| [AI English Tutor](https://github.com/Lilli-Ai/ai-english-tutor) | Self-hosted bilingual (RU/EN) English tutor with voice in and voice out | Open WebUI, Whisper, Groq, Kokoro TTS, Docker |
| [Weather MCP Server](https://github.com/Lilli-Ai/weather-mcp-server) | First MCP server: real-time weather as an agent tool | Python, MCP SDK, httpx |
| [Research Intelligence Workspace](https://github.com/Lilli-Ai/research-intelligence-workspace) · [Live](https://lilia-ai.manus.space/workspace) | Evidence-first research workspace: source → claim → brief | React, TypeScript |
| Autonomous Job Search Agent · [Case study](https://agentic-job-search.netlify.app/) | Daily AI job pipeline across LinkedIn and Staff.am, started from Telegram | Manus AI, Make.com, Telegram, Google Sheets |
| AI Travel Automation Suite | Multi-agent Make.com pipeline for flight/hotel search | Make.com, Python, Selenium, ElevenLabs |
| Telegram AI Assistant | Lead capture bot with Google Sheets | Make.com, Telegram |
| Agentic Browser Scenario | Visa helper for travel operators | Comet Agentic Browser |

### 🧳 Travel Tech

| Project | Description | Stack |
|---------|-------------|-------|
| Terra-Flow | CRM dashboard for a travel agency, replacing scattered records | Next.js, Replit, Neon |
| [Syunik Magic Guide](https://github.com/Lilli-Ai/syunik-magic-guide) | Cinematic travel guide for Syunik | React, Framer Motion |
| [Wander Armenia Trails](https://github.com/Lilli-Ai/wander-armenia-trails) | Hiking trail catalog with maps | TypeScript, React, Leaflet |
| [Vayots Dzor Wine Tour](https://github.com/Lilli-Ai/vayots-dzor-wine-tour) | Armenian wine region landing page | React, Tailwind CSS |
| [Yerevan Secrets](https://github.com/Lilli-Ai/yerevan-secrets-app) | Hidden spots storytelling web app | Next.js, Shadcn UI |

### 🎨 Creative & Cultural

| Project | Description | Stack |
|---------|-------------|-------|
| [Armenian Music Box](https://github.com/Lilli-Ai/armenian-music-box) | Interactive Armenian instruments guide | Web Audio API, React |
| [Armenian Stone Alphabet](https://github.com/Lilli-Ai/Stone-Alphabet-Sounds) | Interactive alphabet with audio | TypeScript, 3D CSS |

### 🛠️ Other Tools

| Project | Description | Stack |
|---------|-------------|-------|
| LA Portfolio · [Case study](https://la-portfolio-slides.netlify.app/) | Full-stack portfolio with admin panel, email notifications and analytics | Next.js, Supabase, Resend |
| AI Resume Analyzer | Resume analysis with Gemini API | Python, FastAPI |
| [Budget Planner Buddy](https://github.com/Lilli-Ai/Budget-Planner-Buddy) | AI trip budget planner: auto allocation by category, per-day costs, charts, AI suggestions, Google Maps link | React, TypeScript, Recharts |
| YouTube Researcher Agent | Google Sheets agent with RapidAPI | Apps Script, RapidAPI |
| Lost & Found Hub | Lost items platform with AI chatbot | JavaScript, Botpress |

</details>

---

## 🛠️ Tech Stack

**Languages:** `Python` `TypeScript` `SQL` `Bash`

**AI & Agentic Systems:** `AI Agents` `RAG` `MCP` `LangChain` `LangGraph` `LlamaIndex` `Embeddings` `Reranking` `Prompt Engineering`

**Engineering Practices:** `Multi-agent systems` `Tool calling` `Human-in-the-loop` `LLM evaluation` `Guardrails` `Fallbacks` `Webhook security (HMAC)` `Voice AI`

**LLMs & AI APIs:** `Anthropic Claude` `OpenAI` `Gemini` `Groq` `OpenRouter` `Ollama` `ElevenLabs` `Whisper` `Kokoro TTS`

**Automation & Workflow:** `n8n` `Make.com` `Flowise` `Open WebUI` `Typebot` `Google Apps Script`

**Backend & Web:** `FastAPI` `Flask` `Pydantic` `Next.js` `React` `Tailwind CSS` `Gradio` `SSE`

**APIs & Integrations:** `Chatwoot` `Telegram Bot API` `GitHub REST API` `WHMCS` `Tavily` `SerpApi` `Firecrawl` `Selenium`

**Databases & Vector Stores:** `PostgreSQL` `pgvector` `Redis` `Qdrant` `Supabase` `Airtable` `NocoDB`

**Infrastructure & Security:** `Linux` `Docker` `Docker Compose` `Nginx` `Ubuntu VPS` `Let's Encrypt` `UFW` `fail2ban` `Git`

**Testing & Observability:** `pytest` `Postman` `Langfuse` `UptimeRobot`

---

## 📫 Connect
[![LinkedIn](https://img.shields.io/badge/LinkedIn-blue?logo=linkedin)](https://www.linkedin.com/in/lil-ai-travel)
[![Portfolio](https://img.shields.io/badge/Portfolio-black?logo=replit)](https://lilia-automation.manus.space/)
[![Case Studies](https://img.shields.io/badge/Case_Studies-black?logo=notion)](https://trusting-army-aa6.notion.site/Projects-Case-Studies-Lilia-Avagyan-388d83f1bfe18095a4f0c05fc0570e62)
[![Email](https://img.shields.io/badge/Email-red?logo=gmail&logoColor=white)](mailto:lilliaavagyan@gmail.com)
