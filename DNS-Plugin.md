The DNS plugin captures the DNS request/response packets and exports the following fields from the DNS response packet:
* src_ip - source IP from the original request packet
* dst_ip - destination IP from the original request packet
* protocol - Protocol for the packet, i.e. TCP/UDP
* question_count - number of questions asked
* answer_count - Number of answer records returned
* nameserver_count - Number of nameserver/authority records returned
* additional_count - Number of additional records returned
* rtt - time between the DNS request and response packet
* authoritive_result - Is the result authoritive
* truncated_result - Is the result truncated
* recursion_desired - Is recursion desired
* recursion_available - Is recursive available
* response_code
* opcode  
[ questions (# replaced with the question number)
  * question# - the question asked 
  * question#_type - Type of question asked, i.e. A, CNAME etc.  
]  
[ answers
  * answer#
  * answer#_type  
]  
[ nameservers
  * nameserver#
  * nameserver#_type
]