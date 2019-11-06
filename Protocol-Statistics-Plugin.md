The protocol statistics plugin exports the following fields per protocol at periodic intervals as defined by its configuration
* protocol - Protocol that applies to the result
* in_packets - Number of incoming packets seen
* out_packets - Number of outgoing packets seen
* in_bytes - Number of incoming bytes seen
* out_bytes - Number of outgoing bytes seen
* count_esrc_ips - Number of unique external source IPs seen
* count_edst_ips - Number of unique external destinations IPs seen
* count_isrc_ips - Number of unique internal source IPs seen
* count_idst_ips - Number of unique internal destination IPs seen
* count_flows - Number of active flows
* internal - The time period in seconds for capture 

Refer to [Libprotoident](https://github.com/wanduow/libprotoident/wiki) for a list of supported protocols.

Configuration example:  

protocol_statistics:  
&nbsp;&nbsp;enabled: 1  
&nbsp;&nbsp;# how often to output results in seconds  
&nbsp;&nbsp;output_interval: 60  
&nbsp;&nbsp;metrics:  
&nbsp;&nbsp;&nbsp;&nbsp;- byte_count  
&nbsp;&nbsp;&nbsp;&nbsp;- packet_count  
&nbsp;&nbsp;&nbsp;&nbsp;- flow_count  
&nbsp;&nbsp;&nbsp;&nbsp;- ip_count  
