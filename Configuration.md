## Configuration Example
```
# host
hostname: hostname

# network interface to capture data on. 
interface: eth0

# number of packet processing threads
threads: 4

# Use local_networks to determine if a packet is inbound or outbound.
# Falls back to trace_get_direction() if disabled.
local_networks_as_direction: 1

local_networks:
  - 192.168.1.0/24

# Enable libtrace HASHER_BIDIRECTIONAL hasher.
# Only enable if you do NOT have another mechanism for assigning packets
# for the same flow to the same Libtrace thread.
enable_bidirectional_hasher: 1

# Enable debug output to stderr
debug: 0
```

Note: A full configuration file is provided inside the example directory [here](https://github.com/jacobvw/libtrace-bigdata/blob/master/examples/config.yaml)