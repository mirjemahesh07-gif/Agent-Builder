# Walkthrough: Orbit Hybrid Agentic DAG Framework

The **Orbit** framework has been successfully refactored to use the official **Google ADK** (Agent Development Kit). It provides a structured, predictable, and intelligent way to achieve complex goals through a combination of strategic planning and autonomous execution.

---

## Architecture Overview

### 1. Strategic Planner (`planner.py`)
Uses an **ADK Executor Agent** to decompose high-level user goals into a structured **JSON DAG**. This ensures that the overall strategy is defined before execution begins.

### 2. Orbit Orchestrator (`orbit_orchestrator.py`)
The "brain" of the system. It monitors the DAG state and manages the lifecycle of tasks.
- **Dynamic Sub-Agent Factory**: For every task in the DAG, the Orchestrator builds a fresh, specialized ADK Agent. This prevents "context drift" and keeps executors highly focused.
- **State Management**: It handles dependencies, ensuring tasks only start when their prerequisites are met.

### 3. Dynamic Tooling (`tools.py`)
A library of manual tools (like summarization) with a **Dynamic Tool Builder** fallback. If an agent identifies a gap in its capabilities, the system can trigger a specialized "Architect Agent" to write and register the necessary Python code at runtime.

---

## How to Run the Framework

### 1. Prerequisites
Ensure you have Python 3.10+ installed. You will need to install the following dependencies:

```bash
pip install google-adk python-dotenv
```

### 2. Configuration (`.env`)
You MUST configure your API key in the `.env` file located in the root directory:

```env
GOOGLE_API_KEY=your_gemini_api_key_here
```

### 3. Execution
Run the framework using `main.py`:

```bash
python main.py
```

---

## Project Artifacts
- **Zip Archive**: `orbit_google_adk_framework.zip` (Contains all refactored code and the `.env` template).

> [!TIP]
> Each time you run a goal, the Orchestrator will print detailed logs showing the Strategic Planner's output and the Sub-Agents' progress. 
