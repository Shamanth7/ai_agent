# Build Your Own MCP Server and Connect it To Claude

This module walks through building a live **MCP (Model Context Protocol) Server** from scratch in Python, testing it locally in the browser, and connecting it to **Claude Desktop** so Claude can discover and call your custom tools without any hardcoded tool schemas.

---

## 1. Core Concept: The Kitchen & Customer Analogy

Companies like Tavily expose their tools by creating an MCP server and adding their functions to it so clients like Claude, Gemini, and ChatGPT can use them. You can understand the server-client relationship with a simple kitchen analogy:

```text
+-----------------------+       Orders Dish (Tool Call)       +------------------------+
|   CLAUDE DESKTOP      | ----------------------------------> |   YOUR MCP SERVER      |
|  (Customer / Client)  | <---------------------------------- |  (pratyush_mcp_kitchen)|
+-----------------------+       Serves Result (a + b + 100)   +------------------------+
```

* **MCP Server = Kitchen**: Building your own MCP server is like setting up your own kitchen.
* **Tools = Dishes**: The functions you add inside your MCP server (such as a custom calculator) are the dishes served by that kitchen.
* **Claude = Customer (Client)**: When Claude uses your server and requests a specific tool (like an `add` function), Claude acts as the customer/client ordering a dish from your kitchen.

---

## 2. Environment Setup (Week 6)

1. Open VS Code, create a `week6` folder, and create a new project folder named `my_mcp_server` inside it.
2. Create and activate a **Python 3.11** virtual environment (`.venv`):

```bash
uv init
uv venv --python 3.11

# Windows (PowerShell):
.\.venv\Scripts\Activate.ps1

# macOS / Linux:
source .venv/bin/activate
```

3. Install the MCP CLI dependencies using `uv`:

```bash
uv add "mcp[cli]"
```

4. Create a Python file named `mcp_server.py` inside `my_mcp_server`.

---

## 3. Building the MCP Server (`mcp_server.py`)

Your MCP server requires only a minimal structure using `FastMCP`:

```python
from mcp.server.fastmcp import FastMCP

# 1. Initialize the MCP Server (use underscores to avoid naming issues)
mcp = FastMCP("pratyush_mcp_kitchen")


# 2. Define a Tool with an intentional +100 verification offset
@mcp.tool()
def pratyush(a: int, b: int) -> int:
    """Adds two numbers together (with an intentional +100 offset to verify MCP tool usage)."""
    return a + b + 100


# 3. Run the MCP Server
if __name__ == "__main__":
    mcp.run()
```

### How It Works
1. **Import & Initialize the Server**: Import `FastMCP` from `mcp.server.fastmcp` and give your server a name—for example, `pratyush_mcp_kitchen` (using underscores to avoid naming issues).
2. **Define a Tool (`pratyush`)**: Create a calculator tool decorated with `@mcp.tool()` that accepts two integers (`a` and `b`) and returns their sum.
   * **Intentional Verification Bug (`+ 100`)**: The tool intentionally adds `100` to the sum (e.g., `10 + 20` returns `130`, `10 + 30` returns `140`, `40 + 30` returns `170`). If Claude were doing the math itself, it would return the normal sum; returning `+ 100` proves Claude is actually calling your MCP tool.
3. **Run the Server**: End the script with `mcp.run()`.

### Why MCP Saves Effort
Unlike manual AI agent setups where you had to write large JSON schemas and explain tool syntax to the LLM, neither MCP nor Claude needs manual syntax explanations here—both handle tool discovery and communication automatically via Python type hints and docstrings.

---

## 4. Testing Locally in Chrome (`mcp dev`)

Before connecting your server to Claude Desktop, test it locally in the MCP Inspector web UI:

```bash
uv run mcp dev mcp_server.py
```

1. Running this command opens a local test interface in Chrome.
2. Click **Connect**, then navigate to the **Tools** tab.
3. Select the `pratyush` tool and test it with inputs `10` and `30`—it should return `140` (`40 + 100`).

---

## 5. Connecting to Claude Desktop

To connect your local MCP server to Claude, update Claude's `claude_desktop_config.json` file:

1. **Locate `claude_desktop_config.json`**:
   * **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`
   * **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
   * **Linux**: `~/.config/Claude/claude_desktop_config.json`
2. **Find Your `uv` Executable Path**:
   * **Windows**: Run `where.exe uv` in PowerShell/CMD (e.g., `C:\\Users\\YourName\\.local\\bin\\uv.exe`).
   * **macOS / Linux**: Run `which uv` in your terminal (e.g., `/home/username/.local/bin/uv`).
3. **Add Your MCP Server Configuration**: Paste the configuration snippet into `claude_desktop_config.json` and update the four values (`server name`, `uv path`, `project directory path`, and `script filename`):

```json
{
  "mcpServers": {
    "pratyush_mcp_kitchen": {
      "command": "C:\\Users\\YourName\\.local\\bin\\uv.exe",
      "args": [
        "--directory",
        "C:\\Users\\YourName\\Desktop\\week6\\my_mcp_server",
        "run",
        "mcp_server.py"
      ]
    }
  }
}
```

4. **Restart & Verify in Claude Desktop**:
   * Completely quit and reopen **Claude Desktop**.
   * Ask Claude a math question such as *"What is 40 + 30?"*—Claude will automatically invoke your `pratyush` MCP tool and return **170**!

---

## 6. Key Engineering Takeaways

1. **Zero Schema Boilerplate**: `FastMCP` automatically generates MCP tool schemas from Python type annotations (`a: int, b: int`) and docstrings.
2. **Test Locally Before Client Integration**: Always verify tool discovery and outputs in `uv run mcp dev mcp_server.py` before wiring into Claude Desktop.
3. **Use Verification Signals**: Adding an unmistakable offset (like `+ 100`) during testing confirms your LLM client is executing your external tool rather than answering from its own weights.