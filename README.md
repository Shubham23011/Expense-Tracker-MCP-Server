# Expense Tracker MCP Server

An asynchronous **Model Context Protocol (MCP)** server built with **FastMCP** for tracking personal expenses, credits, category summaries, and account balances over **Server-Sent Events (SSE)**.

Designed as a remote microservice (deployed on Render) for LLM agents and LangGraph assistants, with dual cloud/local persistence via **Turso (LibSQL)** and **SQLite (`aiosqlite`)**.

---

## ✨ Key Features

- **9 Async MCP Tools** covering full CRUD and analytics for expenses and credits.
- **1 MCP Resource (`expense:///categories`)** exposing validated categories and subcategories from `categories.json`.
- **Dual Persistence Architecture**:
  - **Cloud Mode (Turso / LibSQL):** Uses `libsql_client` when `TURSO_DATABASE_URL` and `TURSO_AUTH_TOKEN` are configured so data persists across ephemeral cloud container restarts.
  - **Local Fallback (SQLite + WAL):** Automatically falls back to `aiosqlite` in the system temp directory (`expenses.db`) with `PRAGMA journal_mode=WAL` when Turso credentials are not set.
- **Strict Input & Schema Validation:** Rejects non-positive amounts and validates every expense category/subcategory against `categories.json`.
- **SSE Transport Ready:** Runs on `0.0.0.0:$PORT` with `transport="sse"` for cloud hosting (Render) and multi-client agent integration.

---

## 🛠️ MCP Tools & Resources

### Expense Tools
| Tool | Parameters | Description |
|---|---|---|
| `add_expense` | `date`, `amount`, `category`, `subcategory=""`, `note=""` | Validates category/subcategory and positive amount, then inserts a new expense. |
| `edit_expense` | `expense_id`, `date?`, `amount?`, `category?`, `subcategory?`, `note?` | Partially updates an existing expense entry while preserving unchanged fields. |
| `delete_expense` | `expense_id` | Deletes an expense record by ID. |
| `list_expenses` | `start_date`, `end_date` | Lists expenses within an inclusive date range (`ORDER BY date DESC, id DESC`). |
| `summarize` | `start_date`, `end_date`, `category?` | Aggregates `SUM(amount)` and `COUNT(*)` grouped by category. |

### Credit & Account Tools
| Tool | Parameters | Description |
|---|---|---|
| `add_credit` | `date`, `amount`, `source=""`, `note=""` | Records incoming money/credits after validating `amount > 0`. |
| `list_credits` | `start_date`, `end_date` | Lists credits within an inclusive date range. |
| `delete_credit` | `credit_id` | Deletes a credit record by ID. |
| `account_summary` | `start_date`, `end_date` | Computes `total_credits`, `total_expenses`, and `net_balance` for the date range. |

### MCP Resources
| URI | MIME Type | Description |
|---|---|---|
| `expense:///categories` | `application/json` | Returns the 20 supported categories and their subcategories from `categories.json`. |

---

## 🏗️ Architecture

```text
LangGraph / MCP Client
         |
     SSE (/sse)
         v
FastMCP ("ExpenseTracker")
         |
         +--> Category Validation (categories.json)
         |
         +--> Storage Router
                |-- TURSO_DATABASE_URL + TURSO_AUTH_TOKEN set --> Turso Cloud (LibSQL)
                '-- Fallback (local dev)                       --> SQLite (aiosqlite, WAL)
```

---

## ⚙️ Local Setup & Running

### 1. Install Dependencies (with `uv`)
```bash
uv sync
```

### 2. Configure Environment Variables (Optional for Turso)
If omitted, the server automatically uses a local SQLite database in your system temp folder.
```bash
export TURSO_DATABASE_URL="libsql://your-db-url.turso.io"
export TURSO_AUTH_TOKEN="your-turso-auth-token"
export PORT=8080
```

### 3. Start the Server
```bash
uv run python src/expense_tracker_mcp_server/main.py
```

The SSE endpoint is served at `http://localhost:8080/sse`.

---

## ☁️ Render Deployment Notes

- **Start Command:** `uv run python src/expense_tracker_mcp_server/main.py` (or `python src/expense_tracker_mcp_server/main.py` inside the project venv)
- **Environment Variables:** Set `TURSO_DATABASE_URL` and `TURSO_AUTH_TOKEN` on Render so expense records survive container restarts/redeploys (`PORT` is injected automatically by Render).
- **SSE Endpoint for Clients:** `https://<your-render-service>.onrender.com/sse`
