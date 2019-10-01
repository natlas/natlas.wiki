# Redesigning the Screenshots System

## Current
- httpheadshot: <base64 blob>
- httpsheadshot: <base64 blob>
- vncheadshot: <base64 blob>

### Problem Statements
- Base64 blobs can't be cached
- Base64 blobs are being included in every elasticsearch query, slowing things down
- No metadata about the screenshots
- Not easily expandable to more screenshots per host

## Possible Solution
- screenshots: [Screenshot, Screenshot, Screenshot]
- All screenshot paths are relative to a base directory defined in the `natlas-server/config.py`
```
	Screenshot: {
		"path": "/path/on/filesystem/to/image.png",
		"thumb": "/path/on/filesystem/to/image_t.png"
		"port": 80,
		"hostname": "192.168.0.1",
		"service": "http"
	}
```
### Pros
- Image files are cacheable (Browsers won't request the same images many times during one browsing session)
- Image files can be served directly from nginx (Reduced load on flask)
- Image files are smaller than their base64 encoded counterparts (b64 is 33% larger)
- We can make a thumbnail to reduce the overhead even further by only loading full-size images when thumbnails are clicked on. (Full size images are 1400x900, thumbnail would be approximately 250x160, or roughly 3% of the size)
- Separates image data from metadata (makes it easier to search metadata)
	
### Cons
- Rewrite entire screenshot handling in both agent and server
- Requires defining path on disk to store images
- Requires defining file naming convention for images (probably named sha256 of image itself)
- Separates the image data from the metadata
- Requires a mountable datastore of sufficient size (whereas previously we could just rely on the size of the elasticsearch cluster)