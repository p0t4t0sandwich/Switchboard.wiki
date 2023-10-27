Config can be found under: `<plugins/config>/TaterComms/tatercomms.config.yml`

## Server

`name` - The name of the server that'll match the corresponding channel under `discord.channels`.

`usingProxy` - Whether you're using a BungeeCord/Velocity proxy, this will allow TaterComms to send some events via proxy plugin messages.

`globalChatEnabledByDefault` - Whether global chat across all channels should be enabled by default.

```yaml
# ServerName for standalone servers (Bukkit, Fabric, or Forge)
# Proxies will use the server names defined in the config
server:
  name: "serverName"
  # Weather the plugin is running in a proxy network
  # Set this to true on both ends to enable plugin messaging for some events (player advancements, death messages, etc.)
  usingProxy: false
  # Weather global chat should be the default chat channel for players
  globalChatEnabledByDefault: false
```

## Discord

`enabled` - Whether Discord functionality is enabled.

`token` - The Discord bot token.

`inviteUrl` - The invite URL for the Discord server, players can get this by running `/discord` in-game.

`channels` - The `server name` <-> `Discord channel` mappings that the bot will use to route messages accordingly.

```yaml
# Discord bot configuration
# You only need one of these per server network, assuming you're running a primary proxy/socket to handle chats
# If you're running a standalone server, or this is the main server/proxy in your network, set primary to true and set the channel mappings accordingly
discord:
  enabled: true
  token: ""
  inviteUrl: "&6Join our Discord: &ahttps://discord.gg/yourInvite"

  # Server to Discord Channel mapping
  channels:
    # in the format of serverName: guildID/channelId
    global: "123456789012345678/123456789012345678"
    serverName: "123456789012345678/123456789012345678"
```

## Formatting

`enabled` - Wheather TaterComms should handle the server's chat formatting.

`passthrough` - When formatting is enabled on a proxy, these servers will be skipped and allow the chat to be sent down to the backend server.

### Chat

Configuration section for player messages and different game events using placeholders.

`advancement` - Formatting for the in-game player advancement event.

`death` - Formatting for the in-game player death event.

`login` - Formatting for player join/login messages.

`logout` - Formatting for player quit/logout messages.

`serverStarted` - Formatting for server started messages.

`serverStopped` - Formatting for server stopped messages.

`discord` - Formatting for messages sent to the MC server via Discord. 

`global` - Formatting for global chat messages.

`local` - Formatting for local chat messages on the player's current server.

`remote` - Formatting for remote servers sending messages over TCP sockets.

```yaml
# Formatting for server messages
formatting:
  # Whether TaterComms should handle chat formatting
  enabled: false
  # Allow specific servers to bypass chat formatting
  # The backend server will handle all the chat formatting
  passthrough:
    - example1
    - example2
  chat:
    # Common placeholders for player events/messages:
    #   %player% - Player name
    #   %displayname% - Player display name
    #   %message% - Message
    #   %server% - Server name
    #   %prefix% - Player prefix
    #   %suffix% - Player suffix

    # Player advancement messages
    #   %advancement% - Advancement name
    advancement: "%displayname% has made the advancement [%advancement%]"
    # Player death messages
    #   %deathmessage% - Death message
    death: "%deathmessage%"
    # Player login messages
    login: "%displayname% joined the game"
    # Player logout messages
    logout: "%displayname% left the game"

    # Server start message
    serverStarted: "**Server Started**"
    # Server stop message
    serverStopped: "**Server Stopped**"

    # Formatting for messages coming from Discord
    discord: "&9[D]&r %displayname% >> %message%"

    # Message formatting for each type of chat
    #   %message% - Message
    # Global chat formatting
    global: "&a[G]&r %displayname% >> %message%"
    # Local chat formatting
    local: "&e[L]&r %displayname% >> %message%"
    # Remote chat formatting
    remote: "&4[%server%]&r %displayname% >> %message%"
```

## Remote

`enabled` - Whether remote TCP sockets should be used to pass events and messages.

`primary` - Whether the current server is the main TCP receiver for all the remote events and messages (should also be the server/proxy in control of the Discord bot).

`host` - The IP address of the primary server.

`port` - The port that the TCP sockets should use on the primary server.

`secret` - The secret used to encode the messages, this needs to be the same across all servers, otherwise the messages cannot be read.

```yaml
# Remote TCP socket configuration (for servers that you can't run behind a proxy)
# Fun fact: if you're having issues running Forge 1.13+ behind a proxy, check out Ambassador: https://github.com/adde0109/Ambassador
# Short explanation: The 1.13 update changed the way that Forge initializes and syncs mod/datapack data with the server, this causes issues with the way that the proxy works
remote:
  enabled: false
  primary: false
  host: 127.0.0.1
  port: 5483
  secret: ""
```