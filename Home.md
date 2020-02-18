Libtrace bigdata is a real time passive packet analysis application which can be used to perform network level performance monitoring of your applications.   

Libtrace bigdata will group individual packet together into a flow and automatically determine the protocol for that flow. Generated results can be exported to a range of data storage or streaming applications such as InfluxDB, Kafka and Elasticsearch.    

Libtrace bigdata comes with a range of pre-built input plugins, filtering plugins and output plugins which will satisfy most users needs. Libtrace bigdata is a event driven application and provides an extensive API for custom plugin development.    
 
## User documentation
[Installation](https://github.com/jacobvw/libtrace-bigdata/wiki/Installation)  
[Configuration](https://github.com/jacobvw/libtrace-bigdata/wiki/Configuration) 
   
 **Input plugins**  
[Protocol Statistics](https://github.com/jacobvw/libtrace-bigdata/wiki/Protocol-Statistics-Plugin)  
[DNS](https://github.com/jacobvw/libtrace-bigdata/wiki/DNS-Plugin)  
[Flow Statistics](https://github.com/jacobvw/libtrace-bigdata/wiki/Flow-Statistics-Plugin)   
[HTTP](https://github.com/jacobvw/libtrace-bigdata/wiki/http-plugin)   
[BGP](https://github.com/jacobvw/libtrace-bigdata/wiki/bgp-plugin)   

 **Filter plugins**   
[Maxmind](https://github.com/jacobvw/libtrace-bigdata/wiki/Maxmind-Plugin)   
[JA3](https://github.com/jacobvw/libtrace-bigdata/wiki/JA3-Plugin)   

**Output plugins**  
[InfluxDB](https://github.com/jacobvw/libtrace-bigdata/wiki/InfluxDB-Plugin)  
[Kafka](https://github.com/jacobvw/libtrace-bigdata/wiki/Kafka-Plugin)  
[Elasticsearch](https://github.com/jacobvw/libtrace-bigdata/wiki/Elasticsearch-Plugin)

## Developer documentation
[Creating Plugins](https://github.com/jacobvw/libtrace-bigdata/wiki/Creating-Plugins)  
[Available Events](https://github.com/jacobvw/libtrace-bigdata/wiki/Events)   

[Tutorial 1](https://github.com/jacobvw/libtrace-bigdata/wiki/Tutorial---Create-a-plugin-to-count-the-number-of-packets-observed-every-x-seconds) - Count the number of packets observed every X seconds