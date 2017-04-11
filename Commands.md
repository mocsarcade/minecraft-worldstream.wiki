WorldStream has two commands that can be run from the server console or in-game chat. As usual, commands issued from in-game must be preceded by a `/`, but not when running from the console.  

`/worldstream info`: Displays the current version, and the status of both HTTP and WebSocket endpoints. If there were errors during server startup, this command prints their stacktraces to the server console.  

`/worldstream clients`: Lists all the currently open streaming sessions, their client usernames, and the worlds/chunks they are streaming.