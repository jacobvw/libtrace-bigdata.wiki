The HTTP plugin captures the HTTP request/response packets and exports the following fields from the HTTP response packet.

* flow_id
* source_ip
* destination_ip
* request_method
* request_path
* request_headers {   
    HEADER_NAME: HEADER_VALUE   
  }
* response_code
* response_headers {   
    HEADER_NAME: HEADER_VALUE   
  }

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