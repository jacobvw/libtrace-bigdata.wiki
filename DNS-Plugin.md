The DNS plugin captures the DNS request/response packets and exports the following fields from the DNS response packet:
* src_ip - source IP from the original request packet
* dst_ip - destination IP from the original request packet
* question_count - number of questions asked
* answer_count - Number of answer records returned
* nameserver_count - Number of nameserver/authority records returned
* additional_count - Number of additional records returned
* rtt - time between the DNS request and response packet
* authoritive_result - Is the result authoritive
* truncated_result - Is the result truncated
* recursion_desired - Is recursion desired
* recursion_available - Is recursive available
* [ - Array of questions asked  
    question_name  
    question_class  
    question_type  
  ]  
* [ - Array of answers received  
    answer  
 ]  