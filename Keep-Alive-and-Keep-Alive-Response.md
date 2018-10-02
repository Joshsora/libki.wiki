The Opcodes for these messages are 0x3 and 0x4 respectively. “Keep Alives” are sent by the client to the server every 10 seconds, and sent by the server to the client every minute. The structure is different depending on who initiates the Keep Alive.

Oddly enough, the payload within a KEEP_ALIVE_RESPONSE packet is always an exact copy of the KEEP_ALIVE data that is being responded to; no fields are changed.

### Client-initiated Structure
This is the packet structure that is used when the client is sending the KEEP_ALIVE (0x3) packet, and the server is sending the KEEP_ALIVE_RESPONSE (0x4) packet.

| Name         | Type     | Description                                                                                                                                       |
|--------------|----------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| sessionId    | uint16_t | The ID of the session that is pinging the server.                                                                                                 |
| milliseconds | uint16_t | How many milliseconds into the current minute the client was  when sending this Keep Alive. (Based on the time since the session was established) |
| minutes      | uint16_t | How many minutes have been since the session was established.                                                                                     |

### Server-initiated Structure
This is the packet structure that is used when the server is sending the KEEP_ALIVE (0x3) packet, and the client is sending the KEEP_ALIVE_RESPONSE (0x4) packet.

| Name      | Type     | Description                                          |
|-----------|----------|------------------------------------------------------|
| undefined | uint16_t | Hasn’t been observed to be anything but 0.           |
| timestamp | uint32_t | The number of milliseconds since the server started. |