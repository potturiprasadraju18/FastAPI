# DEGA Backend Engineering
# Chapter: How Uvicorn Listens for HTTP Requests

**Project:** DEGA – Men's Clothing E-commerce Platform  
**Backend:** Python + FastAPI  
**ASGI Server:** Uvicorn  
**Communication Interface:** ASGI  
**Development Environment:** Windows + PowerShell

---

# 1. The Big Picture: What Happens When We Start FastAPI?

We start our backend using:

```powershell
python -m uvicorn app.main:app --reload
```

The terminal displays something similar to:

```text
INFO:     Will watch for changes in these directories
INFO:     Uvicorn running on http://127.0.0.1:8000
INFO:     Started reloader process
INFO:     Started server process
INFO:     Application startup complete.
```

At this point, our application is running and ready to receive HTTP requests.

But several things happened before that message appeared.

### Startup sequence

1. Python starts the Uvicorn package.
2. Uvicorn reads the command-line configuration.
3. Uvicorn imports our FastAPI application from `app.main`.
4. Uvicorn prepares its networking infrastructure.
5. It creates and binds a network socket to the configured host and port.
6. The operating system manages the listening socket and incoming connections.
7. Uvicorn runs its event loop and handles network activity.
8. When an HTTP request arrives, Uvicorn processes it and calls our FastAPI application through ASGI.

**Important:** FastAPI and Uvicorn have different responsibilities.

- FastAPI defines our application and API endpoints.
- Uvicorn runs the application and handles network communication.
- The operating system provides the underlying networking functionality.

---

# 2. Why Didn't We Define the IP Address and Port?

Look at our command:

```powershell
python -m uvicorn app.main:app --reload
```

We didn't provide:

```python
host = "127.0.0.1"
port = 8000
```

So why does Uvicorn display:

```text
http://127.0.0.1:8000
```

The reason is that Uvicorn has default configuration values.

Its defaults are:

```python
host = "127.0.0.1"
port = 8000
```

These are Uvicorn defaults, not FastAPI defaults.

When we don't specify a host or port, Uvicorn uses those default values.

### How can we override the defaults?

We can explicitly provide them in the command.

```powershell
python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 9000
```

Now the server listens on:

```text
http://127.0.0.1:9000
```

We can also use:

```powershell
python -m uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Now Uvicorn listens on all available IPv4 network interfaces.

### Important distinction

| Component | Responsibility |
|---|---|
| Uvicorn | Provides the default host and port configuration. |
| Operating system | Provides the socket and networking functionality. |
| FastAPI | Handles incoming application requests. |

We don't need to configure the host or port inside `main.py` because Uvicorn controls the network listening configuration.

---

# 3. Understanding IP Addresses

Before understanding how Uvicorn listens, we need to understand IP addresses.

An IP address identifies a network interface or destination on a network.

For example:

```text
127.0.0.1
192.168.1.10
10.0.0.5
```

Each address has a different purpose depending on the network configuration.

## 3.1 What is 127.0.0.1?

`127.0.0.1` is the IPv4 loopback address.

It refers to the local computer itself.

It is also commonly called:

- Localhost
- Loopback address

When we visit:

```text
http://127.0.0.1:8000
```

We are asking our own computer to connect to a service listening on port 8000.

The request does not need to travel to another computer over the physical network.

### Example

Our DEGA backend is running on:

```text
127.0.0.1:8000
```

When we open:

```text
http://127.0.0.1:8000/docs
```

Our browser connects to the Uvicorn server running on the same computer.

## 3.2 What is 0.0.0.0?

`0.0.0.0` is a special IPv4 wildcard address used when binding a listening socket.

It tells the server to listen on all available IPv4 interfaces.

Example:

```powershell
python -m uvicorn app.main:app --host 0.0.0.0 --port 8000
```

Suppose our computer has this local network IP:

```text
192.168.1.10
```

With `0.0.0.0`, another device on the same network may be able to access our application through:

```text
http://192.168.1.10:8000
```

This depends on firewall rules and network configuration.

**Important:** `0.0.0.0` is a listening address. We generally don't enter `http://0.0.0.0:8000` into a browser to access the application.

### 127.0.0.1 vs 0.0.0.0

| Address | Meaning |
|---|---|
| 127.0.0.1 | Listen only on the loopback interface. |
| 0.0.0.0 | Listen on all available IPv4 interfaces. |

For local development, `127.0.0.1` is sufficient.

For development where other devices need to access our application, `0.0.0.0` may be appropriate.

---

# 4. Understanding Ports

An IP address identifies the network destination.

But one computer can run many different services simultaneously.

For example:

- FastAPI
- PostgreSQL
- Redis
- React development server
- Other applications

How does the operating system know which application should receive a connection?

This is where ports come in.

A port identifies a particular network service endpoint on a computer.

Think about it like this:

| Real-world concept | Networking concept |
|---|---|
| Building address | IP address |
| Apartment number | Port |
| Person inside the apartment | Running server |
| Visitor arriving | Incoming connection |

### Example: DEGA

Our FastAPI server:

```text
127.0.0.1:8000
```

Our PostgreSQL server:

```text
127.0.0.1:5432
```

These are two different services running on the same computer.

The IP address can be the same, but the port identifies the destination service.

### Why can't we run two servers on the same port?

Normally, two independent processes cannot bind to the same IP address and port combination when using the same socket configuration.

For example, if Uvicorn is already listening on port 8000, starting another Uvicorn instance on the same address and port will generally produce an address-already-in-use error.

We can run the second application on another port:

```powershell
python -m uvicorn app.main:app --port 9000
```

### Common development ports

| Application | Common port |
|---|---:|
| FastAPI / Uvicorn | 8000 |
| React Vite | 5173 |
| PostgreSQL | 5432 |
| Redis | 6379 |
| MySQL | 3306 |

These are common defaults, not mandatory port assignments.

---

# 5. What Is a Network Socket?

Now we reach the important networking concept.

A socket is a communication endpoint that allows applications to send and receive data over a network.

Uvicorn uses sockets to receive incoming network connections.

To understand the idea, consider this simplified Python example:

```python
import socket

server_socket = socket.socket(
    socket.AF_INET,
    socket.SOCK_STREAM
)

server_socket.bind(("127.0.0.1", 8000))

server_socket.listen()

while True:
    connection, address = server_socket.accept()

    print("New connection:", address)
```

**Note:** This is an educational TCP socket example, not Uvicorn's actual source code.

Let's understand every operation.

## 5.1 socket()

```python
server_socket = socket.socket(
    socket.AF_INET,
    socket.SOCK_STREAM
)
```

Creates a socket.

`AF_INET` means IPv4 addressing.

`SOCK_STREAM` means a stream-oriented socket, commonly used with TCP.

## 5.2 bind()

```python
server_socket.bind(("127.0.0.1", 8000))
```

Assigns the socket to:

- IP address: 127.0.0.1
- Port: 8000

Now the socket has a local network address.

## 5.3 listen()

```python
server_socket.listen()
```

Marks the TCP socket as a listening socket.

The operating system can now queue incoming connection requests for this server.

## 5.4 accept()

```python
connection, address = server_socket.accept()
```

Accepts a pending incoming TCP connection.

It returns a new socket for communication with that particular client.

The original listening socket remains available to accept more connections.

### Important

Uvicorn does not simply use this blocking loop to handle all requests.

It uses asynchronous networking and an event loop to coordinate connections and application tasks.

The example only demonstrates the fundamental socket operations.

---

# 6. What Happens Inside the Operating System?

We now understand that Uvicorn creates a socket and binds it to a host and port.

But who actually manages incoming network activity?

The operating system.

The operating system's networking stack handles low-level networking operations.

A simplified sequence:

1. Uvicorn creates a socket.
2. Uvicorn asks the operating system to bind it to an address and port.
3. Uvicorn marks it as a listening socket.
4. The operating system manages incoming TCP connection requests.
5. When a connection is ready, the networking event mechanism notifies Uvicorn.
6. Uvicorn processes the connection and receives data.

This is important because Uvicorn doesn't continuously check the network manually.

It relies on operating-system networking facilities.

---

# 7. What Happens When the Browser Sends a Request?

Suppose we open:

```text
http://127.0.0.1:8000/api/v1/categories/
```

Let's follow the request.

## Step 1: Browser identifies the destination

The browser identifies:

```text
Protocol: HTTP
Host: 127.0.0.1
Port: 8000
Path: /api/v1/categories/
```

## Step 2: Browser establishes a TCP connection

HTTP/1.1 and HTTP/2 generally use TCP as their transport protocol.

The browser establishes a TCP connection to the server.

TCP provides a reliable, ordered byte stream.

For HTTPS, TLS is also involved to provide encryption and authentication.

HTTP/3 is different: it uses QUIC over UDP rather than TCP.

## Step 3: Browser sends the HTTP request

Conceptually, an HTTP/1.1 request may look like:

```http
GET /api/v1/categories/ HTTP/1.1
Host: 127.0.0.1:8000
Accept: application/json
```

The request travels as bytes through the network connection.

## Step 4: Uvicorn receives the data

Uvicorn processes the connection and HTTP protocol data.

It identifies information such as:

- HTTP method
- URL path
- Headers
- Request body, if present

## Step 5: Uvicorn invokes FastAPI through ASGI

This is the bridge between the server and our application.

Uvicorn doesn't need to know about Category models, Product models or our service functions.

It only needs to communicate with the ASGI application.

---

# 8. What Is ASGI?

ASGI stands for:

**Asynchronous Server Gateway Interface**

ASGI defines a standard interface between an asynchronous Python web server and an asynchronous Python web application.

In our project:

- Uvicorn is the ASGI server.
- FastAPI is the ASGI application.

This means Uvicorn and FastAPI can communicate through a common interface.

Other ASGI servers can also run compatible applications, and Uvicorn can run other compatible ASGI applications.

## 8.1 The ASGI application interface

Conceptually, an ASGI application looks like:

```python
async def application(scope, receive, send):
    ...
```

These three arguments are extremely important.

### scope

Contains information about the connection and request.

For HTTP requests, it can include:

- Request type
- HTTP method
- URL path
- Query string
- Headers
- Server information
- Client information

Example conceptually:

```python
scope = {
    "type": "http",
    "method": "GET",
    "path": "/api/v1/categories/",
    "query_string": b"",
}
```

This is an illustrative subset, not a complete ASGI scope.

### receive

An asynchronous callable used to receive ASGI messages.

For HTTP, it is used to receive request-body messages.

For example, a POST request may contain JSON data:

```json
{
    "name": "Oversized T-Shirts",
    "slug": "oversized-t-shirts"
}
```

The application can receive the request body through the `receive` callable.

### send

An asynchronous callable used to send ASGI messages.

The application uses it to send response information back to the server.

For example:

- Response status.
- Response headers.
- Response body.

## 8.2 The communication relationship

```text
Browser
   |
   | HTTP request
   v
Uvicorn
   |
   | ASGI call
   v
FastAPI
   |
   | Routing and endpoint execution
   v
Response
   |
   | ASGI response messages
   v
Uvicorn
   |
   | HTTP response
   v
Browser
```

This is the fundamental relationship between Uvicorn and FastAPI.

---

# 9. What Is an Event Loop?

Uvicorn uses asynchronous I/O to handle network connections efficiently.

To understand this, we need to understand the event loop.

Imagine three users accessing DEGA.

- User A requests categories.
- User B requests products.
- User C requests orders.

All three requests may need database operations.

Suppose User A's database query takes some time.

A server that blocks its only execution thread while waiting cannot use that thread for other work.

An asynchronous event loop can coordinate tasks that are waiting for I/O.

Conceptually:

```text
Request A starts database operation
        |
        v
Request A waits for database response
        |
        v
Event loop can make progress on Request B
        |
        v
Request B waits for another operation
        |
        v
Request A becomes ready
        |
        v
Request A continues
```

This is one reason asynchronous servers can manage many concurrent connections efficiently.

## 9.1 Does this mean every FastAPI function is asynchronous?

No.

We can write:

```python
async def get_products():
    return {"message": "Products"}
```

Or:

```python
def get_products():
    return {"message": "Products"}
```

FastAPI supports both.

Our current DEGA endpoints use regular synchronous `def` functions and synchronous SQLAlchemy database operations.

FastAPI normally executes synchronous endpoint functions in a thread pool so they don't directly block the event-loop thread.

This distinction becomes important when we eventually learn async SQLAlchemy.

---

# 10. Understanding --reload

We start our application using:

```powershell
python -m uvicorn app.main:app --reload
```

What does `--reload` do?

It enables development auto-reloading.

When we modify a Python file, the reloader detects the change and restarts the server process.

For example:

```text
Change router.py
      |
      v
Reloader detects change
      |
      v
Server process restarts
      |
      v
Updated application loads
```

Important:

`--reload` is not responsible for listening to HTTP requests.

The server listens because Uvicorn starts its networking infrastructure.

`--reload` only monitors source files and restarts the development server when needed.

It is intended for development, not production.

---

# 11. Practical Experiments With DEGA

Let's verify what we learned instead of just reading it.

## Experiment 1: Check the default port

Run:

```powershell
python -m uvicorn app.main:app --reload
```

Expected address:

```text
http://127.0.0.1:8000
```

Open:

```text
http://127.0.0.1:8000/docs
```

## Experiment 2: Change the port

Stop the server using:

```text
CTRL + C
```

Run:

```powershell
python -m uvicorn app.main:app --reload --port 9000
```

Expected address:

```text
http://127.0.0.1:9000
```

Open:

```text
http://127.0.0.1:9000/docs
```

## Experiment 3: Check what happens when the port is occupied

Start Uvicorn on port 8000.

Without stopping the first process, open another terminal and try:

```powershell
python -m uvicorn app.main:app --port 8000
```

The second process will normally fail because the address is already in use.

Stop the first process and try port 9000 instead.

## Experiment 4: Understand the listening process

In another PowerShell terminal, run:

```powershell
netstat -ano | findstr :8000
```

You may see something similar to:

```text
TCP    127.0.0.1:8000    0.0.0.0:0    LISTENING    12345
```

This indicates that a process is listening on port 8000.

The final number is the process ID (PID).

You can inspect it using:

```powershell
Get-Process -Id 12345
```

Replace `12345` with the actual PID from your output.

---

# 12. Common Confusions and Their Answers

### Q1. Is FastAPI responsible for opening port 8000?

No. Uvicorn handles the network listening configuration and creates the listening socket.

FastAPI handles application requests.

### Q2. Is 127.0.0.1 the IP address of my internet connection?

No. It is a loopback address that refers to the local computer itself.

### Q3. Why does Uvicorn use port 8000?

Because 8000 is its default port. We can change it using `--port`.

### Q4. Can two FastAPI applications use the same port?

Not normally on the same IP and port combination with the same socket settings. Use different ports or a deliberately configured shared server/proxy arrangement.

### Q5. Does the operating system understand FastAPI routes?

No. The operating system handles networking. FastAPI handles application-level routing.

### Q6. Does Uvicorn understand our category endpoints?

No. Uvicorn handles HTTP communication and calls the ASGI application. FastAPI understands our registered routes.

### Q7. Does --reload make Uvicorn listen?

No. Uvicorn listens regardless of whether `--reload` is enabled. Reloading is a separate development feature.

### Q8. Does an HTTP request immediately execute our Python endpoint?

Not immediately. Uvicorn first receives and processes the HTTP request, then invokes the ASGI application. FastAPI then performs routing, dependency resolution and validation before executing the endpoint.

---

# 13. Complete Request Flow – DEGA

Let's connect every concept.

We start the backend:

```powershell
python -m uvicorn app.main:app --reload
```

Uvicorn:

1. Loads our FastAPI application.
2. Uses its default host `127.0.0.1`.
3. Uses its default port `8000`.
4. Creates and binds a listening socket.
5. Uses the operating system's networking facilities.
6. Runs its asynchronous networking infrastructure.

A browser sends:

```http
GET /api/v1/categories/ HTTP/1.1
```

Then:

```text
Browser
   |
   | HTTP request
   v
Operating System Networking Stack
   |
   | Incoming connection/data
   v
Uvicorn
   |
   | Parses HTTP and prepares ASGI messages
   v
ASGI Interface
   |
   | scope, receive, send
   v
FastAPI Application
   |
   | Matches GET /api/v1/categories/
   v
Catalog Router
   |
   v
get_categories_endpoint()
   |
   v
Service Layer
   |
   v
SQLAlchemy
   |
   v
PostgreSQL
   |
   v
Response travels back
   |
   v
Browser
```

This is the complete mental model of how our DEGA backend receives and processes a request.

---

# 14. Interview Questions

### 1. What is Uvicorn?

Uvicorn is an ASGI server used to run asynchronous Python web applications such as FastAPI.

It handles network connections and HTTP communication and invokes the ASGI application.

### 2. What is the default host and port of Uvicorn?

The default host is `127.0.0.1` and the default port is `8000`.

### 3. What is the difference between 127.0.0.1 and 0.0.0.0?

`127.0.0.1` listens on the loopback interface, whereas `0.0.0.0` tells the server to listen on all available IPv4 interfaces.

### 4. What is a socket?

A socket is a communication endpoint that allows applications to exchange data over a network.

### 5. What is the purpose of bind()?

It assigns a socket to a local IP address and port.

### 6. What is the purpose of listen()?

It marks a TCP socket as a listening socket so the operating system can queue incoming connections.

### 7. What is ASGI?

ASGI is the standard interface between asynchronous Python web servers and Python web applications.

### 8. How does Uvicorn communicate with FastAPI?

Uvicorn invokes the FastAPI ASGI application using the ASGI interface.

### 9. What are scope, receive and send?

- `scope`: Request and connection information.
- `receive`: Receives ASGI messages.
- `send`: Sends ASGI messages.

### 10. What is an event loop?

An event loop coordinates asynchronous tasks and I/O operations so that one task waiting for I/O doesn't necessarily prevent other tasks from making progress.

---

# 15. Final Mental Model

Remember this sequence:

**Uvicorn starts → Reads host and port configuration → Opens a listening socket → Operating system manages incoming network activity → Uvicorn receives HTTP traffic → Uvicorn invokes FastAPI through ASGI → FastAPI finds the route → Endpoint executes → Response travels back.**

If you understand this sequence, you understand what happens before your FastAPI endpoint starts executing.

**The important lesson:** Uvicorn is the server that makes our Python application reachable over HTTP. FastAPI is the framework that decides what our application should do with each request.

---

## Next Chapter

**Understanding ASGI Internals: `scope`, `receive`, and `send`.**

We will explore the actual interface between Uvicorn and FastAPI, inspect an incoming request, and understand how an HTTP response travels back to the browser.
