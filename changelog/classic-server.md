# 1.2
This server version is based on 0.0.16a_02. It uses the [classic server protocol](../server-protocols/classic.md).

## Additions
### General
**Server properties**
- A `server.properties` file is generated when the jar is run.
- The file contains a comment that says "Minecraft server properties" as well as the current date and time.
- The file contains several properties which can be changed to configure the server.

| Property | Default value | Notes |
| --- | --- | --- |
| `server-name` | Minecraft Server | gets shown to players when they join |
| `motd` | Welcome to my Minecraft Server! | gets shown to players when they join |
| `port` | 25565 | |
| `max-players` | 16 | Maximum number of players that can be on the server at once. Gets clamped between 1 and 32. |
| `public` | true | |

**Admins**
- An empty `admins.txt` file is generated when the jar is run.
- Usernames added to the file become admins, which have the ability to use commands.

**Heartbeat**
- Is sent to http://www.minecraft.net/heartbeat.jsp every 600 ticks.
- Contains the string `name=` + server name + `&users=` + number of online players + `&max=` + max player slots + `&public=` + public boolean + `&port=` + server port.

### Commands
- Any chat message starting with "/" is considered a command.
- A non-admin player attempting to use a command will be told "You're not a server admin!" in the chat.
- Attempting to use a non-existant command will be told "Unknown command!" in the chat.
- Commands are followed by arguments separated by spaces. Adding more arguments than necessary has no effect. Adding fewer results in the user being kicked due to an exception.
- All commands that take a player's username as an argument are case insensitive.
  - If multiple player have the same username if case is ignored, all are going to be affected.

| Command | # of arguments | Description |
| --- | :---: | --- |
| `/ban` | 1 | Kicks the player with the specified username with the message "You were banned" and adds their username to `banned.txt`. Other players will see username + " got banned!" in the chat. |
| `/kick` | 1 | Kicks the player with the specified username with the message "You were kicked". Other players will se username + " got kicked from the server" in the chat. |
| `/banip` | 1 | Kicks the player with the specified username with the message "You were banned" and adds their ip to `banned-ip.txt`. Other players will see username + " got banned!" in the chat. |
| `/unban` | 1 | Removes the specified username from `banned.txt`. |
| `/op` | 1 | Adds the specified username to `admins.txt` and sends the player the message "You're now op!" |
| `/deop` | 1 | Removes the specified username from `admins.txt` and sends the player the message "You're no longer op!" |
| `/broadcast` | N/A | Sends the entire message sans "/broadcast " to the chat of every player as a system message. |
| `/say` | N/A | Sends the entire message sans "/say " to the chat of every player as a system message. |

## Changes
### Gameplay
- All newly created worlds have the dimensions of 256x64x256 and "--" as the creator.
  - This discontinues 128x64x128 and 512x64x512 worlds as well as worlds with creator other that "--".☆
- Worlds are no longer saved online. Instead worlds are saved in a "server_level.dat" file.
  - The world is saved immeditely after loading, 1 tick after it is loaded, and subsequently every 1200 ticks.
- There are currently no protections against hacked packets. If a hacked client is used it's possible to place any valid block ID.★
  - This can be used to obtain unbreakable; water, calmWater, lava, calmLava, goldOre, ironOre or coal ore in an unnatural position; grass somewhere below goldOre, ironOre, coalOre, or floating sand or gravel, or below Y 5 at least 3 blocks below a ring of goldOre, ironOre, coalOre, or floating sand or gravel; a pocket of water below Y 29 surrounded on the sides and top by goldOre, ironOre, coalOre, or block ID `00` below sand or gravel; or a configuration of grass, goldOre, ironOre, coalOre, or floating sand or gravel that doesn't naturally generate on any world seed.★
    - Floating sand or gravel cannot be created using this method, instead existing floating sand or gravel blocks (created for example by natural generation) have to be used.
  - This cannot be used to place block ID `00` at the world edge between the ground and water levels.
  - The hacked client can be substituted for a vanilla client using [protocol mismatch](../complex-methods/protocol-mismatch.md).★
- Due to various server changes, more extreme world sizes can be loaded without issue.
  - Worlds can be loaded as long as they meet the following criteria (this assumes the length of the blocks array being the theoretical maximum of 2147483645, shorter arrays constrict world sizes more):
    - $`width * height`$ is between 0 and 2147483645 when cast to an int.
    - at least one of the following is true:
      - $`width`$ or $`height`$ is at most 0.
      - $`width * height`$ is at most 2147483645 and $`depth`$ is at most 1.
      - $`width * height * depth`$ is at most 2147483645.
      - $`width * height`$ is at most 2147483645 and $`width * height * depth`$ and $`width * height * (depth - 1)`$ are both between 0 and 2147483645 when cast to an int.
        - This also assumes that blocks on the "topmost" layer of the world are all solid. If any of them isn't the requirements become more constrained.
    - Unless $`width`$ or $`height`$ are both at least 2, worlds can be loaded only if the spawn point isn't set to 0,0,0
  - Additionally extreme world sizes may experience issues due to random ticks, though technically this does not prevent the world from being loaded, since the world is first saved before any in-game ticks occur.
    - If either $`width`$ or $`height`$ are at least 1073741825, the game gets stuck in an infinite loop.
    - If $`width * height * depth`$ is more than the length of the blocks array, or if $`width`$, $`height`$, or $`depth`$ are less than 1, the world may crash from random ticks unless the product is at most 0 when cast to an int.
      - Some such combinations of world dimensions don't crash, though the exact set depends on the length of the blocks array.

### General
- The game no longer runs as an applet.
- Class files are now compiled using Java 6 instead of Java 5.

**Logging**
- Added proper logging
- Entries consists of a 3 character string indicating its level, the time, and the message itself separated by "  ".
  - Severe entries begin with "***".
  - Warning entries begin with "  !".
  - All other entries begin with "   ".

## Removals
- Removed the NetworkPlayer, Particle, Player and Zombie entities.
- Removed rendering code.
- Removed all textures.
- Removed online level saving.
- Removed player controls.
- Removed code for converting worlds from the [pre-classic save format](../save-formats/block-byte-array.md)
  - Attempting to load such a world, will result in a new world being generated instead.
- Removed the `MOJANG_C.DSA` and `MOJANG_C.SF` files.
- Removed all the signatures from the `MANIFEST.MF` file.

# 1.3
## Additions
### Commands
- Added the `/setspawn` command.
  - Using it sets the world's spawn to the user's server-side position.
  - During the conversion of the user's yRot from a single byte to degrees, the angle is multiplied by 320 instead of 360, causing the rotSpawn to be set incorrectly.

### General
- Added protections against cheated player action packets. When the server receives a packet it deems cheated, the offending client will be kicked with the message "Cheat detected: " + reason.
  - Packets with the block being more than 8 blocks away from the feet of the player are considered cheated with the reason "Distance".
    - Additionally "Distance: " + the distance is printed to the log.
  - Packets with the block type not being one that can normally be placed are considered cheated with the reason "Tile type".
- If the server does not receive a `00` packet within 5 seconds of a client connecting, they will now be kicked with the message "You need to log in!".
- Added `players.txt`, which lists the usernames of all players currently connected to the server.
- Added the `verify-names` server property.
  - When clients attempt to join the server the second string in the `00` packet is compared to the MD5 hash of their username prepended with a salt. If they are not equal they get kicked with the message "Illegal name."
  - When the server starts the salt is set to a random long. The salt is included in a heartbeat.

## Changes
### Commands
- The `/banip` command can now be provided an ip instead of requiring a username.
  - The ip can be provided with or without a leading "/".
- Changed the chat message from username + " got banned" to list of usernames + " got ip banned".
  - Erroneously the usernames are not separated by ", ", instead the ", " is prepended before the list of usernames.

### General
**Heartbeat**
- Heartbeats are now sent every 900 ticks instead of every 600 ticks.
- Added "salt" and "version" parameters to the heartbeat.
  - The value of version is the server's protocol version number, which is currently 4.
- Failing to assemble a heartbeat now throws a RuntimeException instead of being logged as severe.
- Failing to send a heartbeat is now considered severe instead of a warning.
- After receiving a new response to a heartbeat the following happens:
  - "To connect directly to this server, surf to: " + response is added to the log as info.
  - The response is added to a new `externalurl.txt` file.
  - "(This is also in externalurl.txt)" is added to the log as info.

**Miscellaneous**
- Changed the protocol version number to 4.
- A single IP can now only join the server on a maximum of 2 clients at once. Attempting to join with a third kicks them with the message "Too many connection!".
- It's no longer possible for two client to join the server if their username are identical aside from their cases. Attempting to do so kick them with the message "You logged in from another computer.".
- Connections that have weren't allowed to join stay connected to the server for 100 ticks instead of 40 ticks.
- If no `server_level.dat` is found when starting the server the warning "No level file found. Generating a new level" is now logged.

# 1.4-1327
## Additions
### Commands
- Added the `/teleport` command.
  - Teleports the user to the position of the player whose username matches the argument.
  - If no such player is found the user receives the message "No such player".

### General
**Cheat detection**
- Added checks to prevent strings containing C0 control characters and characters outside the Basic Latin block, as the latter would crash clients trying to render them.
  - Players with invalid characters in their name get kicked when trying to join with the reason "Cheat detected: Bad name!".
    - Due to a missing return statement if the client sent a chat packet (`0D`) quickly enough, the chat message is sent to every client including the invalid username, crashing vanilla clients.
  - Players attempting to send a chat message containing invalid characters get kicked with the reason "Cheat detected: Bad chat message!".
- Player action packets (`05`) that attempt to place blocks outside the world now cause the client to get kicked with the reason "Cheat detected: Clicked out side the map".
  - This is possible in a vanilla client by attempting to build above the build limit or by generating/loading a world that is bigger than the server world.
- All packets received from clients, except for the preLogin packet (`00`), are now ignored before the client sends a valid `00` packet and is sent the level data.

**Logging**
- The log is now saved inside the `server.log` file.

# 1.4-1422
## Changes
### General
- Player action packets (`05`) that attempt to place blocks outside the world no longer cause the client to get kicked.

# 1.4.1
## Changes
### General
- Players with invalid characters in their name are now properly kicked. They can no longer cause other clients to crash by sending a chat packet (`0D`) quick enough.

# 1.6
## Additions
### Gameplay
- Has the same gameplay additions as 0.0.19a_04.
  - Added the sponge (`13`) and glass (`14`) blocks.⬠
    - Can be placed by clients without being kicked.
  - Added the `networkMode` field to the level.
    - Is always set to false.

### Commands
- Added the ability to send commands via the console.
  - Commands in the console have to be sent without the leading `/`.
  - Attempting to use a command from the console causes "\[console\] admins: " + command to be logged.
    - When an admin attempts to use a command it now causes username + " admins: " + command to be logged.
  - The setspawn and teleport commands cannot be used from the console, attempting to do so causes "Can't set spawn from console" or "Can't teleport from console" to be logged.

### General
- Added "max-connections" to the server properties, which controls how many clients can connect from the same IP.
  - Defaults to 3, was previously hard coded to be 3.
- Added spam protection.
  - Every time a player sends a message, twice is length plus 30 gets added to a counter.
  - If the counter gets above 600, it gets set to 760, the player is sent the message "Too much chatter! Muted for eight seconds.", and "Muting " + username + " for chatting too much" is logged.
  - At the start of every tick if this counter is positive it decreases by 1.
  - Once it equals 600, the player is sent the message "You can now talk again." and the counter is set to 300.

## Changes
### Gameplay
- Has the same gameplay changes as 0.0.19a_04.
  - Changed the protocol version number to 5.
  - Changed the terrain generation.
  - The length of strings is now properly accounted for when determening the length of packets, preventing a BufferUnderflowException in certain scenarios.

### General
**Cheat detection**
- Clients now get kicked if they attempt to place a stoneBrick or sand.☆⬟
- Block placement (`05`) and movement (`08`) packets are no longer handled immediately, instead they are added to a list and handled after packets are received from every player.
  - They aren't handled if the player causes an exception in the same tick.
  - Packets in the list are handled until the server encounters a movement packet that either changes the player's position or causes the server to send an `08` packet to other players (once every 20 movement packets).
  - If the list grows to over 400 entries long, the client is kicked with the reason "Cheat detected: Too much lag".
- Added protections against hacked clients sending block placement packets too quickly.
  - Every time one is handled a counter increases by one.
  - When the counter ever reaches 100, the client is kicked with the reason "Cheat detected: Too much clicking!".
  - At the start of every tick if this counter is at least 2 it decreases by 2.
- All packets from clients are now ignored after they are kicked.

**Miscellaneous**
- "Saving level" and "Load: " + number of players + "/" + max players are no longer logged before the world saves, instead "Level saved! Load: " + number of players + "/" + max players is logged after the level saves.
- "Sending heartbeat" is no longer logged.
- The log handler now flushes after publishing a record.

# 1.8.2
## Additions
### Blocks
- Added the same blocks as 0.0.20a_01.
  - Added the cloth (`15`-`24`), flower (`25`), rose (`26`), mushroom1 (`27`), mushroom2 (`28`) and goldBlock (`29`) blocks.⬠

### Commands
- Added the `solid` commands.
  - Switches the user between placing stone (`01`) and unbreakable (`07`) when they have stone selected.
  - Sends "Now placing unbreakable stone" or "Now placing normal stone" to the user depending on the current state.
    - This is the first time block ID `01` is referred to as "stone" in the obfuscated code, this changelog is taking the opportunity to start referring to it as such from this point forward.
  - Does nothing when sent in the console.
- Added the `tp` command.
  - Behaves identically to the `teleport` command.

## Changes
### Commands
- Commands now work even if they start with too many `/`.
  - Previously commands sent in the chat had to have exactly 1 `/` and commands sent in the console had to have no `/`.

### Gameplay
**Cheat detection**
- Clients can now place any block contained in the 0.0.20a_01 block selection screen.
  - This notably includes stoneBrick and sand which clients used to be kicked for.⬠
  - Clients attempting to directly place unbreakable without the use of the `solid` command will be kicked, regardless of if they're an admin or not.
- Increased the maximum length of the action list before the client is kicked for too much lag from 400 to 1200.
- Non-admin players can no longer break unbreakable.

**Protocol**
- Changed the protocol version number to 6.
- Added a byte containing a client's userType to the `00` packet.
  - Its value is ignored in the serverbound packet.
  - The value in the clientbound packet is 100 if the client is an admin and 0 otherwise.