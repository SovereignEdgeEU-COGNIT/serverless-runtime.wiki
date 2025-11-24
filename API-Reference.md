# API Reference: Main Application (`app.py`)

The main application (`app.py`) serves as the entry point for the Serverless Runtime. It initializes the FastAPI web server and exposes the endpoints required to receive and execute offloaded functions.

---

## **Endpoint: `/`**

A simple health check endpoint to verify that the Serverless Runtime is up and running.

-   **Method**: `GET`
-   **Path**: `/`

### Response

-   **Status Code**: `200 OK`
-   **Body**: A plain string confirming the service is active.

**Example Response:**
```json
"Serverless Runtime is running"
```

---

## **Endpoint: `/v1/faas/execute-sync`**

This is the primary endpoint for executing a function synchronously. It receives a serialized function, executes it, and returns the result directly in the HTTP response.

-   **Method**: `POST`
-   **Path**: `/v1/faas/execute-sync`

### Request Body

The request body must be a JSON object conforming to the `ExecRequest` model.

| Field   | Type   | Description                                                                                             | Required |
|---------|--------|---------------------------------------------------------------------------------------------------------|----------|
| `lang`  | string | The programming language of the function. Currently, only `"PY"` (Python) is supported.                   | Yes      |
| `fc`    | string | The Base64-encoded, cloudpickled representation of the Python function to be executed.                  | Yes      |
| `params`| list   | A list of parameters to pass to the function. Each parameter must also be a Base64-encoded string.       | Yes      |

**Example Request Body:**
```json
{
  "lang": "PY",
  "fc": "gAWV/AEAAAAAAACMF2Nsb3VkcGlja2xlLmNsb3VkcGlja2xllIwOX21ha2VfZnVuY3Rpb26Uk5QoaACMDV9idWlsdGluX3R5cGWUk5SMCENvZGVUeXBllIWUUpQoSwBLAEsASwFLAksDQwZkAWQAfABqAVMApE5LBIaUjANhZGSGjAhDAAEBCQGUKSl0lFKUfZROTk50lFKUjBxjbG91ZHBpY2tsZS5jbG91ZHBpY2tsZV9mYXN0lIwSX2Z1bmN0aW9uX3NldHN0YXRllJOUaAV9lH2UKIwIX19uYW1lX1+UA4wMX19xdWFsbmFtZV9flAO MD19fYW5ub3RhdGlvbnNfX5R9lIwPX19kZWZhdWx0c19flE6MDpfX2t3ZGVmYXVsdHNfX5ROjApfX21vZHVsZV9flIwIX19tYWluX1+UjAdfX2RvY19flE6MC19fY2xvc3VyZV9flE6jB19fZ2xvYmFsc19flH2UdYaUhZSMAC4=",
  "params": [
    "gAWVCAAAAAAAAACMCWludF9mbG9hdJSMATGUhpQu",
    "gAWVCAAAAAAAAACMCWludF9mbG9hdJSMATGUhpQu"
  ]
}
```

### Response

The response is a JSON object conforming to the `ExecResponse` model.

-   **Success (Status Code `200 OK`)**: The function executed successfully.
    | Field      | Type   | Description                                          |
    |------------|--------|------------------------------------------------------|
    | `ret_code` | int    | The return code. `0` indicates success.              |
    | `res`      | string | The Base64-encoded, cloudpickled result of the function. |
    | `err`      | string | `null` or an empty string.                           |

-   **Failure (Status Code `500 Internal Server Error`)**: An error occurred during function execution.
    | Field      | Type   | Description                                          |
    |------------|--------|------------------------------------------------------|
    | `ret_code` | int    | The return code. `-1` indicates an error.            |
    | `res`      | string | `null` or an empty string.                           |
    | `err`      | string | A description of the error that occurred.            |

**Example Success Response:**
```json
{
  "ret_code": 0,
  "res": "gAWVCgAAAAAAAACMCWludF9mbG9hdJSMATGUhpQu",
  "err": null
}
```

**Example Error Response:**
```json
{
  "ret_code": -1,
  "res": null,
  "err": "TypeError: unsupported operand type(s) for +: 'int' and 'str'"
}
```