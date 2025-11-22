# LangSmith Examples & Utilities

![LangSmith](https://img.shields.io/badge/Lang%20Smith-Project-blue)
![LangGraph](https://img.shields.io/badge/Lang-Graph-green)
![LangChain](https://img.shields.io/badge/Lang-Chain-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

This repository contains example scripts and small utilities that demonstrate building LLM-powered apps and instrumenting them with tracing, evaluation, and retrieval techniques. The examples use the LangChain ecosystem, Google generative models (via `langchain_google_genai`), LangGraph, and LangSmith tracing where applicable.

**Quick summary:**

- **Purpose:** Demonstrate simple LLM calls, sequential chains, RAG (PDF-based), ReAct agents, and LangGraph workflows with tracing for observability and evaluation.
- **Languages / Tools:** Python, LangChain family packages, LangSmith (tracing), FAISS for vector indices, dot-env for local config.
- **Files:** Top-level example scripts are `1_simple_llm_call.py`, `2_sequential_chain.py`, `3_rag_v1.py` → `3_rag_v4.py`, `4_agent.py`, `5_langgraph.py`.

**Note:** These are example/demo scripts. They are intended for experimentation and learning and require valid API credentials for the LLM and any third-party services used by the examples.

**Table of contents**

- **Installation**
- **Configuration & Environment**
- **Run examples**
- **File-by-file details**
- **Troubleshooting**
- **Contributing & Next steps**
- **License & Credits**

**Installation**

- **Create a virtual environment (recommended):**
  - PowerShell:
    ```powershell
    python -m venv .venv; .\.venv\Scripts\Activate.ps1
    ```
- **Install dependencies:**
  - PowerShell:
    ```powershell
    pip install -r requirements.txt
    ```

**Configuration & Environment**

- **.env file:** Many scripts call `load_dotenv()` so you should create a `.env` file in the project root with secrets and config. Typical entries:
  - `LANGCHAIN_API_KEY=your_langchain_api_key_or_provider_key`
  - `OPENAI_API_KEY=...` (if using OpenAI in other tests)
  - `GOOGLE_API_KEY=...` or provider-specific keys as required by `langchain_google_genai` (follow that package's docs)
- **LangSmith / Tracing:** To enable LangChain/ LangSmith tracing for experiments, set these env vars (examples):
  - `LANGCHAIN_TRACING_V2=true`
  - `LANGCHAIN_API_KEY=<your_langsmith_api_key>`
  - `LANGCHAIN_PROJECT=<project_name>` (many scripts set `os.environ['LANGCHAIN_PROJECT']` as well)

**Run examples**

- Run each script from the repository root. Example (PowerShell):
  ```powershell
  python 1_simple_llm_call.py
  python 2_sequential_chain.py
  python 3_rag_v1.py
  python 3_rag_v2.py
  python 3_rag_v3.py
  python 3_rag_v4.py
  python 4_agent.py
  python 5_langgraph.py
  ```
- Many RAG examples expect a PDF called `islr.pdf` (as used in examples). Replace `PDF_PATH` in the script or put your PDF named `islr.pdf` in the project root.

**File-by-file details**

- `1_simple_llm_call.py`:

  - **Purpose:** Minimal example showing how to construct a one-shot prompt using `PromptTemplate`, invoke a Google generative model via `ChatGoogleGenerativeAI`, and parse a plain string response.
  - **How it runs:** Builds a small runnable chain (`prompt | model | parser`) and calls `chain.invoke({'question': '...'})`.
  - **Notes:** Replace model name if not available in your account. Uses `python-dotenv` so add environment keys as needed.

- `2_sequential_chain.py`:

  - **Purpose:** Demonstrates chaining multiple LLM calls in sequence: (1) generate a detailed report from a topic, (2) summarize the generated report into a 5-point summary.
  - **How it runs:** Two prompt templates and two different model instances (`gemini-2.0-flash`, `gemini-2.5-flash`) connected via parsers. The chain is invoked with a `config` dict that contains `run_name`, `tags`, and `metadata` for tracing.
  - **Notes:** Useful as a pattern for multi-step generation pipelines. Set `LANGCHAIN_PROJECT` to group runs.

- `3_rag_v1.py`:

  - **Purpose:** A basic RAG (Retrieval-Augmented Generation) demo using a PDF loader (`PyPDFLoader`), text splitting, FAISS vector store, Google embeddings, and a retrieval + LLM pipeline.
  - **How it runs:** Loads a PDF, splits into chunks, builds FAISS index (in memory), creates a retriever, and then prompts the LLM with retrieved context. Runs a simple CLI asking for a question.
  - **Inputs/Outputs:** Provide `islr.pdf` (or change `PDF_PATH`). Outputs the answer for the asked question.
  - **Notes:** This version does not include LangSmith tracing but is the minimal working RAG pipeline.

- `3_rag_v2.py`:

  - **Purpose:** Adds `langsmith.traceable` instrumentation for tracing steps (load, split, build_vectorstore). Traces are useful for observing pipeline stages and debugging.
  - **How it runs:** Traced helper functions are used to build the index. The chain is invoked with a `config` to name the run in LangSmith.
  - **Notes:** Make sure `LANGCHAIN_TRACING_V2` and `LANGCHAIN_API_KEY` are configured to capture traces.

- `3_rag_v3.py`:

  - **Purpose:** Demonstrates nesting traces — small helper spans (load/split/build) plus a traced parent `setup_pipeline` and a traced `pdf_rag_full_run` that performs the query under a single root trace.
  - **How it runs:** Similar to v2 but organizes traces to give a single top-level root span that contains child spans for setup and query.

- `3_rag_v4.py`:

  - **Purpose:** Adds index caching and deterministic cache keys. Computes a fingerprint for the input PDF and stores FAISS indices on disk under `.indices/<key>` to avoid re-embedding unchanged PDFs.
  - **How it runs:** Call the CLI, or use `setup_pipeline_and_query(...)`. Takes `force_rebuild` to rebuild index.
  - **Notes:** Useful for large PDFs — prevents repeated embedding calls. Also shows best practices for reproducible index keys.

- `4_agent.py`:

  - **Purpose:** Example of creating a ReAct-style agent (reasoning + action) with a custom tool and a web-search tool (`DuckDuckGoSearchRun`). Also demonstrates pulling an agent prompt from the LangChain Hub.
  - **How it runs:** The script registers a `get_weather_data` tool (which uses an external weather API in the example), builds a ReAct agent, wraps it in an `AgentExecutor`, and invokes it.
  - **Security note:** The example hard-codes a weatherstack API access key in the source — replace with your own key in `.env` or environment and avoid committing secrets.

- `5_langgraph.py`:

  - **Purpose:** Demonstrates LangGraph workflows by building a `StateGraph` that evaluates an essay across several dimensions (language, analysis, clarity) and aggregates results. Uses Pydantic structured outputs to enforce schema for evaluation responses.
  - **How it runs:** The script defines `EvaluationSchema`, tracer-wrapped evaluation functions, builds a graph with fan-out and join nodes, and runs the compiled workflow on a sample essay.
  - **Notes:** Good example of structured outputs (`with_structured_output`) and graph-based orchestration.

- `requirements.txt`:
  - **Purpose:** Lists the (pinned) Python dependencies for these examples. Use `pip install -r requirements.txt` to install.
  - **Notes:** Some libraries (FAISS, pypdf, langgraph, langsmith, langchain-google-genai) may have platform-specific binaries or additional setup steps. See their upstream docs if installation fails.

**Common adjustments for your environment**

- If you do not have access to the `langchain_google_genai` provider or specific `gemini-*` models, replace the LLM classes with a provider you have access to (for example, OpenAI models via `langchain-openai`) and update prompts accordingly.
- If FAISS installation fails on Windows, consider using `sqlite-vec` or another vector store for local testing, or install FAISS via conda-forge.

**Troubleshooting**

- **Missing API key errors:** Confirm `.env` or environment variables are set. Check `python -c "import os; print(os.getenv('LANGCHAIN_API_KEY'))"`.
- **FAISS import / binary errors:** Use conda or the platform-specific FAISS wheel or switch to an alternative vector store for local testing.
- **Slow embedding / repeated embedding:** Use `3_rag_v4.py` which demonstrates caching indices and fingerprinting PDFs to avoid redundant embeddings.
- **LangSmith traces not appearing:** Ensure `LANGCHAIN_TRACING_V2=true` is set and `LANGCHAIN_API_KEY` is a valid key for your LangSmith (or tracing) account. Also set `LANGCHAIN_PROJECT` for grouping traces.

**Security & privacy notes**

- Never commit `.env` files or API keys to source control. Use environment variables or a secrets manager for production systems.
- The sample `get_weather_data` shows calling an external API and returning raw JSON — sanitize and validate tool outputs before exposing them.

**Contributing & next steps**

- **Add examples:** Add more RAG sources (YouTube transcripts, websites), multi-modal examples, or interactive Streamlit apps.
- **Tests:** Add unit tests or integration tests that mock API calls to validate pipeline logic.
- **CI / Repro:** Add a GitHub Actions workflow showing how to run selected examples in CI with mocked keys.

**License & credits**

- This repository currently has no license file. Add a `LICENSE` (e.g., MIT) if you want to permit reuse.
- Credits: Examples build on patterns from the LangChain / LangGraph / LangSmith ecosystems. Consult upstream docs for provider-specific configuration.

If you want, I can:

- Run one of the example scripts here to verify runtime (I can run a smoke test if you give permission and provide API keys),
- Commit this README for you, or
- Add a sample `.env.example` and a small contributing checklist.

---

