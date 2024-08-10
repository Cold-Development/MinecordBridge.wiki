# What is MinecordBridge?
![MinecordBridge](https://img.shields.io/badge/Version-v1.0-blue?color=799aca)

**MinecordBridge** is a Minecraft plugin designed to reward players with in-game benefits for boosting your Discord server with Nitro. This integration helps create a cohesive community experience by bridging the gap between your Minecraft server and Discord server.
- You can read the features [here](https://github.com/Cold-Development/MinecordBridge?tab=readme-ov-file#key-features).

# Support
If you need any help with our plugins, including any questions to ask, any bugs to report, or you just want to chat, [join our Discord server](https://discord.colddev.dev)! We offer support through our server, so feel welcome to join if you need any assistance.

# Download & Installation
### How to Install
To install the plugin, [visit our Spigot page](https://www.spigotmc.org/resources/minecordbridge.118797/) and hit the big download button. This will download a jar file. Make sure your server is turned off first, and then put that jar file into your server's /plugins folder. After your server is finished starting up, you should be able to find a MinecordBridge folder in the /plugins/MinecordBridge directory, which contains all of the configuration files and data files for MinecordBridge.

# Dependencies
**MinecordBridge** works as it is out of the box! No dependency required.

## Note
You can use any bot's token you're already running.
In this case you might see sometimes in the console "errors" like:
`[org.javacord.core.util.gateway.DiscordWebSocketAdapter] Websocket closed with reason 'unknown' and code NORMAL (1000) by client!`
or any other message that could have `org.javacord` in it, you can totally ignore it.
Those messages appears if the bot does more things than just bridging your Discord and Minecraft server. _(for example, log messaging on discord, creating voice or text channels)_