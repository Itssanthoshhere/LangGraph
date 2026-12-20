# LangGraph Learning Notes

## 1. Python and UV Setup

### Check Python version

```bash
python3 --version
```

### Check pip version

```bash
pip --version
```

### Install uv on macOS

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### Check uv version

```bash
uv --version
```

### Check uv installation path

```bash
which uv
```

---

## 2. Create LangGraph Project

```bash
mkdir -p ~/Developer/LangGraph
cd ~/Developer/LangGraph
```

### Initialize project

```bash
uv init
```

### Install Python 3.11

```bash
uv python install 3.11
```

### Create virtual environment

```bash
uv venv --python 3.11
```

### Activate virtual environment

```bash
source .venv/bin/activate
```

### Verify Python version

```bash
python --version
```

### Deactivate virtual environment

```bash
deactivate
```

---

## 3. Install Project Dependencies

### Core dependencies

```bash
uv add langgraph langchain langchain-core python-dotenv
```

### Ollama integration

```bash
uv add langchain-ollama
```

### Optional OpenAI integration

```bash
uv add langchain-openai
```

### LangSmith integration

```bash
uv add langsmith
```

### Install all dependencies together

```bash
uv add langgraph langchain langchain-core langchain-ollama python-dotenv langsmith
```

### Sync dependencies

```bash
uv sync
```

### List installed packages

```bash
uv pip list
```

---

## 4. Ollama Setup (Local LLM)

Ollama allows us to run LLMs locally without paid API credits.

### Install Ollama

Download from:

https://ollama.com/download

Or install using Homebrew:

```bash
brew install --cask ollama
```

### Check Ollama version

```bash
ollama --version
```

### Start Ollama

```bash
ollama serve
```

If Ollama is already running, there is no need to start another server.

### Download Qwen3 model

```bash
ollama pull qwen3:4b
```

### Run Qwen3

```bash
ollama run qwen3:4b
```

### Exit model conversation

```text
/bye
```

### List downloaded models

```bash
ollama list
```

### Remove a model

```bash
ollama rm qwen3:4b
```

### Default local model

- Model: Qwen3
- Parameters: 4B
- Download size: Approximately 2.5 GB
- Runtime: Ollama
- API endpoint: http://localhost:11434
- API key required: No
- Internet required for inference: No

---

## 5. Environment Variables

Create a `.env` file.

```bash
touch .env
```

### Local Ollama configuration

```env
OLLAMA_MODEL=qwen3:4b
OLLAMA_BASE_URL=http://localhost:11434
```

### Optional LangSmith tracing

```env
LANGSMITH_TRACING=true
LANGSMITH_ENDPOINT=https://api.smith.langchain.com
LANGSMITH_API_KEY=your_langsmith_api_key
LANGSMITH_PROJECT=LangGraph
```

### Optional OpenAI configuration

```env
OPENAI_API_KEY=your_openai_api_key
```

OpenAI API credits are required for paid OpenAI model usage.

Ollama does not require an OpenAI API key.

### Disable LangSmith tracing

```env
LANGSMITH_TRACING=false
```

---

## 6. Git Ignore Configuration

Create `.gitignore`.

```bash
touch .gitignore
```

Add the following:

```gitignore
.venv/
.env
__pycache__/
*.pyc
.DS_Store
.idea/
.vscode/
```

Never commit API keys or `.env` files to GitHub.

---

## 7. Test Ollama with Python

Create `main.py`.

```python
from dotenv import load_dotenv
from langchain_ollama import ChatOllama

load_dotenv()

model = ChatOllama(
    model="qwen3:4b",
    temperature=0
)

response = model.invoke("What is LangGraph?")

print(response.content)
```

### Run the program

```bash
uv run python main.py
```

### Model parameters

- `model`: Local Ollama model name.
- `temperature`: Controls response randomness.
- `invoke()`: Sends a message to the model.
- `response.content`: Extracts the generated text.

---

## 8. LangGraph Basic Concepts

### State

Stores information shared between graph nodes.

### Node

A Python function that performs a specific task.

### Edge

Defines the execution flow between nodes.

### START

Entry point of the graph.

### END

Termination point of the graph.

### StateGraph

Used to construct a state-based graph.

### Compile

Converts the graph definition into an executable graph.

### Invoke

Executes the compiled graph with an initial state.

---

## 9. First LangGraph Program

Create `basic_graph.py`.

```python
from typing import TypedDict
from langgraph.graph import StateGraph, START, END

class State(TypedDict):
    message: str

def greeting_node(state: State):
    return {
        "message": f"Hello, {state['message']}!"
    }

builder = StateGraph(State)

builder.add_node("greeting", greeting_node)

builder.add_edge(START, "greeting")
builder.add_edge("greeting", END)

graph = builder.compile()

result = graph.invoke({
    "message": "Santhosh"
})

print(result["message"])
```

### Run

```bash
uv run python basic_graph.py
```

### Expected output

```text
Hello, Santhosh!
```

### Graph flow

```text
START
  |
  v
Greeting Node
  |
  v
 END
```

---

## 10. LangGraph with Ollama

Create `llm_graph.py`.

```python
from typing import TypedDict
from dotenv import load_dotenv
from langgraph.graph import StateGraph, START, END
from langchain_ollama import ChatOllama

load_dotenv()

model = ChatOllama(
    model="qwen3:4b",
    temperature=0
)

class State(TypedDict):
    question: str
    answer: str

def llm_node(state: State):
    response = model.invoke(state["question"])

    return {
        "answer": response.content
    }

builder = StateGraph(State)

builder.add_node("llm", llm_node)

builder.add_edge(START, "llm")
builder.add_edge("llm", END)

graph = builder.compile()

result = graph.invoke({
    "question": "Explain artificial intelligence."
})

print(result["answer"])
```

### Run

```bash
uv run python llm_graph.py
```

### Graph flow

```text
START
  |
  v
Ollama LLM Node
  |
  v
 END
```

---

## 11. Tool Calling with LangGraph

Tools allow an LLM to execute Python functions.

### Example: Weather Tool

Create `tool_graph.py`.

```python
from dotenv import load_dotenv
from langchain_ollama import ChatOllama
from langchain_core.tools import tool
from langgraph.graph import StateGraph, START, END
from langgraph.graph import MessagesState
from langgraph.prebuilt import ToolNode, tools_condition

load_dotenv()

@tool
def get_weather(city: str) -> str:
    """Get the weather for a given city."""

    weather_data = {
        "Chennai": "Sunny, 32°C",
        "Delhi": "Cloudy, 25°C",
        "Mumbai": "Humid, 30°C",
        "Bangalore": "Pleasant, 24°C"
    }

    return weather_data.get(
        city,
        "Weather data not available."
    )

tools = [get_weather]

model = ChatOllama(
    model="qwen3:4b",
    temperature=0
)

model_with_tools = model.bind_tools(tools)

def chatbot(state: MessagesState):
    response = model_with_tools.invoke(
        state["messages"]
    )

    return {
        "messages": [response]
    }

builder = StateGraph(MessagesState)

builder.add_node("chatbot", chatbot)

builder.add_node(
    "tools",
    ToolNode(tools)
)

builder.add_edge(START, "chatbot")

builder.add_conditional_edges(
    "chatbot",
    tools_condition
)

builder.add_edge("tools", "chatbot")

graph = builder.compile()

result = graph.invoke({
    "messages": [
        {
            "role": "user",
            "content": "What is the weather in Chennai?"
        }
    ]
})

print(result["messages"][-1].content)
```

### Run

```bash
uv run python tool_graph.py
```

### Graph flow

```text
START
  |
  v
Chatbot
  |
  v
Tool Required?
  |
  +---- Yes ----> Tools
  |                 |
  |                 v
  |              Chatbot
  |
  +---- No -----> END
```

### Important concepts

- `@tool`: Converts a Python function into a tool.
- `bind_tools()`: Makes tools available to the model.
- `MessagesState`: Maintains conversation messages.
- `ToolNode`: Executes requested tools.
- `tools_condition`: Determines whether tool execution is required.
- `add_conditional_edges()`: Routes execution dynamically.

The weather data in this example is hardcoded, not live weather information.

---

## 12. LangSmith Tracing

LangSmith helps monitor and debug LLM applications.

### Website

https://smith.langchain.com

### Create an API key

1. Open LangSmith.
2. Sign in.
3. Open Settings.
4. Create an API key.
5. Add the key to `.env`.

### Configuration

```env
LANGSMITH_TRACING=true
LANGSMITH_ENDPOINT=https://api.smith.langchain.com
LANGSMITH_API_KEY=your_api_key
LANGSMITH_PROJECT=LangGraph
```

### Benefits

- Trace graph execution.
- Monitor model responses.
- Inspect tool calls.
- Debug errors.
- Analyze execution latency.

LangSmith is optional for local LangGraph development.

When tracing is enabled, execution data may be sent to LangSmith.

---

## 13. Useful UV Commands

### Add dependency

```bash
uv add package-name
```

### Remove dependency

```bash
uv remove package-name
```

### Run Python file

```bash
uv run python main.py
```

### Synchronize dependencies

```bash
uv sync
```

### Update dependencies

```bash
uv lock --upgrade
uv sync
```

### Check Python installations

```bash
uv python list
```

### Check dependencies

```bash
uv pip list
```

---

## 14. Daily Development Workflow

### Step 1: Open project

```bash
cd ~/Developer/LangGraph
```

### Step 2: Check Ollama

```bash
ollama list
```

### Step 3: Start Ollama if necessary

```bash
ollama serve
```

### Step 4: Open VS Code

```bash
code .
```

### Step 5: Run the program

```bash
uv run python main.py
```

### Run tool calling example

```bash
uv run python tool_graph.py
```

Using `uv run` automatically uses the project's virtual environment.

Manual activation is optional.

---

## 15. Project Folder Structure

```text
LangGraph/
│
├── .venv/
├── .env
├── .gitignore
├── .python-version
│
├── main.py
├── basic_graph.py
├── llm_graph.py
├── tool_graph.py
│
├── pyproject.toml
├── uv.lock
├── README.md
└── source.md
```

---

## 16. Common Errors and Solutions

### Error: uv command not found

```bash
source ~/.zshrc
```

If necessary, restart Terminal and verify the uv installation path.

### Error: ModuleNotFoundError

```bash
uv sync
```

Or install the missing dependency:

```bash
uv add langchain-ollama
```

### Error: OpenAI 429 insufficient_quota

The OpenAI API account has insufficient credits or quota.

Solution: Use the local Ollama model instead.

```python
from langchain_ollama import ChatOllama

model = ChatOllama(
    model="qwen3:4b",
    temperature=0
)
```

### Error: Connection refused on port 11434

Start Ollama:

```bash
ollama serve
```

### Error: Model not found

```bash
ollama pull qwen3:4b
```

### Error: Address already in use

Ollama may already be running.

```bash
ollama list
```

Do not start another server if the existing server is working.

### Error: Missing API key

For Ollama, ensure the model is imported from:

```python
from langchain_ollama import ChatOllama
```

For OpenAI, configure a valid API key and sufficient API credits.

---

## 17. Current Technology Stack

| Technology    | Purpose                            |
| ------------- | ---------------------------------- |
| Python 3.11   | Programming language               |
| UV            | Package and environment management |
| LangChain     | LLM integration                    |
| LangGraph     | Graph-based workflows              |
| Ollama        | Local LLM runtime                  |
| Qwen3:4b      | Local language model               |
| LangSmith     | Optional tracing and debugging     |
| python-dotenv | Environment variables              |
| VS Code       | Code editor                        |

---

## 18. Learning Progress

### Environment Setup

- [x] Python installation
- [x] UV installation
- [x] Virtual environment
- [x] LangGraph installation
- [x] Ollama installation
- [x] Qwen3 model download
- [x] Local LLM integration
- [x] Tool calling example

### LangGraph Fundamentals

- [ ] State management
- [ ] Nodes and edges
- [ ] Conditional edges
- [ ] Graph routing
- [ ] Conversation memory
- [ ] Checkpointing
- [ ] Persistent memory
- [ ] Human-in-the-loop
- [ ] Streaming
- [ ] Parallel execution
- [ ] Subgraphs
- [ ] Multi-agent workflows
- [ ] RAG integration
- [ ] Deployment

---

## 19. Next Lesson: Conversation Memory

Topics to learn:

- Message history
- MessagesState
- InMemorySaver
- Checkpointing
- Thread IDs
- Maintaining conversation context
- Separate conversation sessions

---

## 20. Important Documentation

- LangGraph: https://docs.langchain.com/oss/python/langgraph/overview
- LangChain: https://docs.langchain.com/
- Ollama: https://ollama.com/
- LangSmith: https://docs.smith.langchain.com/
- UV: https://docs.astral.sh/uv/

---

## 21. Current Working Configuration

```python
from langchain_ollama import ChatOllama

model = ChatOllama(
    model="qwen3:4b",
    temperature=0
)
```

The project currently uses a locally hosted Ollama model.

No paid OpenAI API credits are required.

LangSmith is optional.

Next step: Implement conversation memory using LangGraph.
