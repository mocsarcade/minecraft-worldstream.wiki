To use WorldStream, you'll need a Spigot 1.9 server.
See the Spigot/BuildTools Wiki for instructions on how to get this and set it up:
https://www.spigotmc.org/wiki/buildtools/

Installation instructions:
1. Get the Spigot 1.9-R1 JAR file from BuildTools (see above.)  
2. Place it in an empty folder.  
3. From the terminal or command prompt, run the command <code>java -jar Spigot-1.9-R1.0.jar</code> (Or the name of your JAR)  
4. The server will launch and close. Open EULA.txt and set it to true, then run the command again.  
5. Download the WorldStream repository and open it in Eclipse.  
6. Project -> Properties... then add the Spigot 1.9 server JAR to your project's Java Build Path under Libraries.  
7. File -> Export... then export the project as a JAR file (NOT a runnable one.)  
8. Place the resulting JAR file into your server's plugins folder.  
9. Restart your server, and have at it!  