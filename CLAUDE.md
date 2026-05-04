# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Factory Inventory Management System Demo — Full-stack application with Vue 3 frontend, Python FastAPI backend, and in-memory mock data (no database).

## Critical Tool Usage Rules

### Subagents
Use the Task tool with these specialized subagents for appropriate tasks:

- **vue-expert**: Use for Vue 3 frontend features, UI components, styling, and client-side functionality
  - Examples: Creating components, fixing reactivity issues, performance optimization, complex state management
  - **MANDATORY RULE: ANY time you need to create or significantly modify a .vue file, you MUST delegate to vue-expert**
- **code-reviewer**: Use after writing significant code to review quality and best practices
- **Explore**: Use for understanding codebase structure, searching for patterns, or answering questions about how components work
- **general-purpose**: Use for complex multi-step tasks or when other agents don't fit

### Skills
- **backend-api-test** skill: Use when writing or modifying tests in `tests/backend` directory with pytest and FastAPI TestClient

### MCP Tools
- **ALWAYS use GitHub MCP tools** (`mcp__github__*`) for ALL GitHub operations
  - Exception: Local branches only - use `git checkout -b` instead of `mcp__github__create_branch`
- **ALWAYS use Playwright MCP tools** (`mcp__playwright__*`) for browser testing
  - Test against: `http://localhost:3000` (frontend), `http://localhost:8001` (API)

## Stack
- **Frontend**: Vue 3 + Composition API + Vite (port 3000)
- **Backend**: Python FastAPI (port 8001)
- **Data**: JSON files in `server/data/` loaded via `server/mock_data.py`

## Quick Start

```bash
# One-command (macOS/Linux only)
./scripts/start.sh

# Manual (cross-platform)
# Backend — first-time setup
cd server && uv venv && uv sync
uv run python main.py

# Frontend
cd client && npm install && npm run dev
```

**Windows:** `scripts/` shell scripts don't work. Use the manual commands above in separate terminals.

## Running Tests

```bash
# All backend tests
cd tests && uv run pytest -v

# Single test file
cd tests && uv run pytest backend/test_inventory.py -v

# Single test
cd tests && uv run pytest backend/test_inventory.py::TestInventoryEndpoints::test_get_all_inventory -v

# With coverage
cd tests && uv run pytest --cov=../server --cov-report=html
```

No frontend test suite exists; use Playwright MCP tools for browser testing.

## Architecture

### Data Flow
Vue filters → `client/src/api.js` (axios) → FastAPI → In-memory filtering → Pydantic validation → Computed properties

### Filter System
4 global filters (Time Period, Warehouse, Category, Order Status) live in `client/src/composables/useFilters.js` as module-level refs (shared singleton). All views read from this composable and pass current values as query params on every API call. Filters are applied server-side. Inventory does not support the month filter (no time dimension).

### Reactivity Pattern
Raw API data stored in `ref()` (e.g., `allOrders`, `inventoryItems`); derived/displayed data in `computed()`. Never store derived state in refs.

### i18n System
`client/src/composables/useI18n.js` provides English/Japanese switching. Locale persisted in `localStorage`. Currency auto-switches with locale (en → USD, ja → JPY). Use `useI18n()` composable for all user-facing strings; translation files are in `client/src/locales/`.

### Mutable State
Tasks (`/api/tasks`) and Purchase Orders (`/api/purchase-orders`) are the only endpoints with write operations. All other data is read-only from JSON files loaded at startup. Changes don't persist across server restarts.

## API Endpoints
- `GET /api/inventory` — Filters: warehouse, category
- `GET /api/inventory/{id}` — Single item
- `GET /api/orders` — Filters: warehouse, category, status, month
- `GET /api/orders/{id}` — Single order
- `GET /api/dashboard/summary` — All filters
- `GET /api/demand` — No filters
- `GET /api/backlog` — No filters
- `GET /api/spending/summary|monthly|categories|transactions`
- `GET|POST /api/tasks` — Tasks list (mutable, in-memory only)
- `DELETE|PATCH /api/tasks/{id}` — Delete / toggle task completion
- `POST /api/purchase-orders` — Create PO from backlog item
- `GET /api/purchase-orders/{backlog_item_id}`

API docs available at `http://localhost:8001/docs` when server is running.

## Common Issues
1. Use unique keys in v-for (not `index`) — use `sku`, `month`, `id`, etc.
2. Validate dates before `.getMonth()` calls
3. Update Pydantic models in `server/main.py` when changing JSON data structure
4. Inventory filters don't support month (no time dimension)
5. Revenue goals: $800K/month single warehouse, $9.6M YTD all warehouses

## File Locations
- Views: `client/src/views/*.vue`
- Reusable components: `client/src/components/*.vue`
- Composables: `client/src/composables/` (useFilters, useAuth, useI18n)
- API Client: `client/src/api.js`
- Backend: `server/main.py` (all endpoints), `server/mock_data.py` (data loader)
- Data: `server/data/*.json`
- Global styles: `client/src/App.vue`
- Tests: `tests/backend/`

## Code Style
- Always document non-obvious logic changes with comments

## Design System
- Colors: Slate/gray (#0f172a, #64748b, #e2e8f0)
- Status badges: green (delivered/good), blue (shipped/info), yellow (processing/warning), red (backordered/danger)
- Charts: Custom SVG, CSS Grid for layouts
- No emojis in UI
