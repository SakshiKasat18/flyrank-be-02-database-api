# To-Do REST API (SQLite)

A persistent To-Do REST API built with Python, FastAPI, and SQLite. It preserves the exact same API contract as the in-memory version while storing tasks in a local `tasks.db` SQLite database.

## Why SQLite?

- **Zero configuration:** SQLite is built into Python (`sqlite3`) and requires no separate database server.
- **Persistent storage:** Tasks survive server restarts, unlike an in-memory list.
- **Direct SQL:** Allows inspecting and querying data directly with standard SQL.

## Database File Location

The database is stored at `tasks.db` in the project root. It is automatically created on first startup along with the `tasks` table and three initial example tasks (only if the table is empty).

## Setup & Run

1. **Clone the repository:**
   ```bash
   git clone https://github.com/SakshiKasat18/flyrank-be-02-database-api.git
   cd flyrank-be-02-database-api
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Start the server:**
   ```bash
   uvicorn main:app --reload
   ```

The API will be available at `http://127.0.0.1:8000`, and Swagger UI at `http://127.0.0.1:8000/docs`.

## Endpoints

| Operation | Method | Endpoint | Purpose |
| :--- | :--- | :--- | :--- |
| Root | `GET` | `/` | API name, version, and endpoints |
| Health | `GET` | `/health` | Health check (`{"status": "ok"}`) |
| List | `GET` | `/tasks` | List all tasks |
| Read | `GET` | `/tasks/{id}` | Get a single task by ID |
| Create | `POST` | `/tasks` | Create a new task |
| Update | `PUT` | `/tasks/{id}` | Update a task's `title` and/or `done` |
| Delete | `DELETE` | `/tasks/{id}` | Delete a task |

## Example SQL Query

```sql
sqlite> SELECT * FROM tasks;
1|Buy groceries|0
2|Read SQLite docs|1
3|Build database-backed CRUD|0
```
