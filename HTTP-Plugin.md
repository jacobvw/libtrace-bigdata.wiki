The HTTP plugin captures the HTTP request/response packets and exports the following fields from the HTTP response packet.

* source_ip
* destination_ip
* request_method
* request_path
* request_HEADERNAME (each request header is prepended with request followed by the header name)
* response_HEADERNAME (each response header is prepended with response followed by the header name)

## Configuration Example:
```
  # HTTP module
  http:
    enabled: 1
    # timeout to flush old requests that have not received a response (seconds)
    timeout_request: 20
    # how often to check for timed out requests with no response (seconds)
    timeout_check: 20
```