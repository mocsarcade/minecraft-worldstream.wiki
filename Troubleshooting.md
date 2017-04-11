This is a list of commonly encountered problems with WorldStream.

#### I'm trying to download a world, but the HTTP server isn't responding.
This is (most likely) normal behavior. Exporting an entire world in one go takes a **long time** - upwards of 5 minutes for large worlds, which is why we do not recommend it. If you're having issues with large downloads, try doing it one chunk at a time.

#### I get an "HTTP 400 Bad Request" error when downloading an area.  
WorldStream returns this error whenever it is unable to parse a request properly. Double-check the format of your HTTP query for completeness and syntax.

#### I get an "HTTP 404 Not Found" error from a chunk download.
This means the chunk at the X,Z coordinates you specified does not exist. Double-check your world name and coordinates. If you're sure it exists, have someone on the server travel to that area- the chunk may need to be loaded before it can be streamed. Spigot is very inconsistent about this.

#### I get no response from the HTTP Server.  
First, double-check that the HTTP server is enabled in your config file, and that it is running, with the `/worldstream info` command. If it is running, make sure you are using the correct IP and port number. If you're connecting via the Internet, make sure the server's local network has the correct ports forwarded. If the server shows up as "Stopped", see "The HTTP Server fails to start".  

#### The HTTP server fails to start, and shows as "Stopped" in red on the info screen.  
This usually happens when there is already something running on the selected port for HTTP (80 by default). If you have Skype installed, it likes to occupy port 80. Try using a different port number. If that doesn't solve the problem, please report the issue on GitHub.  

#### On startup: java.lang.NoClassDefFoundError: com.sun.net.httpserver.HttpServer.
This means you are running Spigot in a Java environment that does not include the Sun HTTP component library. WorldStream uses an HTTP Server that may not be included in all Java releases. To resolve this, run Spigot using an official Oracle Java JRE.

#### On startup: java.lang.NoClassDefFoundError: org.java_websocket.WebSocket.
You most likely built WorldStream yourself, and did not copy the correct JAR from Maven's `target` folder. Make sure you get the file labeled `jar-with-dependencies`, as the other file does not include the necessary server library to run WebSockets.

#### The WebSocket streaming server fails to start, and shows as "Stopped" in red on the info screen.
This usually happens when there is already something running on the port you chose for streaming (8080 by default). Choose a different port number in your config file.

#### I am not receiving any updates from a WebSockets connection.
After opening the WebSockets connection, you must first send a setup message to specify your username and the area you want to stream. See Streaming via WebSockets for more information on this. If you have already sent a setup message, double-check that it was formatted properly.