# WorldStream

WorldStream is a utility plugin for streaming Minecraft world data, in JSON format, to external clients. It provides two additional services from your Spigot multiplayer server:  
* An HTTP endpoint, which allows you to retrieve the contents of chunks, chunk areas, or entire worlds.
* A WebSocket server endpoint, which allows remote clients to receive changes to the world in real-time.

Combined with a client application and custom texture packs, WorldStream allows game designers to effectively use Minecraft as a collaborative, real-time level editor.