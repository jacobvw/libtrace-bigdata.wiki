The maxmind filter plugin inserts geographic information for each IP address found within a generated result. The plugin is capable of adding the coordinates (latitude and longitude), the geohash code, the city name and country name.

## Generated fields
The name of the fields generate depends on the name of the IP fields found within each result. 

E.g. If a single IP address is found with the name "source_ip" each generated result name will prepend itself with "source_ip".

source_ip_longitude   
source_ip_latitude   
source_ip_geohash   
source_ip_city   
source_ip_country   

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
## Configuration options
### enabled
Used to enabled or disable the maxmind plugin (0 disabled, 1 enabled) 
### database
The location of the maxmind database to query for geolocation information. Freely available databases can be obtained from https://dev.maxmind.com/geoip/geoip2/geolite2/
### metrics
The metrics to generate:
* coordinates - latitude and longitude.
* geohash - the geohash code for the IP.
* city - the city the IP address belongs to.
* country - the country the IP address belongs to.