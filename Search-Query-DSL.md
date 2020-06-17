## Why

Passing search terms directly to elastic query strings is bad. I feel bad. I get like 100000 sentry logs for internal server error related to bad search queries. Also search terms are super long and bad.

Two DSLs

Simple DSL - Abstract, easy to use, kinda ambiguous

Advanced DSL - Powerful, verbose, unambiguous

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

### Simple DSL

```
screenshot
port:443
ip:10.0.0.0/8 hostname:*.yahoo.com
port:443 asn:AS31337
port:[80,443] // Weird
ssl.cert.issuer:"Google Trust"
port.count:>50
```

### Advanced DSL

```
port:[443,service=='ssh',script.html_title,script.http_server~='nginx]
```
