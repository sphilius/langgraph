# CLAUDE.md - AI Assistant Guide for LangGraph

**Purpose:** This document provides comprehensive guidelines for AI assistants (like Claude Code) working on the LangGraph codebase. It explains the repository structure, development workflows, coding conventions, and best practices to follow when contributing to this project.

**Last Updated:** 2025-11-16
**Repository Version:** 0.4.7

---

## Table of Contents

1. [Quick Start](#quick-start)
2. [Repository Overview](#repository-overview)
3. [Codebase Structure](#codebase-structure)
4. [Development Workflows](#development-workflows)
5. [Coding Conventions](#coding-conventions)
6. [Testing Guidelines](#testing-guidelines)
7. [Documentation Standards](#documentation-standards)
8. [Common Tasks](#common-tasks)
9. [Troubleshooting](#troubleshooting)
10. [Key Principles](#key-principles)

---

## Quick Start

### Essential Context

**What is LangGraph?**
LangGraph is a low-level orchestration framework for building stateful, long-running AI agents. It's inspired by Google's Pregel and Apache Beam, providing durable execution, human-in-the-loop capabilities, and comprehensive memory management.

**Repository Type:** Python/TypeScript monorepo
**Primary Language:** Python 3.9+
**Package Manager:** uv (modern Python package management)
**Build System:** Hatchling
**Test Framework:** pytest
**Documentation:** MkDocs (Diataxis framework)

### First Steps

```bash
# Clone and setup
cd /home/user/langgraph

# Install all dependencies
make install

# Run tests for core library
cd libs/langgraph
pytest

# Lint and format
make lint
make format

# Build and serve documentation
make serve-docs
```

### Key Files to Understand

1. **Core Logic:**
   - `libs/langgraph/langgraph/pregel/__init__.py` - Main execution engine
   - `libs/langgraph/langgraph/graph/state.py` - State graph builder
   - `libs/langgraph/langgraph/pregel/loop.py` - Execution loop

2. **Configuration:**
   - `pyproject.toml` (in each lib) - Package configuration
   - `Makefile` - Build automation
   - `.github/workflows/` - CI/CD pipelines

3. **Documentation:**
   - `README.md` - Overview and quickstart
   - `CONTRIBUTING.md` - Contribution guidelines
   - `docs/docs/` - Comprehensive documentation

---

## Repository Overview

### Monorepo Structure

LangGraph uses a monorepo structure with 10 distinct packages:

```
langgraph/
├── libs/
│   ├── langgraph/              # Core framework (main package)
│   ├── checkpoint/             # Base checkpoint interfaces
│   ├── checkpoint-postgres/    # PostgreSQL backend
│   ├── checkpoint-sqlite/      # SQLite backend
│   ├── prebuilt/              # High-level APIs (create_react_agent, etc.)
│   ├── cli/                   # Command-line interface
│   ├── sdk-py/                # Python SDK for LangGraph API
│   └── sdk-js/                # TypeScript/JavaScript SDK
├── docs/                      # MkDocs documentation
├── examples/                  # 134+ Jupyter notebooks
└── .github/                   # CI/CD workflows
```

### Package Responsibilities

| Package | Version | Purpose | Key Files |
|---------|---------|---------|-----------|
| `langgraph` | 0.4.7 | Core orchestration framework | `pregel/`, `graph/`, `channels/` |
| `checkpoint` | 2.0.26 | Abstract checkpoint interfaces | `__init__.py`, `base.py` |
| `checkpoint-postgres` | latest | PostgreSQL implementation | `__init__.py`, `aio.py`, `base.py` |
| `checkpoint-sqlite` | latest | SQLite implementation | `__init__.py`, `aio.py` |
| `prebuilt` | 0.2.2 | Pre-built agents/tools | `chat_agent_executor.py`, `tool_node.py` |
| `cli` | 0.3.1 | CLI tools | Entry point: `langgraph` command |
| `sdk-py` | 0.1.70 | Python client SDK | HTTP client with httpx/orjson |
| `sdk-js` | latest | TypeScript client SDK | React integration |

### Architecture Layers

```
┌─────────────────────────────────────────┐
│  High-Level APIs (prebuilt)             │  ← create_react_agent(), etc.
├─────────────────────────────────────────┤
│  Graph Construction (graph/)            │  ← StateGraph, MessageGraph
├─────────────────────────────────────────┤
│  Execution Engine (pregel/)             │  ← Pregel class, execution loop
├─────────────────────────────────────────┤
│  Channels (channels/)                   │  ← Communication primitives
├─────────────────────────────────────────┤
│  Checkpoint System (checkpoint/)        │  ← Persistence layer
└─────────────────────────────────────────┘
```

---

## Codebase Structure

### Core Module Breakdown

#### 1. Pregel Module (`libs/langgraph/langgraph/pregel/`)

**Purpose:** Execution engine inspired by Google's Pregel for distributed graph processing.

**Key Components:**

- **`__init__.py` (114KB)** - Main Pregel class
  - Graph compilation and execution orchestration
  - State management and checkpointing
  - Entry point for graph execution

- **`loop.py` (50KB)** - Main execution loop
  - Task scheduling and execution
  - State updates and propagation
  - Barrier synchronization
  - **Known TODO (line 722):** Write handling consistency issue

- **`runner.py` (27KB)** - Task runner
  - Parallel task execution
  - Result aggregation

- **`remote.py` (33KB)** - Remote execution
  - API-based graph execution
  - Client/server communication

- **`algo.py`** - Graph algorithms
  - Topological sorting
  - Cycle detection
  - Path finding

- **State Management:**
  - `checkpoint.py` - Checkpoint creation/restoration
  - `read.py` - Read operations
  - `write.py` - Write operations

- **Supporting:**
  - `retry.py` - Retry logic with exponential backoff
  - `executor.py` - Task execution orchestration
  - `debug.py` - Debugging utilities
  - `draw.py` - Graph visualization

#### 2. Graph Module (`libs/langgraph/langgraph/graph/`)

**Purpose:** Graph construction APIs for building stateful workflows.

**Key Components:**

- **`state.py` (52KB)** - State graph builder
  - StateGraph class for state management
  - Node and edge definitions
  - Conditional branching logic
  - **Known TODOs:**
    - Line 151: Move to context argument pattern
    - Line 174: Refactor to dataclass from NamedTuple
    - Line 178: Rename to input_schema

- **`message.py`** - Message graph builder
  - MessageGraph for message-based workflows
  - Chat and messaging patterns

- **`branch.py`** - Conditional branching
  - Dynamic edge routing
  - Condition evaluation

- **`ui.py`** - Graph visualization
  - ASCII representation
  - Mermaid diagram generation

#### 3. Channels Module (`libs/langgraph/langgraph/channels/`)

**Purpose:** Communication primitives between graph nodes.

**Channel Types:**

| Channel | File | Purpose | Use Case |
|---------|------|---------|----------|
| LastValue | `last_value.py` | Store latest value | Simple state updates |
| AnyValue | `any_value.py` | Accept any value | Flexible state |
| EphemeralValue | `ephemeral_value.py` | Temporary storage | Transient data |
| NamedBarrier | `named_barrier_value.py` | Synchronization | Coordination |
| Topic | `topic.py` | Pub/sub messaging | Event distribution |
| BinOp | `binop.py` | Binary operations | State reduction |

#### 4. Checkpoint System

**Base Interfaces (`libs/checkpoint/`):**
- `BaseCheckpointSaver` - Abstract base class
- `CheckpointTuple` - Checkpoint data structure
- Serialization with ormsgpack

**PostgreSQL Backend (`libs/checkpoint-postgres/`):**
- `PostgresSaver` - Sync implementation
- `AsyncPostgresSaver` - Async implementation (in `aio.py`)
- Store support for semantic search
- Connection pooling and management

**SQLite Backend (`libs/checkpoint-sqlite/`):**
- `SqliteSaver` - File-based persistence
- Development and testing use

#### 5. Supporting Modules

**Types and Configuration:**
- `types.py` (17KB) - Type definitions
- `constants.py` - Constants (START, END, etc.)
- `errors.py` - Custom exceptions
- `config.py` - Configuration handling
- `warnings.py` - Deprecation warnings

**Managed Resources:**
- `managed/` - Managed context and resources

**Functional API:**
- `func/` - Functional programming support

---

## Development Workflows

### Setting Up Development Environment

```bash
# 1. Ensure you're in the correct directory
cd /home/user/langgraph

# 2. Install all dependencies using uv
make install

# Or manually:
uv venv
source .venv/bin/activate
cd libs/langgraph
uv pip install -e ".[dev]"

# 3. Verify installation
python -c "import langgraph; print(langgraph.__version__)"

# 4. Run tests to ensure everything works
pytest
```

### Daily Development Commands

```bash
# Lint code (uses ruff)
make lint

# Format code (uses ruff)
make format

# Run all tests
make test

# Run tests for specific library
cd libs/langgraph
pytest

# Run specific test file
pytest tests/test_pregel.py

# Run specific test
pytest tests/test_pregel.py::test_function_name

# Run tests in watch mode (auto-rerun on changes)
pytest-watcher

# Update dependencies
uv lock

# Build documentation locally
make serve-docs

# Spellcheck
make spellcheck
```

### Making Changes Workflow

1. **Understand the Change Scope**
   - Read relevant code and tests
   - Check for related TODOs or issues
   - Review recent commits in the area

2. **Write Code**
   - Follow coding conventions (see below)
   - Update type hints
   - Add docstrings

3. **Write Tests**
   - Add unit tests for new functionality
   - Update existing tests if behavior changes
   - Ensure both sync and async variants (if applicable)
   - Use snapshots for complex outputs

4. **Update Documentation**
   - Update docstrings
   - Update relevant documentation files in `docs/docs/`
   - Add examples if introducing new features
   - Update notebooks if needed

5. **Run Quality Checks**
   ```bash
   make lint      # Check for lint errors
   make format    # Auto-format code
   pytest         # Run tests
   make spellcheck # Check spelling
   ```

6. **Test Locally**
   - Run the specific tests for your changes
   - Run broader test suite to check for regressions
   - Test both sync and async code paths

7. **Check for Breaking Changes**
   - Ensure backward compatibility
   - If breaking changes are necessary (rare), document thoroughly
   - Update deprecation warnings if needed

### Working with Multiple Packages

**When changes affect multiple packages:**

```bash
# Test all affected packages
cd libs/langgraph && pytest
cd ../checkpoint && pytest
cd ../checkpoint-postgres && pytest

# Or from root:
make test  # Tests all packages

# Lint all packages
make lint

# Format all packages
make format
```

**Dependency Management:**
- Each package has its own `pyproject.toml`
- Use workspace dependencies for inter-package references
- Run `uv lock` in each affected package

---

## Coding Conventions

### Python Style Guide

**Follow Google Python Style Guide** for docstrings and general style.

#### Code Quality Tools

**Ruff Configuration:**
```toml
[tool.ruff]
line-length = 88
target-version = "py39"

[tool.ruff.lint]
select = ["E", "F", "I", "UP"]  # pycodestyle, Pyflakes, isort, pyupgrade
ignore = ["E501"]  # Line too long (in comments)
```

**MyPy Configuration:**
- Strict untyped definitions
- Explicit package bases
- Type checking for public APIs

#### Formatting Rules

```python
# Line length: 88 characters (Black style)
# Use double quotes for strings
# Use trailing commas in multi-line structures

# Good:
def my_function(
    arg1: int,
    arg2: str,
    arg3: Optional[Dict[str, Any]] = None,
) -> Tuple[bool, str]:
    """Short description on one line.

    Longer description explaining what the function does,
    its behavior, and any important details.

    Args:
        arg1: Description of arg1
        arg2: Description of arg2
        arg3: Description of arg3

    Returns:
        Tuple of (success, message)
    """
    pass
```

#### Docstring Style

```python
def example_function(param1: int, param2: str) -> Dict[str, Any]:
    """Short one-line description.

    Longer description that explains the function's purpose,
    behavior, and any important details. Wrap at 88 characters.

    Examples:
        Basic usage example:

        .. code-block:: python

            result = example_function(42, "hello")
            print(result)

    Args:
        param1: Description of param1. Type is in signature.
        param2: Description of param2.

    Returns:
        Description of return value structure.

    Raises:
        ValueError: When param1 is negative.
        TypeError: When param2 is not a string.
    """
    pass
```

### Type Hints

**Always use type hints for:**
- Function parameters
- Return values
- Class attributes (when not obvious)

```python
from typing import Dict, List, Optional, Union, Any, Tuple
from collections.abc import Sequence

# Good:
def process_nodes(
    nodes: List[str],
    config: Optional[Dict[str, Any]] = None,
) -> Tuple[bool, List[str]]:
    pass

# Bad:
def process_nodes(nodes, config=None):
    pass
```

### Async/Sync Parity

**Important:** LangGraph maintains both sync and async APIs.

```python
# Sync version
def invoke(self, input: dict) -> dict:
    """Synchronous invocation."""
    pass

# Async version (usually in separate file or section)
async def ainvoke(self, input: dict) -> dict:
    """Asynchronous invocation."""
    pass
```

**When to provide both:**
- Public APIs should have both sync and async
- Internal utilities can be sync-only or async-only
- Mark async-only functions clearly in docstrings

### Error Handling

```python
from langgraph.errors import (
    GraphRecursionError,
    GraphValueError,
    InvalidUpdateError,
)

# Use custom exceptions from errors.py
if depth > max_depth:
    raise GraphRecursionError(
        f"Graph recursion limit reached: {depth} > {max_depth}"
    )

# Provide helpful error messages
if not isinstance(state, dict):
    raise GraphValueError(
        f"Expected state to be dict, got {type(state).__name__}. "
        "Ensure your node functions return dictionaries."
    )
```

### Naming Conventions

```python
# Classes: PascalCase
class StateGraph:
    pass

# Functions/methods: snake_case
def create_react_agent():
    pass

# Constants: UPPER_SNAKE_CASE
START = "__start__"
END = "__end__"

# Private methods: _leading_underscore
def _internal_helper():
    pass

# Type variables: Short uppercase
T = TypeVar("T")
StateType = TypeVar("StateType")
```

### Import Organization

```python
# 1. Standard library imports
import os
from typing import Dict, List, Optional

# 2. Third-party imports
from langchain_core.runnables import Runnable
import pydantic

# 3. Local imports
from langgraph.errors import GraphError
from langgraph.pregel.algo import topological_sort
```

**Use absolute imports within langgraph:**
```python
# Good:
from langgraph.graph.state import StateGraph

# Avoid:
from ..graph.state import StateGraph
```

---

## Testing Guidelines

### Test Structure

**Location:** Each package has its own `tests/` directory.

```
libs/langgraph/tests/
├── test_pregel.py              # Core execution tests (8,200+ lines)
├── test_pregel_async.py        # Async execution tests (9,000+ lines)
├── test_large_cases.py         # Complex scenarios
├── test_large_cases_async.py   # Async complex scenarios
├── test_checkpoint_migration.py # Migration tests
├── test_remote_graph.py        # Remote execution tests
├── test_state.py               # State management
├── test_channels.py            # Channel tests
├── conftest.py                 # Fixtures
├── fake_chat.py                # Mock utilities
└── __snapshots__/              # Snapshot tests
```

### Writing Tests

#### Basic Test Structure

```python
import pytest
from langgraph.graph import StateGraph

def test_basic_graph_execution():
    """Test basic graph execution."""
    # Arrange
    def node_a(state: dict) -> dict:
        return {"value": state["value"] + 1}

    graph = StateGraph({"value": int})
    graph.add_node("a", node_a)
    graph.add_edge("a", "__end__")
    graph.set_entry_point("a")
    compiled = graph.compile()

    # Act
    result = compiled.invoke({"value": 0})

    # Assert
    assert result["value"] == 1
```

#### Async Tests

```python
@pytest.mark.asyncio
async def test_async_graph_execution():
    """Test async graph execution."""
    async def node_a(state: dict) -> dict:
        return {"value": state["value"] + 1}

    graph = StateGraph({"value": int})
    graph.add_node("a", node_a)
    graph.add_edge("a", "__end__")
    graph.set_entry_point("a")
    compiled = graph.compile()

    # Act
    result = await compiled.ainvoke({"value": 0})

    # Assert
    assert result["value"] == 1
```

#### Using Fixtures

```python
# In conftest.py
@pytest.fixture
def checkpointer():
    """Provide a SQLite checkpointer for tests."""
    from langgraph.checkpoint.sqlite import SqliteSaver
    return SqliteSaver.from_conn_string(":memory:")

# In test file
def test_with_checkpoint(checkpointer):
    """Test graph with checkpointing."""
    graph = StateGraph({"value": int})
    # ... build graph ...
    compiled = graph.compile(checkpointer=checkpointer)
    # ... test ...
```

#### Snapshot Testing

```python
def test_graph_output_snapshot(snapshot):
    """Test graph output matches snapshot."""
    graph = build_complex_graph()
    result = graph.invoke({"input": "test"})

    # Compare with snapshot
    assert result == snapshot
```

### Test Coverage Requirements

**When adding new features:**
1. Unit tests for new functions/methods
2. Integration tests for workflows
3. Both sync and async tests (if applicable)
4. Edge cases and error conditions
5. Backward compatibility tests

**Test Naming:**
```python
# Pattern: test_<what>_<condition>_<expected>
def test_invoke_with_invalid_state_raises_error():
    pass

def test_checkpoint_save_persists_state():
    pass

def test_async_execution_completes_successfully():
    pass
```

### Running Tests

```bash
# Run all tests
pytest

# Run specific file
pytest tests/test_pregel.py

# Run specific test
pytest tests/test_pregel.py::test_invoke

# Run with coverage
pytest --cov=langgraph --cov-report=html

# Run in parallel
pytest -n auto

# Run with verbose output
pytest -vv

# Fast-fail (stop on first failure)
pytest -x

# Run only failed tests from last run
pytest --lf

# Watch mode (re-run on changes)
pytest-watcher
```

### Mock Utilities

LangGraph provides test utilities:

```python
from tests.fake_chat import FakeChatModel
from tests.fake_tracer import FakeTracer

# Use fake chat model in tests
model = FakeChatModel()
model.set_response("Hello, world!")

# Use fake tracer for debugging
tracer = FakeTracer()
compiled.invoke(input, config={"callbacks": [tracer]})
```

---

## Documentation Standards

### Documentation Philosophy: Diataxis

LangGraph follows the [Diataxis framework](https://diataxis.fr), which organizes documentation into four categories:

#### 1. Tutorials (Learning-Oriented)

**Purpose:** Help users learn by doing.
**Location:** `docs/docs/tutorials/`

**Guidelines:**
- Guide through a practical activity
- Focus on one recommended path
- Get something working quickly
- Include frequent checkpoints
- End with recap and next steps

**Example Structure:**
```markdown
# Build a Customer Support Bot

In this tutorial, you'll build a customer support bot that...

## Prerequisites
- Basic Python knowledge
- Familiarity with LLMs

## Step 1: Set up the environment
...

## Step 2: Create the graph
...

## What you learned
- How to create a StateGraph
- How to add human-in-the-loop
- How to persist state

## Next steps
- [How to add memory](../how-tos/memory/)
- [Multi-agent systems](../concepts/multi-agent/)
```

#### 2. How-To Guides (Task-Oriented)

**Purpose:** Show how to solve specific problems.
**Location:** `docs/docs/how-tos/`

**Guidelines:**
- Assume user knows what they want
- Explain why actions are helpful
- Discuss alternatives and trade-offs
- Use complete, runnable code examples
- Cross-link to concepts and references

**Example Structure:**
```markdown
# How to add persistence to your graph

This guide shows you how to add checkpointing to save graph state.

## When to use persistence
Use persistence when you need to:
- Resume execution after failures
- Support human-in-the-loop workflows
- Debug graph execution

## Implementation

### Using SQLite (development)
...

### Using PostgreSQL (production)
...

## Trade-offs
- SQLite: Simple, file-based, single-process
- PostgreSQL: Scalable, concurrent, production-ready

## Related guides
- [How to resume from breakpoints](./breakpoints/)
- [How to implement time-travel](./time-travel/)
```

#### 3. Conceptual Guides (Understanding-Oriented)

**Purpose:** Explain why things work the way they do.
**Location:** `docs/docs/concepts/`

**Guidelines:**
- Provide higher-level perspective
- Explain design decisions
- Use analogies and comparisons
- Avoid excessive code examples
- Reference other documentation sections

**Example Structure:**
```markdown
# Durable Execution

Durable execution ensures your agent workflows can survive failures
and resume exactly where they left off.

## Why durable execution matters
Traditional function calls are ephemeral...

## How it works
LangGraph achieves durability through checkpointing...

## Design trade-offs
We chose this approach because...

## Related concepts
- [Checkpointing](./checkpointing/)
- [Human-in-the-loop](./human-in-the-loop/)
```

#### 4. References (Information-Oriented)

**Purpose:** Provide technical details.
**Location:** `docs/docs/reference/`

**Guidelines:**
- Be concise and precise
- Document all parameters
- Include type information
- Describe return values
- Note exceptions and edge cases

**Generated from docstrings via API reference.**

### Docstring Best Practices

```python
class StateGraph:
    """A graph that manages state across node executions.

    StateGraph provides a declarative API for building stateful workflows
    where each node can read and write to a shared state. The graph ensures
    proper execution order and handles state updates correctly.

    Examples:
        Basic usage:

        .. code-block:: python

            from langgraph.graph import StateGraph

            def my_node(state: dict) -> dict:
                return {"counter": state["counter"] + 1}

            graph = StateGraph({"counter": int})
            graph.add_node("increment", my_node)
            graph.add_edge("increment", "__end__")
            graph.set_entry_point("increment")

            compiled = graph.compile()
            result = compiled.invoke({"counter": 0})
            # {"counter": 1}

    Args:
        state_schema: Schema defining state structure. Can be a dict
            mapping field names to types, or a TypedDict class.

    Attributes:
        nodes: Dictionary of registered nodes
        edges: List of edges between nodes
    """

    def add_node(self, name: str, node: Callable) -> None:
        """Add a node to the graph.

        Args:
            name: Unique identifier for the node. Must be a valid
                Python identifier.
            node: Callable that processes state. Should accept state
                dict and return state dict with updates.

        Raises:
            ValueError: If node name already exists or is reserved.
            TypeError: If node is not callable.
        """
        pass
```

### Updating Documentation

**When to update documentation:**
1. Adding new features → Add tutorial + how-to + reference
2. Changing behavior → Update affected guides
3. Deprecating features → Add warnings and migration guides
4. Fixing bugs → Update examples if needed

**Documentation checklist:**
- [ ] Docstrings updated
- [ ] API reference reflects changes
- [ ] How-to guide added/updated
- [ ] Tutorial updated (if major feature)
- [ ] Conceptual guide updated (if design change)
- [ ] Examples validated
- [ ] Links checked
- [ ] Spelling checked

---

## Common Tasks

### Adding a New Node Type

```python
# 1. Define the node function
def my_custom_node(state: dict) -> dict:
    """Process state in a custom way."""
    return {"result": process(state["input"])}

# 2. Add to graph
graph.add_node("custom", my_custom_node)

# 3. Connect with edges
graph.add_edge("custom", "next_node")

# 4. Write tests
def test_custom_node():
    result = my_custom_node({"input": "test"})
    assert result["result"] == expected
```

### Adding a New Channel Type

```python
# 1. Create channel class in libs/langgraph/langgraph/channels/
from langgraph.channels.base import BaseChannel

class MyChannel(BaseChannel):
    """Custom channel implementation."""

    def update(self, values):
        """Update channel with new values."""
        pass

    def get(self):
        """Get current channel value."""
        pass

# 2. Add tests in tests/test_channels.py
# 3. Document in reference docs
# 4. Add examples in how-to guides
```

### Adding a New Checkpoint Backend

```python
# 1. Create new package in libs/
libs/checkpoint-mybackend/
├── langgraph/
│   └── checkpoint/
│       └── mybackend/
│           ├── __init__.py
│           ├── base.py      # Sync implementation
│           └── aio.py       # Async implementation
├── tests/
├── pyproject.toml
└── README.md

# 2. Implement BaseCheckpointSaver
from langgraph.checkpoint.base import BaseCheckpointSaver

class MyBackendSaver(BaseCheckpointSaver):
    """Checkpoint saver for MyBackend."""

    def put(self, config, checkpoint, metadata):
        """Save checkpoint."""
        pass

    def get(self, config):
        """Load checkpoint."""
        pass

# 3. Add tests
# 4. Update documentation
# 5. Add to CI/CD workflows
```

### Fixing a Bug

```python
# 1. Write a failing test that reproduces the bug
def test_bug_reproduction():
    """Test case demonstrating the bug."""
    graph = create_graph_with_bug()
    result = graph.invoke(input_that_triggers_bug)
    # This should pass but currently fails
    assert result == expected_result

# 2. Run test to confirm it fails
pytest tests/test_file.py::test_bug_reproduction

# 3. Fix the bug
# Edit the relevant source file

# 4. Run test to confirm fix
pytest tests/test_file.py::test_bug_reproduction

# 5. Run broader tests to check for regressions
pytest

# 6. Update documentation if needed
```

### Adding a Prebuilt Agent

```python
# In libs/prebuilt/langgraph/prebuilt/
def create_my_agent(
    model: Runnable,
    tools: List[BaseTool],
    system_message: Optional[str] = None,
) -> CompiledGraph:
    """Create a custom agent pattern.

    Args:
        model: Language model to use
        tools: List of tools available to agent
        system_message: Optional system message

    Returns:
        Compiled graph ready for invocation
    """
    # Build the graph
    graph = StateGraph(AgentState)
    graph.add_node("agent", create_agent_node(model, tools))
    graph.add_node("tools", ToolNode(tools))
    # ... add edges, branching, etc.

    return graph.compile()

# Add tests
# Add documentation
# Add examples
```

---

## Troubleshooting

### Common Issues

#### Import Errors

```python
# Problem: Can't import langgraph
ModuleNotFoundError: No module named 'langgraph'

# Solution: Install in development mode
cd libs/langgraph
uv pip install -e .
```

#### Test Failures

```bash
# Problem: Tests failing with "No checkpoint found"
# Solution: Ensure you're using a checkpointer in tests

def test_with_checkpoint():
    checkpointer = SqliteSaver.from_conn_string(":memory:")
    graph = graph.compile(checkpointer=checkpointer)
```

#### Linting Errors

```bash
# Problem: Ruff complains about line length
# Solution: Break into multiple lines

# Bad:
result = very_long_function_name(argument1, argument2, argument3, argument4)

# Good:
result = very_long_function_name(
    argument1,
    argument2,
    argument3,
    argument4,
)
```

#### Type Checking Errors

```bash
# Problem: MyPy complains about type mismatch
# Solution: Add proper type hints

# Bad:
def process(data):
    return data.upper()

# Good:
def process(data: str) -> str:
    return data.upper()
```

### Known Issues and TODOs

See the [UPDATES.md](./UPDATES.md) file for a comprehensive list of known issues and planned improvements. Key areas:

1. **Architectural Refactoring:**
   - Remove Runnable inheritance from protocol
   - Move to context argument pattern
   - Refactor StateNode to dataclass

2. **Test Coverage:**
   - Add missing Command() test
   - Expand algorithm tests
   - Fix namespace matching in remote tests

3. **Documentation:**
   - Complete installation instructions in CONTRIBUTING.md

### Debugging Tips

```python
# 1. Use debug mode
compiled = graph.compile(debug=True)

# 2. Add print statements in nodes
def debug_node(state: dict) -> dict:
    print(f"State: {state}")
    result = process(state)
    print(f"Result: {result}")
    return result

# 3. Use LangSmith tracing (if available)
from langsmith import trace
with trace("my_graph_execution"):
    result = compiled.invoke(input)

# 4. Examine checkpoints
checkpointer = SqliteSaver.from_conn_string("debug.db")
compiled = graph.compile(checkpointer=checkpointer)
# Examine debug.db after execution

# 5. Use pytest debugging
pytest --pdb  # Drop into debugger on failure
pytest -vv    # Very verbose output
```

---

## Key Principles

### 1. Backward Compatibility is Sacred

**Always maintain backward compatibility** unless fixing a critical bug or security issue.

```python
# Good: Add new parameter with default
def invoke(
    self,
    input: dict,
    new_feature: Optional[bool] = None,  # New parameter with default
) -> dict:
    pass

# Bad: Change existing parameter
def invoke(
    self,
    input: dict,
    config: str,  # Changed from dict to str - BREAKING!
) -> dict:
    pass
```

**Deprecation process:**
1. Add new API with desired behavior
2. Mark old API with deprecation warning
3. Update documentation
4. Keep old API working for at least 2 major versions

```python
import warnings
from langgraph.warnings import LangGraphDeprecationWarning

def old_function(param):
    """Deprecated function."""
    warnings.warn(
        "old_function is deprecated, use new_function instead",
        LangGraphDeprecationWarning,
        stacklevel=2,
    )
    return new_function(param)
```

### 2. Sync/Async Parity

**Maintain parity between sync and async APIs.**

```python
# Both should have equivalent functionality
def invoke(self, input: dict) -> dict:
    """Synchronous invocation."""
    pass

async def ainvoke(self, input: dict) -> dict:
    """Asynchronous invocation."""
    pass
```

**Testing both:**
```python
def test_invoke():
    result = graph.invoke(input)
    assert result == expected

@pytest.mark.asyncio
async def test_ainvoke():
    result = await graph.ainvoke(input)
    assert result == expected
```

### 3. Test Everything

**Every feature needs tests.**

- Unit tests for individual functions
- Integration tests for workflows
- Both sync and async
- Edge cases and error conditions
- Backward compatibility

**Test coverage is not optional.**

### 4. Document as You Go

**Documentation is part of the feature.**

- Write docstrings when writing code
- Update guides when changing behavior
- Add examples for new features
- Keep docs in sync with code

**Don't leave documentation for later.**

### 5. Performance Matters

**LangGraph is used in production at scale.**

- Avoid unnecessary copies of large state
- Use generators for streaming
- Optimize critical paths
- Benchmark performance-critical changes

```python
# Good: Stream results
def stream_events(self):
    for event in self._events:
        yield event

# Bad: Load everything into memory
def get_all_events(self):
    return list(self._events)  # Loads entire history
```

### 6. Error Messages Should Help

**Write error messages that help users fix problems.**

```python
# Bad:
raise ValueError("Invalid input")

# Good:
raise ValueError(
    f"Invalid input: expected dict with 'messages' key, "
    f"got {type(input).__name__}. "
    f"Example: {{'messages': [HumanMessage(content='hi')]}}"
)
```

### 7. Security Awareness

**Be mindful of security implications.**

- Validate inputs
- Sanitize outputs
- Avoid code injection risks
- Document security considerations

```python
# Be careful with eval/exec
# Validate file paths
# Sanitize user inputs
# Use parameterized queries
```

### 8. Monorepo Coordination

**Changes may affect multiple packages.**

- Check dependencies between packages
- Test affected packages
- Update inter-package imports carefully
- Coordinate version bumps

### 9. Follow Existing Patterns

**Consistency makes the codebase easier to understand.**

- Study existing code before adding new patterns
- Reuse existing utilities and helpers
- Follow established naming conventions
- Match the style of the module you're editing

### 10. When in Doubt, Ask

**It's better to ask than to guess.**

- Check with maintainers on design decisions
- Discuss breaking changes before implementing
- Get feedback on large refactorings
- Use GitHub discussions for proposals

---

## Quick Reference

### File Location Guide

| Task | File Location |
|------|---------------|
| Core execution logic | `libs/langgraph/langgraph/pregel/__init__.py` |
| State management | `libs/langgraph/langgraph/graph/state.py` |
| Graph algorithms | `libs/langgraph/langgraph/pregel/algo.py` |
| Checkpoint interfaces | `libs/checkpoint/langgraph/checkpoint/base.py` |
| PostgreSQL backend | `libs/checkpoint-postgres/langgraph/checkpoint/postgres/` |
| Prebuilt agents | `libs/prebuilt/langgraph/prebuilt/` |
| Type definitions | `libs/langgraph/langgraph/types.py` |
| Error classes | `libs/langgraph/langgraph/errors.py` |
| Tests | `libs/*/tests/` |
| Documentation | `docs/docs/` |
| Examples | `examples/` |
| CI workflows | `.github/workflows/` |

### Command Cheat Sheet

```bash
# Setup
make install                          # Install all dependencies
cd libs/langgraph && uv pip install -e .  # Install single package

# Development
make lint                             # Lint all packages
make format                           # Format all packages
make test                             # Test all packages
cd libs/X && pytest                   # Test single package
pytest-watcher                        # Auto-run tests

# Documentation
make serve-docs                       # Build and serve docs
make spellcheck                       # Spell check docs
make clean-docs                       # Clean docs build

# Quality
ruff check .                          # Check linting
ruff format .                         # Format code
mypy .                                # Type check
```

### Important Directories

```
libs/langgraph/langgraph/
├── pregel/           # Execution engine
├── graph/            # Graph builders
├── channels/         # Communication primitives
├── checkpoint/       # Checkpoint base (in libs/checkpoint/)
├── prebuilt/         # High-level APIs (in libs/prebuilt/)
├── types.py          # Type definitions
├── errors.py         # Exceptions
└── constants.py      # Constants
```

### Useful Links

- **Main Docs:** https://langchain-ai.github.io/langgraph/
- **API Reference:** https://langchain-ai.github.io/langgraph/reference/
- **Contributing:** [CONTRIBUTING.md](./CONTRIBUTING.md)
- **Status Report:** [UPDATES.md](./UPDATES.md)
- **GitHub:** https://github.com/langchain-ai/langgraph
- **LangSmith:** http://www.langchain.com/langsmith

---

## Conclusion

This guide provides the essential information you need to work effectively on the LangGraph codebase. Key takeaways:

1. **Understand the architecture** - Pregel-inspired execution with state management
2. **Follow conventions** - Coding style, testing, documentation
3. **Maintain compatibility** - Backward compatibility is critical
4. **Test thoroughly** - Both sync and async, comprehensive coverage
5. **Document well** - Follow Diataxis framework
6. **Be mindful of performance** - Production scale matters
7. **Ask questions** - Better to clarify than assume

When in doubt, look at existing code for patterns and reach out to maintainers for guidance.

**Happy coding!** 🚀

---

*This document should be updated as the codebase evolves. Last updated: 2025-11-16*
