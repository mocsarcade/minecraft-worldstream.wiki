# Configuration
WorldStream can be configured using the `config.yml` file located in `/plugins/WorldStream` within the root of your server. This file will be created when WorldStream is run for the first time.

## Configuration properties
`http-server-enabled`: Default true. If set to false, the HTTP server will not start, and the HTTP API will be unavailable.  
`http-server-port`: Default 80. Specify which port to use for HTTP downloads.  
`websockets-enabled`: Default true. If set to false, the WebSockets streaming server will not start, and streaming will be unavailable.  
`websockets-port`: Default 8080. Specify which port to use for streaming.  
`allow-batch-downloads`: Default true. If set to false, HTTP clients will be able to download only one chunk per HTTP request. Requests for chunk areas and whole worlds will be refused. You might want to set this to false if your server has a very large world, to prevent players being disconnected by lag.  
`announce-batch-downloads`: Default true. When true, any HTTP downloads larger than one chunk will be announced to all players on the server. This is useful if you expect batch downloads to cause lag.  
`announce-streams`: Default true. When true, players will see an announcement whenever a WebSockets client begins streaming the world they're in.  
`cull-covered-blocks`: Default true. When true, any block that is "internal" (covered on all six sides by a solid block) will be culled out of JSON output.  
`verbose-mode`: Default false. Set this to true to see debug messages in the console. You probably want to keep this set to false.