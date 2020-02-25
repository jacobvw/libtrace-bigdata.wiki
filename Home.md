Libtrace bigdata is a real time passive packet analysis application that is used with data visualization engines such as Kibana and Grafana to gain insights on the usage patterns and performance of a network and its applications.

Libtrace bigdata works by capturing packets from a capture point and passing each packet through flow, protocol and TLS decoders to form a result.    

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
[API](https://github.com/jacobvw/libtrace-bigdata/wiki/API)

[Tutorial 1](https://github.com/jacobvw/libtrace-bigdata/wiki/Tutorial---Create-a-plugin-to-count-the-number-of-packets-observed-every-x-seconds) - Count the number of packets observed every X seconds