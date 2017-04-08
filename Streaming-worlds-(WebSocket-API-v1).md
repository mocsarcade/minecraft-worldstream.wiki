# Streaming World Changes with WebSockets
WorldStream uses WebSockets full-duplex communication to stream updates in real time to your client or renderer.  
While streaming, any changes to blocks in the area you're watching, will be sent as WebSockets messages in WorldStream's JSON format (see [JSON API v1](https://github.com/mocsarcade/worldstream/wiki/Output-(JSON-API-v1))).

## Starting a stream
To begin streaming, open a WebSockets connection to your server's IP, using the port number specified in the configuration file (`8080` by default).  
You will receive a welcome message. To begin the stream, your client must send a setup message (see below) to select the area you want to "watch" (receive updates from.) **You will not receive anything until you send an initial setup message.**

## Setup messages
You can send a setup message to the server at any time to change the world or area you are streaming, without closing and reopening a connection. There are four parameters in the setup message body, separated by commas:
* user - A remote username that players on the server will see you by.
* world - The name of the world you want to stream. Use `world` if your server is single-world.
* x (optional) - The X-coordinate of a chunk you want to stream.
* z (optional) - The Z-coordinate of a chunk you want to stream.

### Sample setup messages
`user=WorldStreamer,world=world`  
When X and Z are not specified, you will receive updates for the entire world.  

`user=WorldStreamer,world=lobby,x=0,z=0`  
This user will receive updates for the chunk at `(0, 0)` in the world `lobby`.