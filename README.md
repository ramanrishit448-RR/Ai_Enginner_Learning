# 🚀 Padho with Pratyush — AI Engineer Course

<div align="center">

![AI Engineer](https://img.shields.io/badge/Course-AI%20Engineer-blueviolet?style=for-the-badge&logo=openai)
![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Status](https://img.shields.io/badge/Status-Active%20Learning-brightgreen?style=for-the-badge)
![Free](https://img.shields.io/badge/Cost-100%25%20Free-orange?style=for-the-badge)
![Weeks](https://img.shields.io/badge/Duration-8%2B%20Weeks-red?style=for-the-badge)

**A free 8-week journey to become an AI Engineer — built from 500+ real job descriptions.**

*No maths. No academic detours. Just the real stack companies are hiring for in 2026.*

</div>

---

## 📖 About This Repository

This is my **personal learning repository** for the *"Padho with Pratyush — AI Engineer Course"*, a free YouTube series designed to land you an AI Engineer role in 2026. Every week I'm building real, shippable projects, taking detailed notes, and pushing my work here.

> **Course Goal:** Move from zero AI Engineering experience → job-ready AI Engineer with a portfolio of production-quality projects, interview-ready answers, and a deployed AI product.

---

## 🎯 Who This Course Is For

| Profile | Relevance |
|---------|-----------|
| 🎓 B.Tech final-year students | Targeting AI / GenAI / LLM Engineer roles in placements |
| 💼 Working SDEs (0-4 years) | Switching from a software role to an AI Engineer role |
| 🏢 Service company engineers | Becoming the "AI person" on their team (TCS, Infosys, Wipro, etc.) |
| 🌐 Tier 2/3 college students | Building real portfolios over relying on degrees |

**Prerequisites:** Python basics, Git & CLI comfort, 5-7 hours/week commitment.
**Not required:** Linear algebra, calculus, statistics, PyTorch, GPUs.

---

## 🗺️ Course Roadmap

```
Week 1  → LLM Fundamentals + API Mastery
Week 2  → Prompt Engineering for Production
Week 3  → RAG Foundations (The Money Module)
Week 4  → Advanced RAG + Evaluation
Week 5  → Agents + Tool Use
Week 6  → Multi-Agent + MCP (The Frontier Module)
Week 7  → Observability + Guardrails + Security
Week 8  → Deployment + Fine-Tuning + Capstone Ship
──────────────────────────────────────────────────
Bonus 9  → Interview Preparation
Bonus 10 → Resume, Portfolio & Mock Interviews
```

---

## 📁 Repository Structure

```
padho_with_pratyush_Ai_Enginner/
│
├── 📄 README.md              ← You are here
├── 📄 Syllabus.md            ← Full 8-week course syllabus
├── 📄 .gitignore             ← Project-level ignore rules
│
└── 📂 week1/                 ← Week 1: LLM Fundamentals + API Mastery
    ├── 📂 day1/              ← Day 1: Your First LLM Call
    │   ├── hello_llm.py      ← First Groq API call script
    │   ├── Notes.md          ← Detailed notes on venv, tokens, API calls
    │   ├── README.md         ← Day-level quick reference
    │   ├── pyproject.toml    ← uv project config
    │   └── uv.lock           ← Dependency lockfile
    │
    └── 📂 day2/              ← Day 2: System Prompts & Temperature
        ├── sys_temp.py       ← System role + temperature exploration
        ├── README.md         ← Day-level quick reference
        ├── pyproject.toml    ← uv project config
        └── uv.lock           ← Dependency lockfile
```

> 📌 **More weeks and days will be added as the course progresses!**

---

## 📚 Weekly Progress

### ✅ Week 1 — LLM Fundamentals + API Mastery

**Objective:** Call any major LLM API, handle streaming, structured output, errors, and retries.

**Interview questions this week prepares for:**
- *"What is temperature?"*
- *"What is a token?"*
- *"Explain context window"*
- *"OpenAI vs Anthropic vs Gemini — when to pick what?"*
- *"How do you handle rate limits?"*

| Day | Topic | File(s) | Status |
|-----|-------|---------|--------|
| Day 1 | First LLM Call (Groq API) | [`hello_llm.py`](./week1/day1/hello_llm.py) | ✅ Done |
| Day 2 | System Prompts & Temperature | [`sys_temp.py`](./week1/day2/sys_temp.py) | ✅ Done |
| Day 3 | Streaming, Async & Retry Logic | — | 🔄 Coming Soon |
| Day 4 | Structured Output with Pydantic | — | 🔄 Coming Soon |
| Day 5 | Model Selection & Cost Math | — | 🔄 Coming Soon |

**Week 1 Capstone:** Multi-provider chatbot with streaming, structured output, and error handling.

**Resume Line Unlocked:**
> *"Built a multi-provider LLM abstraction layer supporting streaming, structured output (Pydantic), and automatic failover across OpenAI, Anthropic, and Groq."*

---

### ⏳ Week 2 — Prompt Engineering for Production

**Objective:** Write prompts that survive production.

**Topics:** Production prompt anatomy, few-shot & chain-of-thought, prompt chaining, failure modes & defensive prompting.

**Capstone:** Production extraction pipeline pulling structured data from PDFs/emails with 90%+ reliability.

---

### ⏳ Week 3 — RAG Foundations (The Money Module)

**Objective:** Build a real RAG system from scratch.

> 💡 RAG is asked in **90%+ of AI Engineer interviews** — this is the most critical module.

**Topics:** What RAG is, embeddings, vector databases (ChromaDB, Qdrant, Pinecone), chunking strategies, end-to-end RAG build.

**Capstone:** Document Q&A bot (v1) — upload any PDF and get cited answers via Streamlit UI.

---

### ⏳ Week 4 — Advanced RAG + Evaluation

**Topics:** Hybrid search (BM25 + semantic), reranking (cross-encoders), contextual retrieval, RAGAS evaluation.

**Capstone:** Document Q&A bot (v2) with quantified performance improvements + evaluation report.

---

### ⏳ Week 5 — Agents + Tool Use

**Topics:** Function calling, the ReAct pattern, LangGraph, agent memory & state.

**Capstone:** Autonomous research agent using LangGraph with multi-step planning and citation tracking.

---

### ⏳ Week 6 — Multi-Agent + MCP (The Frontier Module)

**Topics:** Multi-agent patterns (supervisor, swarm), Model Context Protocol (MCP), building MCP servers.

> 🔥 MCP appeared in **17% of agentic JDs** in April 2026 — fastest rising skill.

**Capstone:** Multi-agent workflow with custom MCP server integration.

---

### ⏳ Week 7 — Observability + Guardrails + Security

**Topics:** LangSmith/Langfuse tracing, LLM-as-judge evals, OWASP LLM Top 10, cost & latency optimization.

**Capstone:** Production-ready agent with full tracing, continuous evaluation, and guardrails.

---

### ⏳ Week 8 — Deployment + Fine-Tuning + Capstone Ship

**Topics:** FastAPI backend, Docker + deployment (Render/HF Spaces), LoRA fine-tuning intro.

**Capstone:** Fully deployed AI product with a live URL — the resume centerpiece.

---

## 🛠️ Tech Stack Used

| Category | Tool | Purpose |
|----------|------|---------|
| **LLM API (Free)** | [Groq](https://groq.com) | Free tier, blazing fast — Llama 3.3 & others |
| **LLM API (Optional)** | OpenAI / Anthropic | Frontier model experience |
| **Local LLMs** | [Ollama](https://ollama.ai) | Run Llama, Mistral, Qwen locally |
| **Models Hub** | [HuggingFace](https://huggingface.co) | Open-source models & free inference |
| **Embeddings** | BGE / Nomic (local) | Free, no API cost |
| **Vector DB (Learning)** | ChromaDB | In-process, zero setup |
| **Vector DB (Production)** | Qdrant | Free tier, hosted or local Docker |
| **Framework** | LangChain + LangGraph | Most-hired framework (34% of JDs) |
| **Observability** | Langfuse / LangSmith | Tracing & evaluation |
| **Evaluation** | RAGAS, DeepEval | Open-source eval frameworks |
| **Deployment** | HF Spaces / Render | Free tiers |
| **Frontend** | Streamlit / Gradio | Zero-frontend-code UI |
| **Fine-tuning** | Unsloth + Google Colab | Free GPU |
| **Package Manager** | [uv](https://docs.astral.sh/uv/) | Fast Python package management |

---

## ⚡ Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/padho_with_pratyush_Ai_Enginner.git
cd padho_with_pratyush_Ai_Enginner
```

### 2. Set Up Environment (using `uv`)

```bash
# Install uv (if not already installed)
pip install uv

# Navigate to a specific day's folder
cd week1/day1

# Create and activate virtual environment
uv venv --python 3.11
```

**Activate virtual environment:**

```bash
# Windows PowerShell
.\.venv\Scripts\Activate.ps1

# Windows CMD
.venv\Scripts\activate

# Linux / macOS
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
uv add groq python-dotenv
```

### 4. Configure API Keys

Create a `.env` file in the project folder:

```env
GROQ_API_KEY=your_groq_api_key_here
OPENAI_API_KEY=your_openai_api_key_here      # optional
ANTHROPIC_API_KEY=your_anthropic_api_key_here # optional
```

> ⚠️ **Never commit your `.env` file to GitHub!** It's already in `.gitignore`.

Get your **free** Groq API key at: [console.groq.com](https://console.groq.com)

### 5. Run the Code

```bash
# Week 1, Day 1 — Your first LLM call
python week1/day1/hello_llm.py

# Week 1, Day 2 — System prompts and temperature
python week1/day2/sys_temp.py
```

---

## 📝 Key Concepts Learned So Far

<details>
<summary><strong>Week 1, Day 1 — First LLM Call (click to expand)</strong></summary>

### Core Concepts

| Term | Definition |
|------|-----------|
| **API Key** | Secret credential to authenticate with the LLM service |
| **Model** | The specific LLM that processes the request (e.g., `llama-3.3-70b-versatile`) |
| **Token** | Smallest unit of text processed by an LLM (affects cost & context limits) |
| **Context Window** | Maximum tokens the model can process in one request |
| **Role** | Identifies who sent a message: `system`, `user`, or `assistant` |
| **Temperature** | Controls randomness: `0` = deterministic, `2` = very random (default: 1) |

### Message Roles

```python
# System — sets AI's behavior/personality
{"role": "system", "content": "You are a helpful ML tutor."}

# User — the human's input/question
{"role": "user", "content": "What is supervised learning?"}

# Assistant — previous AI responses (for conversation history)
{"role": "assistant", "content": "Supervised learning is..."}
```

### Basic LLM Call Pattern

```python
import os
from dotenv import load_dotenv
from groq import Groq

load_dotenv()
client = Groq(api_key=os.getenv("GROQ_API_KEY"))

response = client.chat.completions.create(
    model="llama-3.3-70b-versatile",
    messages=[{"role": "user", "content": "What is Machine Learning?"}]
)

answer = response.choices[0].message.content
print(answer)
```

</details>

<details>
<summary><strong>Week 1, Day 2 — System Prompts & Temperature (click to expand)</strong></summary>

### System Prompts

A **system prompt** defines the AI's persona, rules, and output format before the user speaks.

```python
message_system = {
    "role": "system",
    "content": "You are a brand manager. Suggest one-word company names only."
}
message_user = {"role": "user", "content": "Suggest a name for my clothing company"}

response = client.chat.completions.create(
    model="llama-3.3-70b-versatile",
    messages=[message_system, message_user],
    temperature=0  # Deterministic output
)
```

### Temperature Values

| Value | Behavior | Use Case |
|-------|----------|----------|
| `0` | Fully deterministic | Structured extraction, data parsing |
| `0.3–0.7` | Balanced creativity | General chat, Q&A |
| `1.0` | Default (moderately creative) | Most use cases |
| `1.5–2.0` | Very creative / unpredictable | Brainstorming, creative writing |

</details>

---

## 🏆 Capstone Projects (End Goal)

By Week 8, I'll have shipped **three** full projects:

### 📄 Capstone A — Production RAG System
> *"AI Research Assistant for Your PDFs"* — Upload any PDF library, ask cross-document questions, get cited answers with confidence scores. Full evaluation report published.

### 🤖 Capstone B — Autonomous Multi-Agent Workflow
> *"LinkedIn Content Agent"* — Takes a topic, researches with a web search agent, drafts with a writer agent, critiques with an editor agent, outputs 3 post variants. LangGraph + MCP.

### 🌐 Capstone C — Full-Stack AI Product
> *"Interview Prep Coach"* — User pastes a JD, gets tailored practice questions, records voice answers, gets AI feedback. FastAPI + React + streaming + evaluation.

---

## 🎙️ Interview Prep Tracker

Interview questions I can now answer confidently:

- [x] What is an LLM API call?
- [x] What is a token and why does it matter?
- [x] What is a context window?
- [x] What is the `system` role in a prompt?
- [x] What is temperature in LLMs?
- [x] Why do we use environment variables for API keys?
- [ ] How do you handle rate limits? *(Week 1 — coming soon)*
- [ ] How do you get reliable structured output from an LLM? *(Week 1 — coming soon)*
- [ ] Explain RAG *(Week 3)*
- [ ] What is an embedding? *(Week 3)*
- [ ] When RAG vs fine-tuning? *(Week 8)*

---

## 💡 What This Course Deliberately Skips

> Knowing what NOT to learn is as important as knowing what to learn.

- ❌ Transformer architecture math & attention mechanism
- ❌ Backpropagation, gradient descent, loss functions
- ❌ Training foundation models from scratch
- ❌ RLHF / DPO theory
- ❌ Distributed training
- ❌ CNNs, RNNs, classical deep learning
- ❌ Python/Git basics (prerequisites — learn these first)

---

## 📌 Resources & Links

| Resource | Link |
|----------|------|
| 🎥 YouTube Channel | [Padho with Pratyush](https://www.youtube.com/@PadhowithPratyush) |
| 🔑 Free Groq API Key | [console.groq.com](https://console.groq.com) |
| 🦙 Ollama (Local LLMs) | [ollama.ai](https://ollama.ai) |
| 🤗 HuggingFace | [huggingface.co](https://huggingface.co) |
| 📦 uv Package Manager | [docs.astral.sh/uv](https://docs.astral.sh/uv/) |
| 🗄️ ChromaDB | [trychroma.com](https://trychroma.com) |
| 🗄️ Qdrant | [qdrant.tech](https://qdrant.tech) |
| 📊 RAGAS | [ragas.io](https://ragas.io) |
| 🚀 Langfuse | [langfuse.com](https://langfuse.com) |

---

## 📈 My Learning Stats

| Metric | Value |
|--------|-------|
| 📅 Started | October 2026 |
| ✅ Weeks Completed | 1 / 10 |
| 📂 Days Covered | 2 / ~44 |
| 🐍 Python Files Written | 2 |
| 📝 Notes Pages | ~616 lines |

---

## 🤝 Contributing / Following Along?

This is a **personal learning repo**, but if you're also following the course:

1. ⭐ **Star this repo** to follow progress
2. 🍴 **Fork it** and build your own version
3. 💬 **Open an issue** if you spot a mistake in my notes
4. 🔗 **Share your repo** — let's learn together!

---

## 📜 License

This repository contains my personal notes and code written while following the *"Padho with Pratyush"* YouTube course. Course curriculum credit goes to **Pratyush** / Padho with Pratyush. My implementations and notes are open for learning purposes.

---

<div align="center">

**Built with 💜 by Raman Rishit**

*Following: [Padho with Pratyush — AI Engineer Course](https://www.youtube.com/@PadhowithPratyush)*

</div>
