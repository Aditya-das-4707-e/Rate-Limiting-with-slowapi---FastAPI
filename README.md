# Rate Limiting with slowapi

A simple FastAPI application demonstrating API rate limiting using [slowapi](https://github.com/laurentS/slowapi). Rate limiting protects APIs from abuse by restricting the number of requests a client can make within a given time window.

## Features

- Rate limits the `/data` endpoint to **5 requests per minute** per client IP
- Custom 429 JSON error response when the limit is exceeded
- Client identification via remote IP address (`get_remote_address`)
- Pluggable key function — easily swap IP-based limiting for API key or user-ID based limiting
- Automatic `Retry-After` header on 429 responses

## Requirements

- Python 3.12+
- Dependencies listed in `requirements.txt` or installed via the included virtual environment (`env/`):
  - `fastapi` — web framework
  - `slowapi` — rate-limiting middleware
  - `uvicorn` — ASGI server

## Installation

```bash
# Clone the repo and navigate to the project directory, then:
pip install -r requirements.txt
```

If using the bundled virtual environment:

```bash
source env/bin/activate
```

## Usage

Run the server with uvicorn:

```bash
uvicorn main:app --reload
```

The API will be available at `http://localhost:8000`.

### Endpoints

| Method | Path   | Description                        | Rate Limit   |
| ------ | ------ | ---------------------------------- | ------------ |
| GET    | `/data` | Returns a success message          | 5 per minute |

### Response Examples

```json
// Success (200 OK)
{ "Message": "Success" }

// Rate limited (429 Too Many Requests)
{ "Details": "Too many requests" }
```

A rate-limited response also includes a `Retry-After` header indicating the number of seconds to wait before retrying.

### Testing the Rate Limit

Use `curl` to quickly verify the rate limiter:

```bash
# Make 5 successful requests
for i in $(seq 1 5); do
  curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8000/data
done

# The 6th request should return 429
curl -s -w "\nHTTP Status: %{http_code}\n" http://localhost:8000/data
```

Expected output (last request):
```
HTTP Status: 429
```

## Project Structure

```
.
├── main.py           # FastAPI application with rate limiting logic
├── requirements.txt  # Python package dependencies
├── env/              # Pre-built Python virtual environment (optional)
└── README.md         # Project documentation
```

## How It Works

1. **Limiter setup** — `slowapi.Limiter` is instantiated with `get_remote_address` as the key function. This extracts the client's IP from the incoming request to identify unique clients.
2. **Attaching to app state** — The limiter is assigned to `app.state.limiter`, which slowapi uses internally to track request counts.
3. **Decorator** — The `@limiter.limit("5/minute")` decorator is stacked **above** the route handler. On every request, slowapi checks the client's current count against the limit.
4. **Window tracking** — slowapi uses an in-memory sliding window. The window resets after the specified duration (1 minute in this case).
5. **Custom exception handler** — When the limit is exceeded, slowapi raises `RateLimitExceeded`. A custom `@app.exception_handler(RateLimitExceeded)` catches it and returns a JSON response with status 429 and a `Retry-After` header.

### Customizing the Rate Limit

Change the limit string in the decorator to adjust the rate:

```python
@limiter.limit("10/minute")   # 10 requests per minute
@limiter.limit("100/hour")    # 100 requests per hour
@limiter.limit("1000/day")    # 1000 requests per day
```

You can also apply limits globally by passing a `default_limits` list to the `Limiter` constructor:

```python
limiter = Limiter(key_func=get_remote_address, default_limits=["10/minute"])
```
