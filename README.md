# Updated LangChain

A hands-on learning repository for exploring **LangChain v1**, chat-model integrations, and tool-using agents in Python. The repository currently contains an introductory Jupyter notebook with examples for connecting LangChain to hosted model providers and invoking an agent.

> **Status:** Learning in progress. Examples are experimental and are being added as I work through LangChain concepts.

## What this repository covers

The current notebook, `updatedlangchain/1-langchainintro.ipynb`, explores:

- **LangChain v1 fundamentals** — initializing chat models and invoking them.
- **Agents and tools** — creating an agent with `create_agent()`, registering a Python tool, and invoking it with a user message.
- **Model-provider integrations**:
  - OpenAI through `ChatOpenAI` / `init_chat_model`
  - Google Gemini through `langchain-google-genai`
  - Groq through `ChatGroq`
- **Model invocation** — sending prompts with `invoke()` and inspecting response content.
- **Provider differences** — using LangChain integrations to work with different model providers through a consistent application interface.

The weather tool in the introductory agent example returns hard-coded sample data. It is intended to demonstrate tool calling, not to provide live weather information.

## Repository structure

```text
Updated-Langchain/
├── updatedlangchain/
│   └── 1-langchainintro.ipynb   # Introductory notebook and integration examples
├── src/
│   └── updatelangchain/         # Python package scaffold
├── main.py                      # Project entry point scaffold
├── pyproject.toml                # Project metadata and dependencies
├── Requirements.txt              # Pip-compatible dependency list
├── uv.lock                       # Locked dependency versions
└── README.md
```

## Prerequisites

- Python **3.14 or later** (as declared in `pyproject.toml`)
- [uv](https://docs.astral.sh/uv/) for environment and dependency management
- Jupyter support (included through the project's `ipykernel` dependency)
- API keys for the hosted providers you want to test

## Setup

Clone the repository and enter the project directory:

```powershell
git clone https://github.com/milli19leo/Updated-Langchain.git
cd Updated-Langchain
```

Create the virtual environment and install the dependencies declared in the project:

```powershell
uv sync
```

Activate the environment in PowerShell if you want to run commands directly inside it:

```powershell
.venv\\Scripts\\Activate.ps1
```

Open the notebook:

```powershell
uv run jupyter lab
```

If JupyterLab is not installed in your environment, you can open the notebook using VS Code or another Jupyter-compatible editor.

## Configure API keys

Create a `.env` file in the project root. Add only the keys for the providers you intend to use:

```dotenv
OPENAI_API_KEY=your_openai_api_key
GOOGLE_API_KEY=your_google_ai_studio_api_key
GROQ_API_KEY=your_groq_api_key
```

The notebook uses `python-dotenv` to load environment variables:

```python
from dotenv import load_dotenv

load_dotenv()
```

Do not commit your `.env` file or paste API keys into notebook cells. The repository's `.gitignore` excludes environment files.

### Provider notes

| Provider | LangChain integration | Notes |
|---|---|---|
| OpenAI | `langchain-openai` | API usage is billed separately from a ChatGPT subscription. |
| Google Gemini | `langchain-google-genai` | Model availability and free-tier quotas depend on the Google AI account and can change. |
| Groq | `langchain-groq` | Offers a developer tier with model-specific rate limits. |

A free tier is not unlimited. Check each provider's current model catalogue, rate limits, and billing terms before selecting a model.

## Example: invoke a model with Groq

The notebook includes a Groq integration using `ChatGroq`. The following is a minimal example:

```python
from dotenv import load_dotenv
from langchain_groq import ChatGroq

load_dotenv()

model = ChatGroq(
    model="openai/gpt-oss-20b",
    temperature=0,
)

response = model.invoke("Explain what LangChain is in two sentences.")
print(response.content)
```

The model ID above is an example; confirm that it is currently available to your Groq account and eligible for your usage tier.

## Learning roadmap

This repository will grow incrementally as I work through:

1. Chat models and provider configuration
2. Prompt templates and structured outputs
3. LangChain Expression Language (LCEL)
4. Tools and agent workflows
5. Retrieval-Augmented Generation (RAG)
6. Evaluation, tracing, and deployment considerations

## Notes

- The notebook is a learning record, not a production-ready application.
- Hosted model calls require a valid provider API key and may be subject to billing, quotas, and rate limits.
- Model names and provider APIs change over time; use the provider's current documentation when an example stops working.

## References

- [LangChain documentation](https://docs.langchain.com/)
- [LangChain Python packages](https://python.langchain.com/)
- [Google AI Studio](https://aistudio.google.com/)
- [Groq Console](https://console.groq.com/)
- [OpenAI API platform](https://platform.openai.com/)

---

Built while learning and experimenting with LangChain.
