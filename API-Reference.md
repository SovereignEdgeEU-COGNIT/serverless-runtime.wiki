# API Reference

This document provides a detailed reference for the Serverless Runtime API, including its endpoints, core modules, and data models.

---

# Main Application (`app.py`)

The `app.py` file contains the core REST API for the Serverless Runtime. It uses FastAPI to expose endpoints that handle health checks and synchronous function execution.

## Endpoints

### `GET /`

Returns a simple "Hello World" message to indicate that the service is running and responsive. This endpoint is typically used for health checks.

**Request:**
-   **Method:** `GET`
-   **Path:** `/`
-   **Body:** None

**Response (200 OK):**
```json
{
  "message": "Hello World"
}
```

---

### `POST /v1/faas/execute-sync`

Receives and executes a serialized Python function synchronously. The function is executed in an isolated environment, and the result is returned directly in the HTTP response.

**Request:**
-   **Method:** `POST`
-   **Path:** `/v1/faas/execute-sync`
-   **Body:** `ExecRequest`

**Example Request Body:**
```json
{
  "lang": "PY",
  "fc": "gAWV/AEAAAAAAACMF2Nsb3VkcGlja2xlLmNsb3VkcGlja2xllIwOX21ha2VfZnVuY3Rpb26Uk5QoaACMDV9idWlsdGluX3R5cGWUk5SMCENvZGVUeXBllIWUUpQoSwBLAEsASwFLAktDQw5kAWQAbAB9AHwAagFTAJROSwCGlIwGcGFuZGFzlIwLX192ZXJzaW9uX1+UhpRoCoWUjEwvaG9tZS9hYnJvc2EvcmVwb3MvZ2l0aHViLWRldmljZS1ydW50aW1lLXB5L2V4YW1wbGVzL21pbmltYWxfb2ZmbG9hZF9zeW5jLnB5lIwLcGFuZGFzX2Z1bmOUSx1DBAgBBgGUKSl0lFKUfZROTk50lFKUjBxjbG91ZHBpY2tsZS5jbG91ZHBpY2tsZV9mYXN0lIwSX2Z1bmN0aW9uX3NldHN0YXRllJOUaBV9lH2UKIwIX19uYW1lX1+UaA+MDF9fcXVhbG5hbWVfX5RoD4wPX19hbm5vdGF0aW9uc19flH2UjA5fX2t3ZGVmYXVsdHNfX5ROjAxfX2RlZmF1bHRzX1+UTowKX19tb2R1bGVfX5SMCF9fbWFpbl9flIwHX19kb2NfX5ROjAtfX2Nsb3N1cmVfX5ROjBdfY2xvdWRwaWNrbGVfc3VibW9kdWxlc5RdlIwLX19nbG9iYWxzX1+UfZR1hpSGUjAu",
  "fc_hash": "69eb74d492613f0002d615e4e6a9f29579a7f882766cc8b8d8c139f0c3e76094",
  "params": ["gASVBAAAAAAAAACMCGJhc2U2NCOOLg=="]
}
```

**Response:**
-   **Success (200 OK):** `ExecResponse` containing the execution result.
-   **Error (500 Internal Server Error):** `ExecResponse` containing an error message.

**Example Success Response:**
```json
{
  "ret_code": 0,
  "res": "gASVBQAAAABOYS4=",
  "err": null
}
```

**Example Error Response:**
```json
{
  "ret_code": -1,
  "res": null,
  "err": "Traceback (most recent call last):\n  File \"/app/modules/_faas_manager.py\", line 49, in execute_function\n    result = func(*deserialized_params)\nTypeError: unsupported operand type(s) for +: 'int' and 'str'"
}
```

---

# Core Modules

Core modules provide the main logic for function execution, management, and service integration.

## `FaasManager` Class

Handles the entire lifecycle of a function execution request. It deserializes the function and its parameters, executes it, and serializes the result.

### Methods

#### `execute_function(request: ExecRequest) -> ExecResponse`
Orchestrates the synchronous execution of a function.

-   **Parameters:**
    -   `request` (*ExecRequest*): The incoming execution request.
-   **Returns:** *ExecResponse* – An object containing the result or error.

---

## `FunctionManager` Class

Manages the low-level details of function and parameter serialization/deserialization using `cloudpickle` and `base64`.

### Methods

#### `deserialize_function(fc: str) -> Callable`
Deserializes a base64-encoded and cloudpickled function string into a callable Python function.

-   **Parameters:**
    -   `fc` (*str*): The encoded function string.
-   **Returns:** *Callable* – The deserialized Python function.

#### `deserialize_params(params: List[str]) -> list`
Deserializes a list of base64-encoded and cloudpickled parameter strings into a list of Python objects.

-   **Parameters:**
    -   `params` (*List[str]*): The list of encoded parameter strings.
-   **Returns:** *list* – A list of deserialized Python objects.

#### `serialize_result(result: Any) -> str`
Serializes a Python object into a base64-encoded and cloudpickled string.

-   **Parameters:**
    -   `result` (*Any*): The Python object to serialize.
-   **Returns:** *str* – The encoded result string.

---

## `MinioClient` Class

A client for interacting with a MinIO object storage service. This client can be imported and used directly within an offloaded function.

*(For a detailed guide on methods and usage, see the [Interacting with MinIO Tutorial](https://github.com/SovereignEdgeEU-COGNIT/serverless-runtime/wiki/Tutorials#interacting-with-minio-from-an-offloaded-function)).*

### Constructor

```python
MinioClient(endpoint_url: str, access_key: str, secret_key: str)
```

-   **Parameters:**
    -   `endpoint_url` (*str*): The URL of the MinIO service (e.g., `"http://192.168.1.100:9000"`).
    -   `access_key` (*str*): The MinIO access key (username).
    -   `secret_key` (*str*): The MinIO secret key (password).

---

## `CognitLogger` Class

A wrapper around the standard Python logger, configured to produce structured logs. It can be imported and used within an offloaded function to log messages, which will appear in the Serverless Runtime's output.

*(For a detailed guide, see the [Logging from an Offloaded Function Tutorial](https://github.com/SovereignEdgeEU-COGNIT/serverless-runtime/wiki/Tutorials#logging-from-an-offloaded-function)).*

### Example Usage
```python
# Inside an offloaded function
from modules._logger import CognitLogger

cognit_logger = CognitLogger()
cognit_logger.info("This is an informational message from my function.")
cognit_logger.error("An error occurred during processing.")
```

---

# Data Models

These Pydantic models define the structure of the data exchanged with the API.

## `ExecRequest`

Represents the payload for a function execution request.

| Field   | Type        | Description                                                  |
|---------|-------------|--------------------------------------------------------------|
| `lang`    | str         | The programming language of the function (e.g., `"PY"`).     |
| `fc`      | str         | The base64-encoded, cloudpickled function string.            |
| `fc_hash` | str         | A SHA-256 hash of the function code.                         |
| `params`  | List[str]   | A list of base64-encoded, cloudpickled parameter strings.    |

## `ExecResponse`

Represents the response payload after a function has been executed.

| Field      | Type         | Description                                                      |
|------------|--------------|------------------------------------------------------------------|
| `ret_code` | int          | The return code: `0` for success, `-1` for error.                |
| `res`      | str \| None  | The base64-encoded, cloudpickled result if execution succeeded.  |
| `err`      | str \| None  | A string containing the error message or traceback if it failed. |