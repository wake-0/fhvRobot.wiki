# General Overview

<table>
  <tr>
    <th>Layer 3</th>
    <th>Layer 4</th>
    <th colspan="2">Layer 5</th>
    <th>Layer 6</th>
    <th colspan="4">Layer 7</th>
  </tr>
  <tr>
    <td>Size</td>
    <td> - </td>
    <td>Flags</td>
    <td>SessionId</td>
    <td>Flags</td>
    <td>Flags</td>
    <td>CommandId</td> 
    <td>Length</td>
    <td>Payload</td>
  </tr>
  <tr>
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>249</td>
  </tr>
</table>

# Network Layer (Layer 3)

| Header | Payload |
|--------|---------|
| Size   | Payload |
| 1      | 255     |

+ **Size:** This is the size of the whole payload (1 byte)
+ **Payload:** This is the payload of the network layer pdu (max. 255 byte, because the _Size_ is 1 byte)

A network layer pdu can be maximal 256 byte (1 byte header, 255 byte payload) and minimal 1 byte header.

# Transport Layer (Layer 4)

The transport layer pdu does not add any kind of information.

# Session Layer (Layer 5)

<table>
  <tr>
    <th colspan="2">Header</th>
    <th>Payload</th>
  </tr>
  <tr>
    <td>Flags</td>
    <td>SessionId</td>
    <td>Payload</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>253</td>
  </tr>
</table>

+ **Flags:** This are the flags for the session layer (1 byte)
+ **SessionId:** This is the session id, which is defined to be maximal 127 
+ **Payload:** This is the payload of the session layer pdu (max. 253 byte)

A session layer pdu can be maximal 255 byte (2 byte header, 253 byte payload) and minimal 2 byte header.

# Presentation Layer (Layer 6)

| Header | Payload |
|--------|---------|
| Flags  | Payload |
| 1      | 252     |

+ **Flags:** This are the flags for the presentation layer (1 byte)
+ **Payload:** This is the payload of the presentation layer pdu (max. 252 byte)

A presentation layer pdu can be maximal 253 byte (1 byte flags, 252 byte payload) and minimal 1 byte header.

# Application Layer (Layer 7)

<table>
  <tr>
    <th colspan="3">Header</th>
    <th>Payload</th>
  </tr>
  <tr>
    <td>Flags</td>
    <td>CommandId</td>
    <td>Length</td>
    <td>Payload</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>249</td>
  </tr>
</table>

+ **Flags:** This are the flags for the application layer (1 byte)
+ **[CommandId](https://github.com/Blackjack92/fhvRobot/wiki/Command-definitions):** This are the commands for the application layer (1 byte)
+ **Length:** This is the length og the Payload (1 byte)
+ **Payload:** This is the payload of the application layer pdu (max. 249 byte)

A application layer pdu can be maximal 252 byte (3 byte header, 249 byte payload) and minimal 3 byte header.