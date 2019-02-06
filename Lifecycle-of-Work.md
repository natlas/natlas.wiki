This document is current as of 41d917fc6de520f7ded5eb3a3d1e8c4b4a0228e3

## GET /api/getwork
The agent can request work from the server, which returns a payload like so:

```
{
    "type": "nmap",
    "scan_id": "aaaaaaaaaa",
    "target": "127.0.0.1"
}

```

### Agent Standalone mode
When an agent is working in standalone mode, it skips the `/api/getwork` call and instead gets it's work from the command line, either via `--target` or a `--target-file`. For these, it uses the same random scan_id generator that the server uses, but there's no check that the scan_id doesn't already exist in elastic before doing the scan.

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