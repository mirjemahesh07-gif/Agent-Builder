# Agentic Framework with DAG-based Orchestration

This document outlines the design and implementation approach for building a robust Python-based agentic system framework, powered by Google's Generative AI. The framework is structured as a Python package named `googleadk`, allowing users to import components like `from googleadk import agents`. It will take a user's high-level goal, autonomously break it into interdependent sub-tasks (forming a Directed Acyclic Graph - DAG), and orchestrate dynamically generated agents to execute these tasks using assigned tools.

## Proposed Architecture & Components

The framework will consist of the following core modules:

### 1. `models.py` (Data Structures & DAG representation)
- **`Task`**: A Pydantic model representing a sub-task. It will include properties for `id`, `description`, `dependencies` (list of task IDs), `status` (PENDING, IN_PROGRESS, COMPLETED, FAILED), `input_data`, `result`, and `retry_count`.
- **`DAG`**: A custom class or lightweight wrapper (potentially using Python's `graphlib.TopologicalSorter` or standard dictionaries) to manage task dependencies, identify which task is ready to run, and detect cyclic dependencies.

### 2. `planner.py` (Task Breakdown)
- **`TaskPlanner`**: Uses a Google Gemini model to analyze the initial user prompt (Goal). It will perform a structured extraction to break the main goal into logical sub-tasks and explicitly define the upstream/downstream dependencies to form the DAG.

### 3. `agents.py` (Dynamic Agents)
- **`Agent`**: A class that encapsulates a Gemini model session. Based on the sub-task description, the system dynamically assigns a system prompt (persona) and a specific subset of relevant Tools via the Google Gen AI function calling capabilities. It accepts task inputs, executes necessary tool calls, and returns a structured output.

### 4. `tools.py` (Tool Registry)
- **`ToolRegistry`**: A catalog of Python functions with well-defined type hints and docstrings. These functions can be directly bound to the Gemini models as tools (e.g., web search, file read/write, calculator, etc.).

### 5. `orchestrator.py` (Execution engine)
- **`Orchestrator`**: The brain of the runtime execution.
  - Computes the execution order based on the DAG.
  - Dispatches `READY` tasks. **Supports concurrent execution** using `asyncio` for independent tasks, and sequentially for dependent tasks.
  - Takes the `result` of a completed task and maps it as `input_data` for downstream dependent tasks.
  - **Retry Mechanism**: If an agent gets stuck, the Orchestrator retries it. If limits are reached, the Orchestrator **states the failure to the user** and asks for input/processing to unblock it.
  - Tracks the flow and aggregates all outputs. At the end, an **aggregated successful output** is shown to the user.

### 6. `main.py` (Entrypoint)
- Example script showing how a user builds agents with `from googleadk import agents` and runs the `Orchestrator` for a high-level goal.

---

## Resolved Questions

> [!NOTE]
> 1. **Framework Name**: The framework itself is structured as a Python package named `googleadk`.
> 2. **Retry & Failures**: If an agent becomes irrecoverably stuck, the orchestrator pauses and notifies the user to process the failure.
> 3. **Concurrency**: Independent agents run concurrently, while dependent agents run sequentially.

## Verification Plan

### Automated Tests
- Create Python tests to build a mock DAG and verify the Orchestrator resolves dependencies in the correct topological order.
- Test the retry logic by simulating agent failures locally.

### Manual Verification
- We will define a sample complex prompt (e.g., "Research the latest news on AI, write a summary report, and save it to a file") to test the end-to-end framework. We'll observe the planner creating the tasks, the DAG forming, the agents receiving tools and running execution, and the orchestrator passing state between them to successful completion.
