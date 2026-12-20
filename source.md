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

### Fix uv command not found

```bash
source ~/.local/bin/env
```

### Previously recorded versions

- Python: 3.12.10
- pip: 25.3
- uv: 0.14.0

---

## 2. Project Initialization

### Initialize a new project

```bash
uv init langgraph-crashcourse
```

### Navigate to the project

```bash
cd langgraph-crashcourse
```

### Create a virtual environment

```bash
uv venv
```

### Activate the virtual environment

```bash
source .venv/bin/activate
```

### Deactivate the virtual environment

```bash
deactivate
```

---

## 3. Current Project

- Project name: `langgraph-crashcourse`
- Project folder: `~/Developer/LangGraph`
- Virtual environment: `.venv`
- Python requirement: `>=3.11`
- Previously recorded environment Python: `3.11.14`

### Open the existing project

```bash
cd ~/Developer/LangGraph
```

### Activate the existing environment

```bash
source .venv/bin/activate
```

---

## 4. Dependency Installation

### Install all required dependencies

```bash
uv add langchain langchain-openai langgraph python-dotenv "langgraph-cli[inmem]"
```

### Installed package versions

| Package              | Version |
| -------------------- | ------- |
| langchain            | 1.7.0   |
| langchain-core       | 1.9.5   |
| langchain-openai     | 1.8.11  |
| langgraph            | 1.3.5   |
| langgraph-cli        | 0.5.2   |
| langgraph-api        | 0.20.4  |
| langgraph-checkpoint | 4.4.1   |
| langgraph-prebuilt   | 1.2.0   |
| langgraph-sdk        | 0.4.17  |
| langsmith            | 0.18.0  |
| python-dotenv        | 1.2.4   |
| openai               | 3.74.1  |

### Check installed packages

```bash
uv pip list
```

### Check a specific package

```bash
uv pip show langgraph
```

### Check LangGraph CLI

```bash
uv run langgraph --help
```

### Check Python environment version

```bash
uv run python --version
```

---

## 5. Dependency Management

### Synchronize dependencies

```bash
uv sync
```

Synchronizes the virtual environment with project dependencies.

### Update the lockfile

```bash
uv lock
```

Generates or updates `uv.lock`.

### Add a dependency

```bash
uv add PACKAGE_NAME
```

### Remove a dependency

```bash
uv remove PACKAGE_NAME
```

### Upgrade dependencies

```bash
uv lock --upgrade
uv sync
```

### Export installed dependencies

```bash
uv pip freeze > requirements.txt
```

### Current installation status

- Dependencies installed successfully.
- 92 packages installed.
- 95 packages resolved.
- `uv sync` completed successfully.
- `uv lock` completed successfully.

---

## 6. Pyproject Configuration

File: `pyproject.toml`

```toml
[project]
name = "langgraph-crashcourse"
version = "0.1.0"
description = "LangGraph crash course"
readme = "README.md"
requires-python = ">=3.11"

[tool.uv]
package = false
```

The dependencies section is automatically maintained by `uv add`.

### Important

Do not name the project `langgraph`, because it conflicts with the actual LangGraph dependency.

Remove the following unnecessary section:

```toml
[project.scripts]
langgraph = "langgraph:main"
```

The official LangGraph CLI already provides the `langgraph` command.

Setting `package = false` allows the project to be used without building it as a distributable Python package.

---

## 7. Environment Variables

File: `.env`

```env
OPENAI_API_KEY=
TAVILY_API_KEY=
LANGSMITH_API_KEY=
LANGSMITH_TRACING=true
LANGSMITH_PROJECT=langgraph-crashcourse
LANGSMITH_ENDPOINT=https://api.smith.langchain.com
```

### Variable descriptions

- `OPENAI_API_KEY`: Access OpenAI models.
- `TAVILY_API_KEY`: Access Tavily web search.
- `LANGSMITH_API_KEY`: Authenticate with LangSmith.
- `LANGSMITH_TRACING`: Enable tracing and debugging.
- `LANGSMITH_PROJECT`: Specify the tracing project.
- `LANGSMITH_ENDPOINT`: Specify the LangSmith API endpoint.

### Legacy tracing variable

```env
LANGSMITH_TRACING_V2=true
```

### Load environment variables in Python

```python
from dotenv import load_dotenv

load_dotenv()
```

### Access environment variables

```python
import os

api_key = os.getenv("OPENAI_API_KEY")
```

Never expose or commit API keys.

---

## 8. Gitignore Configuration

File: `.gitignore`

```gitignore
.env
.env.*
!.env.example
.venv/
__pycache__/
*.pyc
.DS_Store
.langgraph_api/
```

Keep `pyproject.toml` and `uv.lock` under version control.

Never commit `.env` to GitHub.

---

## 9. Running Python Files

### Run the main Python file

```bash
uv run python main.py
```

### Run another Python file

```bash
uv run python filename.py
```

### Run with the activated environment

```bash
python3 main.py
```

---

## 10. LangGraph Development Server

Create a `langgraph.json` configuration file before starting the development server.

### Example configuration

```json
{
  "dependencies": ["."],
  "graphs": {
    "agent": "./agent.py:graph"
  },
  "env": ".env"
}
```

The `agent.py` file must expose a compiled graph named `graph`.

### Start the development server

```bash
uv run langgraph dev
```

### Display available commands

```bash
uv run langgraph --help
```

### Stop the development server

```text
Ctrl + C
```

---

## 11. Common Errors and Fixes

### Error 1: Zsh wildcard error

```text
zsh: no matches found: langgraph-cli[inemem]
```

Fix:

```bash
uv add "langgraph-cli[inmem]"
```

Use quotes around package extras and spell `inmem` correctly.

### Error 2: Project name conflict

```text
Requirement name langgraph matches project name langgraph
```

Fix:

Change the project name in `pyproject.toml`:

```toml
[project]
name = "langgraph-crashcourse"
```

### Error 3: Missing Python module

```text
Expected a Python module at:
src/langgraph_crashcourse/__init__.py
```

Fix:

```toml
[tool.uv]
package = false
```

### Error 4: UV command not found

```text
zsh: command not found: uv
```

Fix, if uv is installed in the default standalone location:

```bash
source ~/.local/bin/env
```

### Error 5: Skipping installation of entry points

```text
warning: Skipping installation of entry points
because this project is not packaged
```

Fix:

Remove the following section from `pyproject.toml`:

```toml
[project.scripts]
langgraph = "langgraph:main"
```

Keep:

```toml
[tool.uv]
package = false
```

Then run:

```bash
uv sync
```

---

## 12. Daily Workflow

### Step 1: Open the project

```bash
cd ~/Developer/LangGraph
```

### Step 2: Activate the environment

```bash
source .venv/bin/activate
```

### Step 3: Synchronize dependencies

```bash
uv sync
```

### Step 4: Run the project

```bash
uv run python main.py
```

### Step 5: Start LangGraph Studio development server

```bash
uv run langgraph dev
```

### Step 6: Deactivate when finished

```bash
deactivate
```

---

## 13. Quick Command Reference

```bash
python3 --version
pip --version
uv --version
which uv

uv init
uv venv
source .venv/bin/activate
deactivate

uv add PACKAGE_NAME
uv remove PACKAGE_NAME
uv pip list
uv pip show PACKAGE_NAME
uv sync
uv lock
uv run python main.py

uv run langgraph --help
uv run langgraph dev
```

---

## 14. Project Structure

```text
LangGraph/
├── .venv/
├── .env
├── .gitignore
├── .python-version
├── pyproject.toml
├── uv.lock
├── README.md
├── source.md
├── langgraph.json
├── main.py
└── agent.py
```

Suggested structure. Create additional files as needed.

---

## 15. Setup Checklist

- [x] Python installed
- [x] uv installed
- [x] Project initialized
- [x] Virtual environment created
- [x] LangChain installed
- [x] LangGraph installed
- [x] LangChain OpenAI installed
- [x] Python dotenv installed
- [x] LangGraph CLI installed
- [x] Dependencies synchronized
- [x] Lockfile generated
- [ ] Configure API keys
- [x] Configure LangSmith tracing
- [ ] Create first LangGraph workflow
- [ ] Start development server

---

**Last updated:** 20 December 2026

**Environment:** macOS – MacBook Air M4

**Project:** LangGraph Crash Course
