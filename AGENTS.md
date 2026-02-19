# Multi-Repo Architecture

This workspace contains two separate Git repositories that together form a full-stack table application.

## Repository Map

| Repo | Path | Tech | Purpose | GitHub |
|------|------|------|---------|--------|
| **table-template** | `./table-template/` | Angular 21, TypeScript, SCSS | Frontend table UI | https://github.com/Khramkov13/table-template |
| **table-database** | `./table-database/` | Node.js, Express, SQLite, TypeScript | REST API backend | https://github.com/Khramkov13/table-database |

## When Making Changes

- **UI changes** (table layout, styling, components) → edit files in `table-template/src/`
- **API changes** (endpoints, database schema, data logic) → edit files in `table-database/src/`
- **New feature end-to-end** → update both repos; backend API first, then frontend service + component
- **Each repo has its own git history** — commit to each repo independently

## API Contract

The frontend calls `http://localhost:3000/api/items` (configured in `table-template/src/environments/environment.ts`).
Backend CORS allows `http://localhost:4200`.

### Key Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/items | List items (paginated, sortable, searchable) |
| POST | /api/items | Create new item |
| PUT | /api/items/:id | Update item |
| DELETE | /api/items/:id | Delete item |
| GET | /api/health | Health check |

## Running the App

```bash
# Terminal 1 — Backend
cd table-database && npm run dev

# Terminal 2 — Frontend
cd table-template && npm start
```
