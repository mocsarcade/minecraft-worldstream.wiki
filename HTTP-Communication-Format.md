# HTTP Requests & Responses

### A note on your server URL
You can connect to the WorldStream HTTP server at the same IP address that you use to connect to the Minecraft server via LAN. The HTTP server runs as long as the Minecraft server is running.

By default, WorldStream uses port 80 for HTTP and WebSocket streams. This can be configured in the config.yml.

**Port 80 will not always work!** If WorldStream complains at startup that the HTTP or WebSockets server failed to start, the first thing you should try is a different port number. **If you have Skype installed, this is almost certain to happen.**

If you use port 80, you will only need the server's IP address to connect (port 80 is assumed for HTTP unless otherwise specified.): `12.34.56.78`

If you use anything other than 80, you must include the port number in your server URL, separated by a colon: `12.34.56.78:90`

### Multi-World support
If you are using a MultiWorld plugin (such as Multiverse-Core), you can download from any world by using the name of that world's folder on your server.

If you are not using multiple worlds, you'll want to use Minecraft's default names: `world`, `world_nether`, and `world_the_end`.

## To download a single chunk
`GET http://<serverURL>/chunk/<worldName>/<x>/<z>` (Do not include <>)

Where worldName is the name of the world, and X and Z are the coordinates of the chunk. A chunk will return the entire Y-axis from bedrock to sky.

## To download an area
`GET http://<serverURL>/area/<worldname>/<x1>/<z1>/<x2>/<z2>`

The range of chunks you download will be the rectangular area from (x1, z1) to (x2, z2).
**Downloading entire areas at once is not recommended, as it may cause performance issues with the server.**

## To download an entire world
`GET http://<serverURL>/world/`

This will return the entire world, including all loaded and unloaded chunks.
**This is HIGHLY not recommended, especially with larger worlds. Download chunks individually if people are on the server.**

## Performance issues with large exports
WorldStream exports areas one chunk at a time. For each chunk, this is a fairly labor-intensive process involving reading and filtering block data. During this process, the server may stop responding briefly. In the case of a single-chunk or small-area export, this will only take a few seconds. However, for larger areas, the server lag will be noticeable and may cause players to disconnect due to timeouts. If you must export a large area in one go, make sure no one is on the server.