## Understanding FastAPI architecture

## Phase 1 — Foundations

### Core Concepts
- FastAPI architecture
- Routinga
- HTTP methods
- Request and response lifecycle

### How FastAPI Works (Core Pieces)

Component | Responsibility |
| :--- | :--- |
| **FastAPI** | Main framework for building APIs |
| **Uvicorn** | ASGI server that runs your application |
| **Starlette** | Handles web fundamentals such as routing and middleware |
| **Pydantic** | Validates and manages data using Python type annotations |

### Before understanding what is fastAPI lets understand what is Starlette.

- Starlette gives you the bare essentials to receive a web request and send back a response. It is fast, simple, and does the basic web work.
- FastAPI takes Starlette and adds helpful tools on top of it—like automatic error checking and interactive API docs—so you have to write much less code.




# FastAPI Engineering – Day 1

## 1. Important Engineering Concept

FastAPI is built on **Starlette** and uses **Pydantic** for data validation.

**Uvicorn** is commonly used to serve FastAPI applications.

### Understanding the Technologies

| Technology | Responsibility |
|---|---|
| FastAPI | Python web framework for building APIs |
| Starlette | Provides the underlying ASGI framework |
| Pydantic | Handles data validation and serialization |
| Uvicorn | Runs the FastAPI application as an ASGI server |

---

## 2. Understand the Request Lifecycle

Imagine a user logging into your application.

The following steps explain how a request travels through a FastAPI application.

### Request Lifecycle Steps

1. React sends a POST request.
2. Uvicorn receives the HTTP request.
3. FastAPI identifies the matching route.
4. Pydantic validates the incoming data.
5. Your Python function executes the business logic.
6. FastAPI prepares the response.
7. Uvicorn sends the response to the client.

This is the basic request lifecycle we need to understand when building backend applications.

---

## 3. Your First Hands-On Task

Let's create our first FastAPI project.

**Project Name:** `fastapi-engineering`

### Step 1: Create a Project Directory

Open your terminal and execute:

```bash
mkdir fastapi-engineering
cd fastapi-engineering
```

### Step 2: Create a Virtual Environment

```bash
python -m venv venv
```

### Step 3: Activate the Virtual Environment

**macOS/Linux:**

```bash
source venv/bin/activate
```

**Windows:**

```bash
venv\Scripts\activate
```

### Step 4: Install Dependencies

```bash
pip install fastapi uvicorn
```

### Step 5: Create the Project Structure

```text
fastapi-engineering/
│
├── venv/
│
├── app/
│   └── main.py
│
└── requirements.txt
```

### Step 6: Create Your First FastAPI Application

Open `app/main.py` and add the following code:

```python
from fastapi import FastAPI

app = FastAPI(
    title="FastAPI Engineering",
    description="Learning production-grade backend development",
    version="1.0.0"
)


@app.get("/")
def home():
    return {
        "message": "Welcome to FastAPI Engineering!"
    }


@app.get("/health")
def health_check():
    return {
        "status": "healthy"
    }
```

### Understanding the Code

#### 1. Import FastAPI

```python
from fastapi import FastAPI
```

Imports the FastAPI class from the FastAPI package.

#### 2. Create the Application

```python
app = FastAPI(
    title="FastAPI Engineering",
    description="Learning production-grade backend development",
    version="1.0.0"
)
```

Creates the FastAPI application instance and defines its metadata.

#### 3. Create the Home Route

```python
@app.get("/")
def home():
    return {
        "message": "Welcome to FastAPI Engineering!"
    }
```

- `@app.get("/")` registers a GET endpoint.
- `home()` executes when someone accesses the root URL.
- The function returns a JSON response.

#### 4. Create the Health Check Route

```python
@app.get("/health")
def health_check():
    return {
        "status": "healthy"
    }
```

This endpoint checks whether the application is running and responding.

### Step 7: Save Project Dependencies

Generate the `requirements.txt` file:

```bash
pip freeze > requirements.txt
```

### Step 8: Run the FastAPI Application

Execute the following command from the project root directory:

```bash
uvicorn app.main:app --reload
```

#### Understanding the Command

| Component | Meaning |
|---|---|
| `uvicorn` | Starts the ASGI server |
| `app.main` | Refers to the `main.py` module inside the `app` package |
| `:app` | Refers to the FastAPI application instance |
| `--reload` | Automatically reloads the server when code changes |

### Step 9: Test Your Application

Once the server starts successfully, open your browser and test these URLs.

- http://127.0.0.1:8000/ - Home endpoint
- http://127.0.0.1:8000/health - Health check endpoint
- http://127.0.0.1:8000/docs - Interactive Swagger API documentation

**Expected Home Response:**

```json
{
    "message": "Welcome to FastAPI Engineering!"
}
```

**Expected Health Check Response:**

```json
{
    "status": "healthy"
}
```

The `/docs` endpoint provides an interactive Swagger UI where you can explore and test your API endpoints.

---

## 4. Your First Engineering Assignment

**Important:** Don't copy blindly. Understand what you're writing.

Learn the responsibility of each technology, understand the request lifecycle, and practice creating API endpoints independently.

### Day 1 Knowledge Check

**Total Questions:** 3

### Question 1: What is the responsibility of Uvicorn?

- [ ] A. Validates database queries
- [x] B. Runs the FastAPI application as an ASGI server
- [ ] C. Stores application data
- [ ] D. Creates Python classes

**Correct Answer:** B. Runs the FastAPI application as an ASGI server.

**Explanation:** Uvicorn is the ASGI server that runs your application and handles incoming HTTP connections.

### Question 2: What does `@app.get('/')` represent?

- [ ] A. A Python class
- [ ] B. A database model
- [x] C. A route decorator that registers a GET endpoint
- [ ] D. A middleware

**Correct Answer:** C. A route decorator that registers a GET endpoint.

**Explanation:** The decorator registers a GET endpoint for the root URL (`/`).

### Question 3: What is Pydantic mainly responsible for?

- [x] A. Data validation and serialization
- [ ] B. Running the server
- [ ] C. Managing Git branches
- [ ] D. Creating database tables

**Correct Answer:** A. Data validation and serialization.

**Explanation:** Pydantic validates data against declared Python types and models and supports data serialization.

---

## 5. Day 1 Assignment Results

**Score: 3/3**

**Result:** All questions answered correctly!

### Key Takeaways

By the end of Day 1, you should understand:

- [x] What FastAPI is.
- [x] The relationship between FastAPI and Starlette.
- [x] The responsibility of Pydantic.
- [x] The responsibility of Uvicorn.
- [x] How the FastAPI request lifecycle works.
- [x] How to create a Python virtual environment.
- [x] How to install FastAPI and Uvicorn.
- [x] How to create a basic FastAPI project structure.
- [x] How to create GET API endpoints.
- [x] How to run and test a FastAPI application.
- [x] How to access Swagger API documentation.

---

## 6. Final Day 1 Objective

Your goal is to understand the fundamentals of FastAPI and successfully run your first backend application.

**Remember:** Good backend engineering starts with understanding how requests enter your application, how data gets validated, how business logic executes, and how responses are returned to clients.

**Day 1 Status: Completed – 3/3**
