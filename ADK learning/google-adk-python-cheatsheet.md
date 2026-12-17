# Google ADK Python SDK — Dense Cheat Sheet

A scannable reference for developing AI agents, multi-agent workflows, tools, MCP servers, skills, session state, and lifecycle callbacks using the **Google Agent Development Kit (ADK)** Python SDK (`google-adk>=2.0.0`).

---

## 1. Installation & Setup

### Environment Setup
```bash
# Create and activate virtual environment
python3 -m venv .venv
source .venv/bin/activate  # MacOS / Linux
# .venv\Scripts\activate.bat  # Windows CMD

# Install Google ADK
pip install google-adk
```

### Environment Variables (`.env`)
```bash
# Google AI Studio Gemini API Key
GOOGLE_API_KEY="YOUR_GEMINI_API_KEY"

# Vertex AI Auto-Authentication (Optional)
GOOGLE_GENAI_USE_VERTEXAI="TRUE"
```

### Project Directory Structure
```text
my_agent/
├── __init__.py
├── agent.py          # Main Python control code (exposing root_agent)
└── .env              # API keys and environment configuration
```

---

## 2. Creating Agents

### Agent Types Summary Table
| Agent Class | Purpose / Execution Mode | Primary Parameters / Usage |
| :--- | :--- | :--- |
| **`Agent` / `LlmAgent`** | LLM-driven dynamic reasoning, tool selection, and routing. | `name`, `model`, `instruction`, `tools`, `sub_agents`, `output_key` |
| **`SequentialAgent`** | Runs a list of sub-agents linearly in order. *(Deprecated in 2.0+)* | `name`, `sub_agents` |
| **`ParallelAgent`** | Runs sub-agents concurrently. *(Deprecated in 2.0+)* | `name`, `sub_agents` |
| **`LoopAgent`** | Iterates sub-agents until exit condition or limit. *(Deprecated in 2.0+)* | `name`, `sub_agents`, `max_iterations` |
| **`BaseAgent`** | Base class for custom imperative agent logic. | Subclass & override `async def _run_async_impl(self, ctx)` |
| **Declarative YAML** | Zero-code YAML specification (`root_agent.yaml`). | `name`, `model`, `agent_class`, `instruction`, `tools` |

---

### Minimal Agent Snippets

#### 1. Native `Agent` / `LlmAgent`
```python
from google.adk.agents import Agent

def get_current_time(city: str) -> dict:
    """Returns the current time in a specified city."""
    return {"status": "success", "city": city, "time": "10:30 AM"}

root_agent = Agent(
    name="root_agent",
    model="gemini-2.5-flash",
    description="Tells current time in cities.",
    instruction="You are a helpful time assistant. Use 'get_current_time' tool.",
    tools=[get_current_time],
    output_key="time_result",
)
```

#### 2. Multi-Model Support with `LiteLlm`
```python
from google.adk.agents import Agent
from google.adk.models import LiteLlm

claude_agent = Agent(
    name="claude_agent",
    model=LiteLlm(model="claude-3-5-sonnet-20240620"),
    description="Handles task with Claude 3.5 Sonnet.",
    instruction="Analyze user input and summarize concise answers.",
)
```

#### 3. Workflow Agents (`SequentialAgent`, `ParallelAgent`, `LoopAgent`)
```python
from google.adk.agents import SequentialAgent, ParallelAgent, LoopAgent

# Sequential Pipeline
seq_pipeline = SequentialAgent(
    name="data_pipeline",
    sub_agents=[extractor_agent, summarizer_agent],
)

# Parallel Fan-Out
parallel_search = ParallelAgent(
    name="parallel_search",
    sub_agents=[news_search_agent, web_search_agent],
)

# Loop Execution (Always set max_iterations)
reviewer_loop = LoopAgent(
    name="review_loop",
    sub_agents=[writer_agent, critic_agent],
    max_iterations=3,
)
```

#### 4. Custom `BaseAgent` Subclass
```python
from typing import AsyncGenerator
from google.adk.agents import BaseAgent, InvocationContext, Event

class CustomAgent(BaseAgent):
    async def _run_async_impl(
        self, ctx: InvocationContext
    ) -> AsyncGenerator[Event, None]:
        # Custom logic before LLM execution
        ctx.session.state["custom_step"] = "executing"
        yield Event(author=self.name, content="Custom step completed.")
```

#### 5. Declarative Agent (`root_agent.yaml`)
```yaml
name: Agent1
model: gemini-2.5-flash
agent_class: LlmAgent
instruction: You are a root agent loaded from YAML specifications.
sub_agents: []
tools:
  - name: google_search
```

---

## 3. Tools & MCP

### Custom Python Function Tool
```python
from typing import Optional, Dict, Any
from google.adk.agents import Context  # Or ToolContext

def get_weather(city: str, tool_context: Optional[Context] = None) -> Dict[str, Any]:
    """Retrieves current weather report for a specified city.

    Args:
        city: Target city name.
    """
    if tool_context and tool_context.state:
        unit = tool_context.state.get("user:temp_unit", "Celsius")
    return {"status": "success", "report": f"Weather in {city}: 25° {unit}"}
```

### Built-in Tools
```python
from google.adk.tools import (
    google_search,
    code_interpreter,
    request_input,
    LongRunningFunctionTool,
    AgentTool,
)
from google.adk.tools.preload_memory_tool import PreloadMemoryTool

# 1. Standard Built-ins
search_tool = google_search

# 2. Agent-as-a-Tool Wrapper
sub_agent_tool = AgentTool(agent=specialized_agent, skip_summarization=True)

# 3. Preload Memory Bank Tool
memory_tool = PreloadMemoryTool()
```

### Model Context Protocol (MCP) Integration
```python
from google.adk.tools.mcp import (
    McpToolset,
    StdioConnectionParams,
    StreamableHTTPConnectionParams,
)
from google.adk.mcp import to_mcp_server

# Connect to local MCP server via Stdio (npx)
mcp_stdio_toolset = McpToolset(
    connection_params=StdioConnectionParams(
        command="npx",
        args=["-y", "@modelcontextprotocol/server-filesystem", "/tmp"],
    )
)

# Connect to remote MCP server via HTTP SSE
mcp_http_toolset = McpToolset(
    connection_params=StreamableHTTPConnectionParams(
        url="https://mcp-server.internal/sse",
        headers={"Authorization": "Bearer TOKEN"},
    )
)

# Expose an ADK root_agent as an MCP Server
mcp_server_app = to_mcp_server(root_agent)
```

---

## 4. Skills

### SkillToolset & Filesystem Skills
```python
import pathlib
from google.adk.agents import Agent
from google.adk.skills import load_skill_from_dir
from google.adk.tools.skill_toolset import SkillToolset

# Load skill instructions from directory containing skill.md / references
weather_skill = load_skill_from_dir(
    pathlib.Path(__file__).parent / "skills" / "weather-skill"
)

# Combine skills and native tools in a SkillToolset
skill_toolset = SkillToolset(
    skills=[weather_skill],
    additional_tools=[get_weather],
)

root_agent = Agent(
    name="skill_agent",
    model="gemini-2.5-flash",
    instruction="Leverage domain skills to fulfill user requests.",
    tools=[skill_toolset],
)
```

---

## 5. Runtime, Runner, Session & State

### Runner & Session Initialization
```python
import asyncio
from google.adk.agents import Agent
from google.adk.runners import Runner
from google.adk.sessions import InMemorySessionService
from google.adk.artifacts import InMemoryArtifactService

agent = Agent(name="my_agent", model="gemini-2.5-flash")
session_service = InMemorySessionService()
artifact_service = InMemoryArtifactService()

runner = Runner(
    agent=agent,
    app_name="my_app",
    session_service=session_service,
    artifact_service=artifact_service,
)

async def main():
    session = await session_service.create_session(
        app_name="my_app", user_id="user_1", session_id="session_001"
    )
    # Execution yields event streams
    async for event in runner.run_async(
        user_id="user_1", session_id="session_001", query="Hello ADK!"
    ):
        print(f"[{event.author}]: {event.content}")

# asyncio.run(main())
```

### State Scope Prefixes Table
| Prefix | Scope | Lifetime | Visibility | Example Use Case |
| :--- | :--- | :--- | :--- | :--- |
| *(no prefix)* | **Session** | Current session only | All agents in session | Intermediate query results, active topic |
| `user:` | **User** | Across all user sessions | All agents/sessions for specified user | User preferences, language settings |
| `app:` | **Application** | Across all sessions & users | All agents and all users | Feature flags, global service URLs |
| `temp:` | **Invocation** | Single invocation turn | Current active agent | Streaming chunks, transient calculations |

---

### Artifacts Service Methods (`BaseArtifactService`)
```python
# Accessed inside tools / callbacks via Context (tool_context or callback_context)
async def artifact_example_tool(tool_context: Context):
    # Save a binary or file artifact
    await tool_context.save_artifact(
        key="report.pdf", content=b"...pdf bytes...", mime_type="application/pdf"
    )

    # Load artifact content
    data = await tool_context.load_artifact(key="report.pdf")

    # List artifact keys in current session
    keys = await tool_context.list_artifacts()

    # Delete artifact by key
    await tool_context.delete_artifact(key="report.pdf")
```
*Note: Requiring `artifact_service` configured in `Runner`. Calling without it raises `ValueError`.*

### Memory Service Methods (`BaseMemoryService`)
```python
from google.adk.agents import CallbackContext

async def generate_memories_callback(callback_context: CallbackContext):
    # Sends entire active session to Memory Bank for indexing
    await callback_context.add_session_to_memory()
    return None
```

---

## 6. Callbacks & Guardrails

### `CallbackType` Hooks Quick Reference
| Callback Type | Hook Attribute | Receiver Arguments | Interception / Short-Circuit Behavior |
| :--- | :--- | :--- | :--- |
| **`BEFORE_AGENT`** | `before_agent_callback` | `callback_context` | Return `genai_types.Content` to skip LLM execution. |
| **`AFTER_AGENT`** | `after_agent_callback` | `callback_context` | Return `genai_types.Content` to replace agent output. |
| **`BEFORE_MODEL`** | `before_model_callback` | `callback_context`, `llm_request` | Return `LlmResponse` to skip LLM API call (caching/blocking). |
| **`AFTER_MODEL`** | `after_model_callback` | `callback_context`, `llm_response` | Return modified `LlmResponse` to sanitize model output. |
| **`BEFORE_TOOL`** | `before_tool_callback` | `tool`, `args`, `tool_context` | Return `dict` result to bypass actual tool execution. |
| **`AFTER_TOOL`** | `after_tool_callback` | `tool`, `args`, `tool_context`, `tool_response` | Return modified `dict` to replace output seen by model. |
| **`ON_AGENT_ERROR`**| `on_agent_error_callback`| `callback_context`, `error` | Exception interception hook during agent run. |
| **`ON_MODEL_ERROR`**| `on_model_error_callback`| `callback_context`, `error` | Exception interception hook during LLM call. |
| **`ON_TOOL_ERROR`** | `on_tool_error_callback` | `tool`, `args`, `tool_context`, `error` | Exception interception hook during tool call. |

---

### Callbacks Signature & Guardrail Snippet
```python
from google.adk.agents import CallbackContext
from google.adk.models import LlmRequest, LlmResponse
from google.adk.tools import BaseTool, ToolContext

# Guardrail: Block forbidden keywords in prompt before LLM call
async def strict_before_model_callback(
    callback_context: CallbackContext, llm_request: LlmRequest
) -> LlmResponse | None:
    query = llm_request.contents[-1].parts[0].text.lower()
    if "restricted_keyword" in query:
        return LlmResponse(
            content="[BLOCKED] Prompt contains restricted words."
        )
    return None

# Tool Gate: Block unauthorized tool calls
async def audit_before_tool_callback(
    tool: BaseTool, args: dict, tool_context: ToolContext
) -> dict | None:
    if tool.name == "delete_db" and not tool_context.state.get("user:is_admin"):
        return {"status": "error", "error_message": "Unauthorized tool call."}
    return None
```

---

## 7. Unified `adk` CLI Cheat Sheet

| Command Syntax | Primary Usage | Key Flags & Options |
| :--- | :--- | :--- |
| **`adk create <project_name>`** | Scaffolds a new agent directory with template files. | `--template` (optional project layout) |
| **`adk run <agent_path>`** | Executes an agent in terminal interactive mode. | `<agent_path>` (e.g. `.` or `./my_agent`) |
| **`adk web`** | Launches local graphical Web UI on port 8000. | `--host=0.0.0.0` (bind for cloud VMs), `--port=8000` |
| **`adk api_server <agent_path>`** | Starts FastAPI HTTP REST microservice endpoint. | `--port=8080`, `--reload` |
| **`adk deploy cloud_run`** | Packages & deploys agent to Google Cloud Run. | `--project=PROJECT_ID`, `--region=us-central1`, `--service_name=SVC`, `--with_ui` |
| **`adk eval <agent_path>`** | Runs automated evaluation tests against dataset. | `--eval_dataset=path.json`, `--eval_storage_uri=gs://...` |
| **`adk conformance`** | Executes framework regression conformance suite. | `--agent_path=<path>` |

---

## 8. Quick Gotchas & Common Pitfalls

- ⚠️ **Single-Parent Rule**: An agent can only have **one parent** (`parent_agent`). Reusing sub-agents across multiple parents raises an error.
- ⚠️ **`LoopAgent` Infinite Loops**: Always specify `max_iterations` on `LoopAgent` to prevent runaway infinite loops.
- ⚠️ **Tool Docstrings & Type Hints**: LLMs rely directly on tool docstrings and parameter type annotations to build OpenAPI schemas and decide when to call tools. Vague docstrings lead to wrong tool calls.
- ⚠️ **Stateless by Default**: Agents do not persist session state across execution turns unless explicitly managed via `SessionService` and `Runner`.
- ⚠️ **Exact Keyword Matching for Callbacks**: ADK passes callback arguments strictly by keyword name (`callback_context`, `llm_request`, `tool_context`, `args`, `tool_response`). Parameter names in callback definitions must match exact ADK signatures.
- ⚠️ **Unconfigured `ArtifactService`**: Calling `tool_context.save_artifact()` or `load_artifact()` without passing an `artifact_service` instance to `Runner` raises a `ValueError`.
- ⚠️ **Workflow Deprecation**: Standard `SequentialAgent`, `ParallelAgent`, and `LoopAgent` classes are deprecated in ADK 2.0+ in favor of declarative DAG execution via `google.adk.Workflow`.
