## Why

Passing search terms directly to elastic query strings is bad. I feel bad. I get like 100000 sentry logs for internal server error related to bad search queries. Also search terms are super long and bad.

## Domain Model
### STRING CONTAINS (case insensitive)
* nmap_data
* script output
* (future) dom_contents

### EXISTS
* port on scan
* ssl cert on scan
* ssl cert on port
* screenshot on scan
* screenshot on port
* script exists on scan
* script exists on port

### EQUALS (case insensitive)
* tag on host
* tag on scan
* ssl cert (and associated fields) on scan
* ssl cert (and associated fields) on port

### GREATER OR LESS THAN
* scan start
* scan stop
* scan submitted
* number of ports open on a scan


## Query DSL
```
screenshot
port:443
port:[443,service=='ssh',script.html_title,script.http_server~='nginx]
port:[80,443] // Weird
ssl.cert.issuer:"Google Trust"
port.count:>50
```
