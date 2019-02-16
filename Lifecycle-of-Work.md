This document is current as of release v0.5.0

## GET /api/natlas-services
The agent, on initial startup, will fetch the current version of the service database from the server. This defines what ports to scan and what those services map to. It also stores a hash of this value and compares it against future work requests in order to detect when it needs to fetch a new version of the service database. This request returns a payload like this:

```
{
    "id": 1,
    "sha256": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
    "services": "http\t80/tcp\ntelnet\t23/tcp\nhttps\t443/tcp\nftp\t21/tcp\nssh\t22/tcp\nsmtp\t25/tcp"
}
```

## GET /api/getwork
The agent can request work from the server, which returns a payload like so:

```
{
    "type": "nmap",
    "scan_id": "aaaaaaaaaa",
    "target": "127.0.0.1",
    "services_hash": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
    "agent_config": {
        "id": "1",
        "versionDetection": true,
        "osDetection": true,
        "defaultScripts": true,
        "onlyOpens": true,
        "scanTimeout": 300,
        "webScreenshots": true,
        "vncScreenshots": true
    }
}

```

### Agent Standalone mode
When an agent is working in standalone mode, it skips the `/api/getwork` call and instead gets it's work from the command line, either via `--target` or a `--target-file`. For these, it uses the same random scan_id generator that the server uses, but there's no check that the scan_id doesn't already exist in elastic before doing the scan. With the addition of server configurable agent options, when running in standalone mode we simply run with all options enabled.

## /api/submit
Once the agent has done it's job, it prepares to send the data back to the server, which looks like this:

```
{
    "scan_id": "aaaaaaaaaa",
    "nmap_data": "some nmap data...",
    "xml_data": "big xml data...",
    "gnmap_data": "small gnmap data...", 
    "httpheadshot": "base64blob1", 
    "httpsheadshot": "base64blob2",
    "vncheadshot": "base64blob3",
}
```
### Server post-processing
Once the server gets a submission, it parses out some additional information before inserting it into elastic:

```
{
    "ip": "127.0.0.1",
    "hostname": "secretdomain.local",
    "scan_id": "aaaaaaaaaa",
    "ports": "80, 443, 8080",
    "ctime": "datetime.utcnow()",
    "nmap_data": "some nmap data...",
    "xml_data": "big xml data...",
    "gnmap_data": "small gnmap data...", 
    "httpheadshot": "base64blob1", 
    "httpsheadshot": "base64blob2",
    "vncheadshot": "base64blob3",
}
```