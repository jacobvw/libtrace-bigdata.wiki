## Building from source
Required software:
* [Libtrace](https://github.com/LibtraceTeam/libtrace) 
* [Libprotoident](https://github.com/wanduow/libprotoident)
* [Libflowmanager](https://github.com/wanduow/libflowmanager)
* [LibYAML](https://github.com/yaml/libyaml)

Optional software:
* [Libcurl](https://curl.haxx.se/libcurl/) (For InfluxDB output plugin)
* [Librdkafka](https://github.com/edenhill/librdkafka) (For Kafka output plugin)

## Compiling and installing
The following sequence of commands will install libtrace-bigdata on most systems

 ```
    git clone https://github.com/jacobvw/libtrace-bigdata.git  
    cd libtrace-bigdata  
    ./bootstrap  
    ./configure  
    make  
    make install
```

This will install libtrace-bigdata to /usr/local/bin
