This is a list of commonly encountered problems with WorldStream.

**Problem:** I get an "HTTP 400 Bad Request" error when downloading an area.
**Solution:** WorldStream returns this error whenever it is unable to parse a request properly. Double-check the format of your HTTP query for completeness and syntax.

**Problem:** I get no response from the HTTP Server.
**Solution:** First, double-check that the HTTP server is enabled in your config file, and that it is running, with the `/worldstream info` command. If it is running, make sure you are using the correct IP and port number. If you're connecting via the Internet, make sure the server's local network has the correct ports forwarded.