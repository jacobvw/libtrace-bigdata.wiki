The maxmind filter plugin inserts geographic information from each IP address found within a generated result. 

## Configuration example:
```
  # The maxmind plugin will insert latitude and longitude coordinates for each
  # IP address inserted into a result set.
  maxmind:
    enabled: 0
    # Location of the maxmind database to use and can be obtained from
    # https://dev.maxmind.com/geoip/geoip2/geolite2/
    database: /etc/bigdata/GeoLite2-City.mmdb
    metrics:
      - coordinates
      - geohash
      - city
      - country
```