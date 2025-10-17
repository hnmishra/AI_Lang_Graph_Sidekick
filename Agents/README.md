# README for AI Lang Graph Sidekick

## Project Overview

The AI Lang Graph Sidekick is a Python application designed to assist users with various language processing tasks. It leverages advanced algorithms and tools to provide a seamless experience for users looking to enhance their language-related projects.

# AI Lang Graph Sidekick

Short overview

- Sidekick orchestrates a StateGraph (langgraph) using an LLM + tools to iteratively solve user tasks.
- Core files:
  - `sidekick.py` — main Sidekick class, graph construction, worker + evaluator logic.
  - `sidekick_tools.py` — tools: Playwright browser toolkit, file tools, push notifications, web search, Wikipedia, Python REPL.
  - `app.py` — example runner/entrypoint.

Why Playwright tools matter

- Playwright enables automated, programmatic browser interactions (navigate pages, click, extract DOM content, run JS).
- The Playwright toolkit is exposed as tools to the assistant so the worker LLM can browse websites, scrape content, and interact with web apps reliably.
- Because Playwright runs a real browser context, it provides robust page rendering and script execution (important for modern JS-heavy sites) versus simple HTTP fetching.

Worker workflow (detailed)

1. Input state holds:
   - `messages` (conversation),
   - `success_criteria`,
   - `feedback_on_work` (optional),
   - flags: `success_criteria_met`, `user_input_needed`.
2. The worker constructs a SystemMessage including current date/time, success criteria, and prior feedback (if any).
3. The worker ensures a SystemMessage is present at top of the conversation and then invokes the LLM bound to tools: `worker_llm_with_tools.invoke(messages)`.
4. The assistant may:
   - produce a final answer (no tool calls) → routed to evaluator, or
   - call tools (tool call metadata present) → routed to the ToolNode for execution.
5. After ToolNode execution, the graph returns to the worker with tool results so the assistant can continue.

Evaluator workflow (detailed)

1. Triggered when the worker finishes without tool calls.
2. The evaluator receives the formatted conversation, the success criteria, and the assistant’s final response.
3. Uses a structured-output LLM (Pydantic model `EvaluatorOutput`) to return:
   - `feedback` (string),
   - `success_criteria_met` (bool),
   - `user_input_needed` (bool).
4. Routing after evaluation:
   - If `success_criteria_met` OR `user_input_needed` → end run.
   - Otherwise → loop back to worker; worker continues with evaluator feedback in `feedback_on_work`.

Tools included (examples)

- Playwright browser toolkit (navigation, scraping, DOM interaction)
- File management tools (read/write in sandbox)
- Push notifications (Pushover helper)
- Web search (Google Serper wrapper)
- Wikipedia tools
- Python REPL tool

Setup (Windows / PowerShell)

1. Create a `.env` with required keys (PUSHOVER_TOKEN, PUSHOVER_USER, SERPER/other API keys).
2. Install packages (recommended to generate pinned requirements; see below):
   - python -m pip install --user pipreqs
   - pipreqs "c:\Users\mishr\projects\AI_Lang_Graph_Sidekick\Agents-1" --force
   - pip install -r requirements.txt
3. Install Playwright browser binaries:
   - python -m pip install playwright
   - python -m playwright install

Quick run

- Ensure env vars set and dependencies installed.
- Start the example runner:
  - python app.py

Generating an accurate requirements.txt

- Recommended: run pipreqs in project root to detect imports and produce a pinned requirements.txt:
  - powershell:
    - python -m pip install --user pipreqs
    - pipreqs "c:\Users\mishr\projects\AI_Lang_Graph_Sidekick\Agents-1" --force

Troubleshooting

- Playwright errors: ensure browsers installed (`python -m playwright install`) and headless settings are appropriate for the environment.
- Tool auth failures: confirm API keys in `.env`.
- If Graph state persists unexpectedly: check MemorySaver usage and consistent thread_id when invoking the graph.

Contributing / extending

- To add a tool: add it to `sidekick_tools.py` (return it from `playwright_tools()` or `other_tools()`), then re-run `Sidekick.setup()`.
- To change evaluation behavior: modify `EvaluatorOutput` or the evaluator prompt in `sidekick.py`.

## 🌐 Why Playwright Tools Matter

Playwright provides **automated, programmatic browser interactions**, letting the agent:

- Navigate and scrape real websites
- Click elements and execute JavaScript
- Extract structured data from modern, JS-heavy pages

Because Playwright runs in a **real browser context**, it enables **accurate rendering and script execution** — far more robust than basic HTTP requests.

### Core Highlights

- ⚙️ **StateGraph orchestration** using LangGraph
- 🧠 **LLM + Tools** integration for iterative reasoning
- 🧰 **Playwright Toolkit** for browser automation and web interaction
- 💾 **Memory persistence** via checkpointers for contextual continuity

### 🧭 **High-Level Flow**

```plaintext
 ┌──────────────────────────────────────────────┐
 │                 User Input                   │
 └──────────────────────────────────────────────┘
                        │
                        ▼
              ┌────────────────────┐
              │       Worker        │
              │  (LLM + Tool Calls) │
              └────────────────────┘
                        │
            ┌───────────┴────────────┐
            │                        │
            ▼                        ▼
   ┌───────────────────┐     ┌────────────────────┐
   │    Tool Node(s)   │     │     Evaluator      │
   │ (Playwright, RAG, │     │ (Checks criteria,  │
   │  PythonREPL, etc.)│     │ gives feedback)    │
   └───────────────────┘     └────────────────────┘
            │                        │
            └────────────┬───────────┘
                         ▼
               ┌────────────────────┐
               │    Memory Saver     │
               │ (Persistent State)  │
               └────────────────────┘
                         │
                         ▼
               ┌────────────────────┐
               │     Final Output    │
               └────────────────────┘
```
