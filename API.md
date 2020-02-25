Refer to the header files for each API

[Libtrace API](https://research.wand.net.nz/software/libtrace-docs/html/libtrace_8h.html)   
Libtrace bigdata is a libtrace program so libtrace API functions can be used.   

Libtrace trace can be obtained with:   
```libtrace_t *bd_get_trace(bd_bigdata_t *bigdata);```   

Libtrace thread can be obtained with:   
```libtrace_thread_t *bd_get_thread(bd_bigdata_t *bigdata);```

Libtrace packet can be obtained with:   
```libtrace_packet_t *bd_get_packet(bd_bigdata_t *bigdata);```

[Callback API](https://github.com/jacobvw/libtrace-bigdata/blob/master/lib/bigdata_callbacks.h)   
API used to subscribe to any required events. More about events can be found [here](https://github.com/jacobvw/libtrace-bigdata/wiki/Events)

[Flow API](https://github.com/jacobvw/libtrace-bigdata/blob/master/lib/bigdata_flow.h)   
The Flow API is used to get information related to the current packets flow.

[Result API](https://github.com/jacobvw/libtrace-bigdata/blob/master/lib/bigdata_resultset.h)   
The result API is used to generate a result sets and insert results into those sets.

[TLS API](https://github.com/jacobvw/libtrace-bigdata/blob/master/lib/bigdata_tls.h)   
Exposes the TLS information for TLS flows.