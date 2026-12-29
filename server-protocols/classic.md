At some point between 0.0.15a-05311904 and 0.0.16a_02-081047 protocol version numbers (abbreviated PVN) were added, the server refuses connections from clients with the incorrect protocol version. The protocol is otherwise very similar to the [one](./early-multiplayer-test.md) used in the first multiplayer test.

| Protocol version number | Client | Server |
| :---: | --- | --- |
| 3 | 0.0.16a_02-081047 | 1.2 |
| 4 | 0.0.17a-2014<br>0.0.18a_02 | 1.3<br>1.4-1327<br>1.4-1422<br>1.4.1 |
| 5 | 0.0.19a_04<br>0.0.19a_06-0137 | 1.6 |
| 6 | 0.0.20a_01<br>0.0.20a_02<br>0.0.21a-2008<br>0.0.21a_01 | 1.8.2 |

# Data types

| Data type | Length | Notes |
| :---: | :---: | --- |
| Byte | 1 | |
| Short | 2 | |
| Integer | 4 | unused |
| Long | 8 | unused |
| Float | 4 | unused |
| Double | 8 | unused |
| String | 64 | encoded in UTF-8 and truncated or padded with 0x20 to 64 bytes. If a multi-byte character is partially cut off, it will be replaced with � when decoded. The string is trimmed when read. |
| byte[] | 1024 | truncated or padded with 0 to 1024 bytes. |

# Packets
Receiving a packet with an invalid ID causes and exception and disconnects the player from the server.

| ID | Data types | Notes |
| :---: | --- | --- |
| `00` | Byte, String, String, Byte | Does not contain the second byte before 0.0.20a_01 and classic server 1.8.2. |
| `01` | - | |
| `02` | - | |
| `03` | Short, byte[], Byte | |
| `04` | Short, Short, Short | |
| `05` | Short, Short, Short, Byte, Byte | |
| `06` | Short, Short, Short, Byte | |
| `07` | Byte, String, Short, Short, Short, Byte, Byte | |
| `08` | Byte, Short, Short, Short, Byte, Byte | |
| `09` | Byte, Byte, Byte, Byte, Byte, Byte | |
| `0A` | Byte, Byte, Byte, Byte | |
| `0B` | Byte, Byte, Byte | |
| `0C` | Byte | |
| `0D` | Byte, String | |
| `0E` | String | |

## Login (`00`)
The serverbound packet is the first packet sent to the server. It contains the client's PVN and the client's username. The second string is "--" in 0.0.16a_02-081047 or the value of the `mppass` parameter in later versions. The last byte is always 0.

The clientbound packet is the first packet sent to the client, it's sent when the server receives a valid login packet with the correct PVN provided the client isn't immediately kicked for example due to being banned. It contains the server's PVN, the server name and the motd. The last byte is 100 if the client is an admin and 0 otherwise. When a client receives this packet a loading screen with the server name and motd is created.

When the server receives a valid login packet it prepares a gzipped buffer containing the volume of the world (as an integer) and individual block IDs on a separate thread.

## Ping (`01`)
Sent to every client every half a second. Does nothing.

## Level load packets (`02`, `03`, `04`)
The `02` packet is the second packet sent to the client. When the client receives it, it initializes a buffer for loading a level.

Then the server sends a variable number of `03` packets, which contain chunks of the gzipped buffer containing level data that was prepared after the server received a login packet. Each packet contains a short for how many bytes it is sending over, a byte array containing the bytes (always 1024 bytes long even if not all will be used) and a byte indicating what percentage of the data has been sent so far. When the client receives it the specified number of bytes from the byte array are added to the end of the buffer it prepared after receiving the `02` packet. The last byte is used by the client to display a progress bar.

After all `03` packets are sent the server sends the `04` packet. It contains 3 shorts for the level's width, depth and height. When the client receives it, it unzips the level data buffer and intiliazes a level using the blocks and specified dimensions.

## Player action (`05`)
Sent by the client any time it tries to break or place a block. Contains the block's coordinates as 3 shorts, the player's edit mode (0 when breaking, 1 when placing) and the player's selected block ID (sent even when breaking a block). When the server receives it it appropriatelly attempts to place or break the block.

Blocks can only be placed if the position isn't already occupied by a block or if it's replacing a liquid.

Starting in classic server 1.3 there are protections against clients placing block types they're not supposed to.

Starting in classic server 1.8.2 only admins can break unbreakable.

## Tile update (`06`)
Sent by the server to all clients whenever a block in the world changes (with the exception of liquids switching between calm and flowing states). Contains the block's coordinates as shorts as well as the new block's ID. When a client receives it it changes the block appropriately.

## Add player (`07`)
Contains an id, the player's username, their position in 1/32 fixed point, and their yRot and xRot in 256th of a full rotation. Whenever a client joins the server, they get sent this packet with an id of -1 and every other player is sent the packet with whatever positive id the new client will have.

When the client receives this packet with a negative id, they get moved to the specified position and rotation and their spawn point is set there. When the spawn point is being set the yRot is converted incorrectly (it's multiplied by $`tfrac{320}{256}`$ instead of $`tfrac{360}{256}`$) and such the rotSpawn is not set correctly. In 0.0.16a_02-081047 the spawn point wasn't set and the player's yRot and xRot were erroneously swapped.

Otherwise when the client receives this packet it creates a new NetworkPlayer entity with the specified properties.

## Movement packets (`08`, `09`, `0A`, `0B`)
All positions are represented in 1/32 fixed point and all rotations are represented in 256th of a full rotation.

| ID | contains |
| :---: | --- |
| `08` | player id, position, yRot, xRot |
| `09` | player id, change in position, yRot, xRot |
| `0A` | player id, change in position |
| `0B` | player id, yRot, xRot |

Every tick the client send a `08` packet with an id of -1 and the player's position and rotation.

When the server receives a `08` packet from a client it changes the player's serverside position and increments a counter that the server has for every player. If the counter is even the server sends a movement packet to every other player.
- The `08` packet is sent if the player's position changed by more than 4 blocks in any direction, or if the counter is at most 1 modulo 20.
  - With constant player movement and a vanilla client this packet is sent at least once per second.
  - If the counter overflows, this packet is sent every time until the counter reaches 0 again.
- The `09` packet is sent whenever only the player's rotation changes, unless the `08` packet is sent instead.
- The `0A` packet is sent whenever only the player's position changes, unless the `08` packet is sent instead.
- The `0B` packet is sent whenever both the player's position and rotation changes, unless the `08` packet is sent instead.

Additionally the server sends an `08` packet with an id of -1 to any admin that uses either the `teleport` or `tp` commands.

When the client receives an `08` packet with a negative id, they teleport to the specified position and rotation. If it contains a nonnegative id, the corresponding NetworkPlayer is teleported instead (if it exists).

When the client receives a `09`, `0A` or `0B` packet with a nonnegative id, movement is queued for the corresponding NetworkPlayer (if it exists). Packets with negative ids are ignored. The movement is split into 2 steps and added to a queue. Every tick 1 movement from the queue is executed, unless there are more than 10 items in the queue in which case up to 5 movements are executed per tick.

## Remove player (`0C`)
Whenever a client disconnects, the server sends this packet containing their player id to every other client. When a client receives it, the corresponding NetworkPlayer entity is removed (provided that the id is nonnegative and the entity exists).

## Chat message (`0D`)
Contains a player id and the chat message.

Sent by the client with an id of -1 whenever they send a chat message.

Whenever the server receives this packet with a chat message that doesn't start with "/", the message is prepended with the sender's name and ": " and is sent alongside the sender's id to every player. Whenever a client joins or disconnects, this packet is sent to every player with an id of -1 and the respective message. Several commands can result in this packet being sent to either the user or every player with an id of -1.

When a client receives this packet the message is added to the chat log. If the id is negative the message will be prepended with the formatting code "&e" to make it yellow.

## Kick message (`0E`)
Sent to the client whenever it is kicked with the packet containing the kick reason.

When the client receives this packet an error screen is created with the text "Connection lost" as well as the kick reason.

# Interactions with other server-client protocols
## [0.0.15a-05311904](/early_multiplayer_test.md)
The 0.0.15a-05311904 client sends a `00` packet as soon as it connects, afterwords it starts sending `08` packets every tick, and `05` packet whenever the client attempts to break/place a block (after the client either generates a new world or loads a world). The behavior of the server depends on how many packets the client sent to the server before it handles the `00` packet.

The length of the `00` packet was increased from 65 bytes to 130 bytes between the protocols. If the client does not send enough additional packets to fill the remaining 65 bytes, the server *should* do nothing until it receives those remaining bytes. Due to a bug the length of strings is not counted in this check, as a result the packet is read before the enough bytes are receives, which causes a BufferUnderflowException, kicking the client.

If the server receives more than 130 bytes worth of packets the `00` packet is read with a PVN of 103, which kicks the client due to wrong protocol version. Even though the client is kicked, the server attempts to handle up to 99 additional packets from it this tick. The packet ID of the 2nd packet can, and typically is, read from a byte that is in the middle of a packet as sent by the client, which can result in wild behavior.

If the packet ID is ever an invalid ID, the server stops trying to read additional packets from the client. Most valid packets don't do anything of note, but in classic server 1.2 the `05` packet can be used to place any valid block ID (see [protocol mismatch](../complex-methods/protocol-mismatch.md) for more details).

## 0.0.20a_01+ on an earlier server
In 0.0.20a_01 the length of the `00` packet was increased by one. However this cannot be used to achieve unintented behavior, as by this point the client will not send any other packets until it receives some packets from the server.