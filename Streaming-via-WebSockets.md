# WorldStream WebSockets API v1
WorldStream uses WebSockets full-duplex communication to stream updates in real time to your client or renderer.  
While streaming, any changes to blocks in the area you're watching, will be sent as WebSockets messages in WorldStream's JSON format (see [JSON API v1](https://github.com/mocsarcade/worldstream/wiki/Output-(JSON-API-v1))).

## Starting a stream
To begin streaming, open a WebSockets connection to your server's IP, using the port number specified in the configuration file (`8080` by default).  
You will receive a welcome message. To begin the stream, your client must first specify a world and chunks to add to your watchlist.  
All streamed updates will be in JSON format. To help your client program identify updates versus messages, any message sent to the client that is not a block change will start with the character `>`.

## Client Commands
WebSocket clients can send commands as messages to modify their session parameters.