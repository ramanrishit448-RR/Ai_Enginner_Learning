# AI Engineering — Day-by-Day Learning Log

A personal hands-on workspace where I am learning **AI Engineering** by writing code, experimenting with LLMs, and building small projects day by day.

---

## Why I Created This Folder

Instead of just watching tutorials or reading theory, I created this repository to:

- **Learn by building** — write real Python code every day to understand how LLMs work in practice.
- **Keep each day isolated and reproducible** — every day lives in its own `uv`-managed Python project (`pyproject.toml`, `uv.lock`, `.python-version`).
- **Track my progress** — document concepts, notes, and working scripts as I move from basic API calls to structured outputs, RAG, agents, and production AI systems.

---

## What's Inside

```text
.
├── .gitignore
├── README.md
└── week1/                  # Week 1: LLM Fundamentals & API Basics
    ├── day1/               # First LLM call & environment setup (hello_llm.py, Notes.md)
    ├── day2/               # System prompts & temperature experiments (sys_temp.py)
    ├── day3/               # Token counting & max_tokens (tokens.py)
    ├── day4/               # Structured JSON outputs with Pydantic (json_pydantic.py)
    └── day5/               # Resume parser & JD matcher (resume_parser.py, resumes/)
```

### Progress Log

#### Week 1 — LLM Fundamentals & API Mastery
| Day | Folder | What I Built & Practiced | Script |
|-----|--------|--------------------------|--------|
| Day 1 | `week1/day1` | Set up `uv`, `.env`, and made my first LLM call with Groq; wrote notes on `venv` & LLM basics | `hello_llm.py` |
| Day 2 | `week1/day2` | Experimented with `system` vs `user` roles and `temperature=0` | `sys_temp.py` |
| Day 3 | `week1/day3` | Tracked `prompt_tokens`, `completion_tokens`, `total_tokens`, `finish_reason`, and `max_tokens` | `tokens.py` |
| Day 4 | `week1/day4` | Enforced structured JSON responses and validated them with `pydantic` | `json_pydantic.py` |
| Day 5 | `week1/day5` | Built a PDF/DOCX resume parser and job-description matcher using `pypdf`, `python-docx`, and `pydantic` | `resume_parser.py` |

---

## Tech Stack I'm Using

- **Python 3.11+** managed with [`uv`](https://docs.astral.sh/uv/)
- **Groq API** (`groq` Python SDK — `llama-3.3-70b-versatile`, `openai/gpt-oss-120b`)
- **Pydantic** for structured output schemas and validation
- **pypdf** & **python-docx** for extracting text from resumes
- **python-dotenv** for managing API keys via `.env`

---

## How to Run Any Day's Code

1. Navigate to the day's directory (e.g., `week1/day1`):
   ```bash
   cd week1/day1
   ```

2. Add a `.env` file with a Groq API key:
   ```env
   GROQ_API_KEY=your_groq_api_key_here
   ```

3. Sync dependencies and run the script with `uv`:
   ```bash
   uv sync
   uv run python hello_llm.py
   ```
