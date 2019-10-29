The protocol statistics plugin exports the following fields per protocol at periodic intervals
* Number of incoming packets
* Number of outgoing packets
* Number of incoming bytes
* Number of outgoing bytes

Configuration example  
`# protocol statistics module  
  protocol_statistics:  
    enabled: 1  
    # how often to output results in seconds  
    output_interval: 60  
    metrics:  
      - byte_count  
      - packet_count  
      - flow_count  
      - ip_count`  