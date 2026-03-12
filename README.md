# Simple Calculator MCP Server

A simple **Model Context Protocol (MCP)** server built using **FastMCP** that exposes tools for:

* Adding two numbers
* Generating random numbers
* Providing server metadata

This MCP server is deployed and accessible remotely and can be connected directly to **Claude Desktop using the MCP connector**.

---

# Live MCP Endpoint

Remote MCP server endpoint:

```
https://dinkar.fastmcp.app/mcp
```

This endpoint can be directly connected to **Claude Desktop** or any MCP-compatible client.

---

# Project Features

This MCP server exposes the following components.

---

# Tools

## 1️⃣ Add Tool

Adds two numbers.

```
add(a: int, b: int) -> int
```

Example:

```
add(10, 20) → 30
```

---

## 2️⃣ Random Number Tool

Generates a random number within a given range.

```
random_number(min_val: int = 1, max_val: int = 100) -> int
```

Example:

```
random_number(1, 50) → 23
```

---

# Resources

## Server Info Resource

Provides metadata about the MCP server.

Resource URI:

```
info://server
```

Returns JSON:

```
{
  "name": "Simple Calculator Server",
  "version": "1.0.0",
  "description": "A basic MCP server with math tools",
  "tools": ["add", "random_number"],
  "author": "Dinkar"
}
```

---

# Project Structure

```
MyMcpServer
│
├── main.py
├── pyproject.toml
├── uv.lock
├── README.md
```

---

# Installation

Clone the repository:

```
git clone https://github.com/infy-dinkar/AddAndRandomMCPServer.git
cd AddAndRandomMCPServer
```

---

# Setup Environment

Initialize the project using **uv**:

```
uv init .
```

Install FastMCP:

```
uv add fastmcp
```

Activate virtual environment:

```
.venv\Scripts\activate
```

---

# Running the MCP Server Locally

Start the server:

```
uv run main.py
```

Server will start at:

```
http://localhost:8000/mcp
```

---

# Testing With MCP Inspector

Run MCP inspector:

```
uv run fastmcp dev inspector main.py
```

Inspector UI opens at:

```
http://localhost:6274
```

Connect inspector to:

```
http://localhost:8000/mcp
```

You will see:

* add tool
* random_number tool
* server_info resource

---

# Using With Claude Desktop

This MCP server can be directly connected to Claude.

Open **Claude Desktop**

Go to:

```
Settings → Connectors → Add MCP Server
```

Add the endpoint:

```
https://dinkar.fastmcp.app/mcp
```

Claude will automatically discover:

* Tools
* Resources
* Capabilities

Example tool calls inside Claude:

```
add(5,10)

random_number(1,100)
```

---

# Deployment

Deployment dashboard:

```
https://horizon.prefect.io/dinkar/servers/dinkar/deployments
```

Production MCP endpoint:

```
https://dinkar.fastmcp.app/mcp
```

---

# GitHub Repository

Repository:

```
https://github.com/infy-dinkar/AddAndRandomMCPServer
```

---

# Example MCP Architecture

```
Claude / LLM
     │
     │
MCP Client
     │
     │
FastMCP Server
     │
 ├── add()
 ├── random_number()
 └── server_info()
```

---

# Technologies Used

* Python
* FastMCP
* Model Context Protocol (MCP)
* Uvicorn
* Streamable HTTP transport
* Claude MCP connectors

---

