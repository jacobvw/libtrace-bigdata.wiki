## Debian / Ubuntu
```
TODO
```


## Building from source
Required software:
* [Libtrace](https://github.com/LibtraceTeam/libtrace) 4.0.1 or greater
* [Libprotoident](https://github.com/wanduow/libprotoident) 2.0.15 or greater (develop branch)
* [Libflowmanager](https://github.com/wanduow/libflowmanager) 3.0.0 or greater
* [LibYAML](https://github.com/yaml/libyaml)
* [Libcurl](https://curl.haxx.se/libcurl/)
* [OpenSSL](https://github.com/openssl/openssl)

Optional software:
* [Librdkafka](https://github.com/edenhill/librdkafka) (For Kafka output plugin)
* [Libmaxminddb](https://github.com/maxmind/libmaxminddb) (For maxmind filter plugin)

### Compiling and installing
The following sequence of commands will install libtrace-bigdata on most systems

 ```
    git clone https://github.com/jacobvw/libtrace-bigdata.git  
    cd libtrace-bigdata  
    ./bootstrap  
    ./configure  
    make  
    make install
```

This will install libtrace-bigdata binary to /usr/local/bin/bigdata and the configuration file to /usr/local/etc/bigdata/config.yaml
