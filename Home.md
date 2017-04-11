# WorldStream

WorldStream is a utility plugin for streaming Minecraft world data, in JSON format, to external clients. It provides two additional services from your Spigot multiplayer server:  
* An HTTP endpoint, which allows you to retrieve the contents of chunks, chunk areas, or entire worlds.
* A WebSocket server endpoint, which allows remote clients to receive changes to the world in real-time.

Combined with a client application and custom texture packs, WorldStream allows game designers to effectively use Minecraft as a collaborative, real-time level editor.

### Libraries & Licenses
WorldStream uses the [Oracle HTTP Server](https://docs.oracle.com/javase/8/docs/jre/api/net/httpserver/spec/com/sun/net/httpserver/HttpServer.html) library for serving HTTP requests, and the [Java-Websockets API by TooTallNate](https://github.com/TooTallNate/Java-WebSocket) for serving WebSockets connections. It is built for the [Spigot Minecraft Server API](https://www.spigotmc.org/) and runs on any Spigot-enabled modded Minecraft server.  

For more information, see the LICENSE.txt file.