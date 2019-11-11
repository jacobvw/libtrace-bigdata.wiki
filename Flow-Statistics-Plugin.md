The Flow statistics plugin exports flow information for each protocol defined in its configuration.

E.g. If the flow statistics plugin is set to monitor the SSH protocol and a SSH flow starts the following result will be generated:
```
flow_statistics,capture_application=libtrace-bigdata,protocol=SSH flow_id=21588i,type="flow_start",start_ts=1573504065.512558,duration=0.208251,source_ip="xxx.xxx.xxx.xxx",destination_ip="yyy.yyy.yyy.yyy",src_port=38788i,dst_port=22i,in_bytes=0i,out_bytes=41i
```

At periodic intervals a flow interval result will be generated such as:
````
flow_statistics,capture_application=libtrace-bigdata,protocol=SSH flow_id=21585i,type="flow_interval",start_ts=1573504065.512558,duration=60.1943590641,source_ip="xxx.xxx.xxx.xxx",destination_ip="yyy.yyy.yyy.yyy",src_port=38788i,dst_port=22i,in_bytes=663i,out_bytes=1121i
````

And finally when the flow ends a flow end result will be generated:
```
flow_statistics,capture_application=libtrace-bigdata,protocol=SSH flow_id=21585i,type="flow_end",start_ts=1573504065.512558,duration=65.110224,end_ts=1573504130.62,source_ip="xxx.xxx.xxx.xxx",destination_ip="yyy.yyy.yyy.yyy",src_port=38788i,dst_port=22i,in_bytes=1375i,out_bytes=2293i
```
