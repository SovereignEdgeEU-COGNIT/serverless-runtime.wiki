# Prometheus Monitoring: Checking Function Execution Metrics

This guide explains how to verify and query the Serverless Runtime metrics exported for Prometheus.

## Metrics Endpoint

- The metrics HTTP server is started from `app/main.py` using `prometheus_client.start_http_server`.
- Default port: `9100`.
- Bind address depends on local IP version:
  - IPv4: `0.0.0.0`
  - IPv6: `::`

## Metric Names

Metrics are registered in `app/main.py` by importing objects from `app/api/v1/faas.py`:
- `execution_time_histogram`: Histogram of execution times.
- `input_size_histogram`: Histogram of input payload sizes.
- `function_duration_seconds`: Duration metric (histogram/counter) used for mean calculation.
- `vm_current_function`: Gauge indicating the currently executing function name/label.
- `vm_function_start_timestamp_seconds`: Gauge metric holding start timestamp of the current function execution.
- `vm_is_executing`: Gauge/boolean-style metric indicating if a VM (runtime) is currently executing a function.

These are all registered to a `CollectorRegistry` and served on the metrics endpoint.

## Verify Metrics Are Exposed

1. Start the SR:
   ```bash
   ./app/entrypoint.sh
   ```
   The process initializes and exposes metrics on port `9100`.

2. Check endpoint readiness from the host:
   ```bash
   curl -s http://localhost:9100/metrics | head -n 40
   ```
   If successful, you will see metric headers and samples.

3. If `curl` fails, `app/main.py` runs a health check that logs whether port `9100` is open and if the Prometheus handler responded.

## Useful `curl` Filters

- List only runtime-specific metrics:
  ```bash
  curl -s http://localhost:9100/metrics | grep -E "execution_time_histogram|input_size_histogram|function_duration_seconds|vm_current_function|vm_function_start_timestamp_seconds|vm_is_executing"
  ```

- Inspect histogram buckets for execution time:
  ```bash
  curl -s http://localhost:9100/metrics | grep "execution_time_histogram"
  ```

## Example PromQL Queries

- Average function duration over 5 minutes:
  ```
  rate(function_duration_seconds_sum[5m]) / rate(function_duration_seconds_count[5m])
  ```

- 95th percentile execution time (if `_bucket` series are present for histograms):
  ```
  histogram_quantile(0.95, sum by (le) (rate(execution_time_histogram_bucket[5m])))
  ```

- Current executing function label/value:
  ```
  vm_current_function
  ```

- Is the runtime executing now (0/1):
  ```
  vm_is_executing
  ```

- Time since function started (derived):
  ```
  time() - vm_function_start_timestamp_seconds
  ```

- Input size distribution (percentiles):
  ```
  histogram_quantile(0.90, sum by (le) (rate(input_size_histogram_bucket[5m])))
  ```

## Troubleshooting

- Port check: `app/main.py` attempts to connect to `localhost:9100` and logs warnings if the port is closed or the handler does not respond.
- IPv4/IPv6 binding: The server binds to `0.0.0.0` or `::` based on the resolved local IP; ensure your environment can reach `localhost:9100`.
- Logger integration: Uvicorn logs are routed through `CognitLogger` (`app/modules/_logger.py`), check logs for metric initialization messages.

## Related Files

- Metrics init and server: `app/main.py`
- Metrics definitions/export: `app/api/v1/faas.py`
- Logger: `app/modules/_logger.py`
