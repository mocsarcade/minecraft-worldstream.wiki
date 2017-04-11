# WorldStream HTTP API v1
WorldStream uses HTTP to send world data over the network to your receiving app.

## Server IP and Port
The default port for WorldStream HTTP is 80. You will need to make sure there is nothing else running on this port- if there is, you must use a different port (see Configuration.)  
If you are using WorldStream on a LAN server, you can connect using the internal IP of the Minecraft server.  

If you are using WorldStream over the Internet, keep in mind that you will need your HTTP port forwarded in the same way port 25565 is forwarded to allow outside connections. This will not be covered here, as it varies by system and network setup.  

## HTTP GET Request API
In these sample requests, we're using `localhost` as the server. We use the query section of an HTTP GET request to specify what to download.

### Downloading a single chunk
`http://localhost/api/v1/get/?world=world&x=0&z=0`  

This will retrieve, in JSON API v1 format, the data for the chunk located at (0, 0) in the world "world".  
You will receive an **Error 404** if the chunk does not exist (has never been generated).

### Downloading a multi-chunk area
`http://localhost/api/v1/get/?world=world&x1=0&z1=0&x2=3&z2=2`

This will retrieve all chunks in the rectangular area between X,Z coordinates (0, 0) and (3, 2) - for a total of 12 chunks.  
Missing or unloaded chunks in the area will be left out. You will not receive a 404 Error from this method.

### Downloading an entire world
`http://localhost/api/v1/get/?world=world`

If the X and Z coordinates are not specified, WorldStream will serve all loaded chunks in the specified world.