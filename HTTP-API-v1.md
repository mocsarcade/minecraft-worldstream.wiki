# WorldStream HTTP API v1
WorldStream uses HTTP to send world data over the network to your receiving app.

## Your Server URL and Port
If you are using WorldStream on a LAN server, you can connect using the internal IP of the Minecraft server.  
WorldStream uses port 80 by default for HTTP and WebSockets. Since this is the default port for HTTP, you will not need to specify a port number on your server's address unless you change it to something other than 80.  
For local connections:  
`127.0.0.1` (when port 80 is used)  
`127.0.0.1:8080` (when a different port- 8080- is used instead)  
If you are using WorldStream over the Internet, keep in mind that you will need your HTTP port forwarded in the same way port 25565 is forwarded to allow outside connections. This will not be covered here, as it varies by system and network setup.

## GET - To download a chunk, chunks, or a world
