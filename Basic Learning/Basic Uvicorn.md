# FastAPI & Uvicorn — Beginner Study Notes

## 1. What is FastAPI?

**FastAPI** is a modern, high-performance Python web framework used to build **APIs** (Application Programming Interfaces) using standard Python type hints. Created by Sebastián Ramírez, it is widely used for backend services, microservices, and AI/LLM endpoints thanks to its speed, clean syntax, and automatic data validation.

### Why Developers Use FastAPI

* **Built on Python Type Hints:** You declare parameter types and data shapes using standard Python annotations (`int`, `str`, `list`, or Pydantic models). Your editor gets strong autocomplete, and FastAPI handles incoming validation and serialization automatically.
* **High Performance:** Built on **Starlette** (for web/ASGI routing) and **Pydantic** (for data validation), FastAPI supports `async` / `await` concurrency and ranks among the fastest Python web frameworks.
* **Automatic Interactive Docs:** FastAPI generates OpenAPI schemas automatically and serves interactive API documentation interfaces (Swagger UI at `/docs` and ReDoc at `/redoc`) so you can test endpoints right in the browser.
* **Data Validation & Serialization:** Request bodies, path parameters, query parameters, and responses are checked against schemas automatically, returning clear error messages when invalid data arrives.
* **Dependency Injection:** A built-in dependency system (`Depends(...)`) makes it clean to share database sessions, authentication checks, configuration, and reusable logic across endpoints.

### Minimal FastAPI Example (`main.py`)

```python
from fastapi import FastAPI

app = FastAPI()


@app.get("/")
async def read_root():
  return {"message": "Hello, FastAPI"}


@app.get("/items/{item_id}")
async def read_item(item_id: int, q: str | None = None):
  return {"item_id": item_id, "q": q}
```

#### How This Works
1. `/items/{item_id}` expects `item_id` to be an integer (`int`) and rejects non-integers automatically.
2. `q` is an optional query parameter (`str | None = None`).
3. Running the app with an ASGI server like **Uvicorn** exposes your routes and interactive documentation.

### Installation & Quick Start

Install FastAPI with standard server extras in a virtual environment:

```bash
pip install "fastapi[standard]"
```

Run your application locally during development with auto-reload:

```bash
fastapi dev main.py
```

### Core FastAPI Concepts

| Concept | Role in FastAPI |
| :--- | :--- |
| **Path & Query Params** | Extracted and type-checked straight from function signatures |
| **Pydantic Models** | Define and validate JSON request/response payloads |
| **ASGI Server (Uvicorn)** | Runs your app and handles async HTTP / WebSocket / streaming traffic |
| **`Depends(...)`** | Injects reusable dependencies like auth, settings, or DB connections |

---

## 2. What is Uvicorn & Why Do We Need It?

**Uvicorn** is an **ASGI** (Asynchronous Server Gateway Interface) web server for Python. You need it because a Python framework like FastAPI defines *what* your application should do when a request arrives, while Uvicorn actually **listens on the network, accepts incoming HTTP/WebSocket connections, and passes those requests to FastAPI**.

### Why FastAPI Cannot Run Alone

FastAPI itself is a web framework, not a raw network server. Without an ASGI server like Uvicorn:
* Nothing is listening on a network port (such as `127.0.0.1:8000`) to receive browser or client requests.
* Raw TCP/HTTP connections and `async` event loops are not managed for your routes.

> **Analogy:** Think of a restaurant—**Uvicorn** is the front-door host and delivery pipeline bringing orders in and handing finished dishes back out, while **FastAPI** is the kitchen logic deciding how each order is prepared.

### Why Uvicorn Specifically?

* **ASGI Support:** Older Python servers (like Gunicorn in default WSGI mode) were built around synchronous request/response cycles. Uvicorn speaks **ASGI**, supporting `async` / `await`, **WebSockets**, and **streaming responses**.
* **High Speed:** Designed for low overhead and high concurrency, often paired with fast event-loop implementations like `uvloop` on Linux/macOS.
* **Built-In Integration:** When you run `fastapi dev main.py` or `fastapi run main.py`, Uvicorn runs your application behind the scenes.

### Running Uvicorn Directly

Assuming your FastAPI instance is inside `main.py` (`app = FastAPI()`):

```bash
uvicorn main:app --reload
```

* `main` — The Python file (`main.py`).
* `app` — The `FastAPI()` instance created inside `main.py`.
* `--reload` — Restarts the server automatically whenever you edit your code *(use only in local development, never in production)*.

### Request Lifecycle Architecture

| Layer | Role | Example |
| :--- | :--- | :--- |
| **Client** | Sends HTTP or WebSocket requests | Browser, mobile app, `curl`, another service |
| **Server (Uvicorn)** | Accepts network connections and runs the ASGI event loop | `uvicorn main:app` |
| **Framework (FastAPI)** | Matches URL routes, validates data, runs your endpoint code | `@app.get("/items/{item_id}")` |
