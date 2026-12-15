# DSPy: What Matters

Hands-on examples for learning how to build language-model applications with [DSPy](https://dspy.ai/). This repository focuses on prompt programming, signatures, modules, structured outputs, Chain of Thought, ReAct agents, and tools.

## Topics covered

- DSPy signatures and Pydantic models
- `Predict`, `ChainOfThought`, `ReAct`, and custom modules
- Local language models through Ollama
- Structured and typed model outputs
- Web search with Tavily
- LM configuration, caching, and switching between models
- Saving and loading DSPy programs

## Repository contents

| File | Description |
| --- | --- |
| [`01_intro.ipynb`](./01_intro.ipynb) | A guided introduction to DSPy primitives, signatures, modules, model configuration, Chain of Thought, and ReAct. |
| [`pyproject.toml`](./pyproject.toml) | Python and dependency configuration managed with uv. |
| Images | Diagrams used by the notebooks to illustrate DSPy workflows and modules. |

## Requirements

- Python 3.13 or newer
- [uv](https://docs.astral.sh/uv/)
- An Ollama server for local-model examples
- API keys for providers or tools used in specific examples

## Installation

Clone the repository and install the project dependencies:

```bash
uv sync
```

Activate the virtual environment if needed:

```bash
source .venv/bin/activate
```

## Environment variables

Create a `.env` file in the project root:

```dotenv
# Ollama model names
QWEN_MODEL=qwen2.5
ORNITH_MODEL=llama3.2

# External tools and providers used by the notebooks
TAVILY_API_KEY=your-tavily-api-key
OPENAI_API_KEY=your-openai-api-key
ANTHROPIC_API_KEY=your-anthropic-api-key
GEMINI_API_KEY=your-gemini-api-key
```

The `.env` file is ignored by Git. Replace the example model names with models available in your Ollama installation.

List local Ollama models:

```bash
ollama list
```

## Running the examples

Start Jupyter:

```bash
uv run jupyter notebook
```

Open `01_intro.ipynb` for the main DSPy walkthrough. Run the cells sequentially and start Ollama before executing any notebook cells that call a local model:

```bash
ollama serve
```

Run the setup script with:

```bash
uv run main.py
```

`main.py` loads environment variables and creates an Ollama LM named by `QWEN_MODEL`.

`Lesson_2.ipynb` demonstrates OpenAI usage and includes helper imports used by the original lesson environment. Those helper files may not be part of this repository, so use the notebook cells as reference or provide an equivalent `OPENAI_API_KEY` in `.env`.

## Core example

DSPy separates the task interface from the prompting strategy:

```python
import dspy

lm = dspy.LM("ollama_chat/qwen2.5")
dspy.configure(lm=lm)

classifier = dspy.ChainOfThought("text: str -> sentiment: str")
result = classifier(text="That was phenomenal!")

print(result.sentiment)
print(result.reasoning)
```

For a tool-using agent, add a normal Python function as a DSPy tool:

```python
import dspy

def web_search(query: str) -> str:
    return "Search result text"

agent = dspy.ReAct("question -> response", tools=[web_search], max_iters=4)
result = agent(question="What happened in AI this week?")
print(result.response)
```

## Notes

- DSPy caches language-model responses by default. Set `cache=False` on an `LM` for uncached calls.
- Provider API keys and model names should be supplied through environment variables or your secret manager, never committed to the repository.
- A provider must be installed and running or its credentials must be configured before using the corresponding notebook example.

## License

No license has been declared for this repository.
