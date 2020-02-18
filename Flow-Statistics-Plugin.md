The Flow statistics plugin exports flow information for each protocol defined in its configuration. The following fields are exported:
* flow_id - Unique flow_id for the flow
* protocol - libprotoident protocol for the flow
* category - libprotoident category for the flow
* type - (flow_start, flow_interval or flow_end)
* start_ts - The starting timestamp for the flow.
* duration - The current duration of the flow.
* ttfb - The time taken to receive the first byte.
* end_ts - The ending timestamp for the flow (only for flow_end type).
* source_ip - source ip address for the flow.
* destination_ip - destination ip address for the flow.
* src_port - source port for the flow.
* dst_port - destination port for the flow.
* in_bytes - number of inbound bytes seen since the last report.
* out_bytes - number of outbound bytes seen since the last report.
* in_bytes_total - total number of inbound bytes seen for the flow.
* out_bytes_total - total number of outbound bytes seen for the flow.
* tls {   
    version - the tls version used.   
    version_text - the tls version text.   
    cipher - the tls cipher used.   
    cipher_text - the tls cipher text.   
    handshake_complete - Did all handshake packets get processed.   
    handshake_finished - Is the TLS handshake finished / Application data has been seen.   
    client {   
      ja3 - the ja3 md5 hash for the client hello.
      supported_ciphers [String list of the client supported ciphers.]   
      certificates [Any certificates sent by the client]
    }   
    server }   
      ja3 - the ja3 md5 hash for the server hello.   
      certificates [Any certificates send by the server]
    }   
  }   

## Configuration Example
```
  # flow statistics
  flow_statistics:
    enabled: 0
    # how often to output results (seconds)
    output_interval: 60
    # protocols to output flow information for. Refer to each Libprotoident
    # (https://github.com/wanduow/libprotoident) plugins for correct names.
    # Use ALL to output flow information for every protocol.
    protocols:
      - HTTP
      - SSH
      - HTTPS
    # protocol categories to output flow information for. Refer to Libprotoident
    # for category names.
    protocol_categories:
      - Remote_Access
    # export tls related fields on tls flows. These include the ja3_md5 hash for
    # the client/server hello messages and the hostname requested in the client
    # hello.
    export_tls: 1
```
## Example Results
The following shows an example series of results generated if the flow statistics plugin is set to monitor the SSH protocol and a single SSH flow is seen.
When the flow starts a result is generated with the "flow_start" type such as:
```
flow_statistics,capture_application=libtrace-bigdata,protocol=SSH,category=Remote_Access flow_id=21588i,type="flow_start",start_ts=1573504065.512558,duration=0.208251,ttfb=0.112,source_ip="xxx.xxx.xxx.xxx",destination_ip="yyy.yyy.yyy.yyy",src_port=38788i,dst_port=22i,in_bytes=0i,out_bytes=41i
```
At periodic intervals as defined by "output_interval" in the plugin configuration a "flow_interval" result will be generated such as:
````
flow_statistics,capture_application=libtrace-bigdata,protocol=SSH,category=Remote_Access flow_id=21585i,type="flow_interval",start_ts=1573504065.512558,duration=60.1943590641,ttfb=0.112,source_ip="xxx.xxx.xxx.xxx",destination_ip="yyy.yyy.yyy.yyy",src_port=38788i,dst_port=22i,in_bytes=663i,out_bytes=1121i
````
And finally when the flow ends a "flow_end" result will be generated:
```
flow_statistics,capture_application=libtrace-bigdata,protocol=SSH,category=Remote_Access flow_id=21585i,type="flow_end",start_ts=1573504065.512558,duration=65.110224,ttfb=0.112,end_ts=1573504130.62,source_ip="xxx.xxx.xxx.xxx",destination_ip="yyy.yyy.yyy.yyy",src_port=38788i,dst_port=22i,in_bytes=1375i,out_bytes=2293i
```
