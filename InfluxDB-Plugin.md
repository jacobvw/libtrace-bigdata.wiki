The InfluxDB output plugin stores the generated results into a InfluxDB instance
 
## Configuration example:
```
influxdb:
    enabled: 0
    # Enable certificate verification
    ssl_verify_peer: 1
    host: http://127.0.0.1
    port: 8086
    database: dbname
    username: dbusername
    password: dbpassword
```

## Configuration options
### enabled
The enabled configuration option is to enable and disable output to kafka.

### ssl_verify_peer
The ssl_verify_peer configuration option verifies the SSL certificate is valid.

### host
The host configuration option is the address for the InfluxDB REST API. 

### port
The port configuration option is the port for the InfluxDB REST API.

### database
The database configuration option is the database to use.

### username
The username configuration option is the username for the database.

### password
The password configuration option is the password for the database.