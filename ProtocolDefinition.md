
\pagebreak


# Protocol Definition

@trylimits @mpe

<table>
  <tr>
    <th>Layer 3</th>
    <th>Layer 4</th>
    <th colspan="2">Layer 5</th>
    <th>Layer 6</th>
    <th colspan="4">Layer 7</th>
  </tr>
  <tr>
    <td> - </td>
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
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>255</td>
  </tr>
</table>

# Network Layer (Layer 3)

| Payload |
|---------|
| 261 |

+ **Payload:** This is the payload of the network layer pdu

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
    <td>259</td>
  </tr>
</table>

+ **Flags:** This are the flags for the session layer (1 byte)
+ **SessionId:** This is the session id, which is defined to be maximal 127 
+ **Payload:** This is the payload of the session layer pdu (max. 259 byte)

A session layer pdu can be maximal 261 byte (2 byte header, 259 byte payload) and minimal 2 byte header.

# Presentation Layer (Layer 6)

| Header | Payload |
|--------|---------|
| Flags  | Payload |
| 1      | 258     |

+ **Flags:** This are the flags for the presentation layer (1 byte)
+ **Payload:** This is the payload of the presentation layer pdu (max. 258 byte)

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
    <td>255</td>
  </tr>
</table>

+ **Flags:** This are the flags for the application layer (1 byte)
+ **[CommandId](https://github.com/Blackjack92/fhvRobot/wiki/Command-definitions):** This are the commands for the application layer (1 byte)
+ **Length:** This is the length og the Payload (1 byte)
+ **Payload:** This is the payload of the application layer pdu (max. 255 byte)

The extended payload flag is the second bit from the flags (0b0000 0010).
When this flag is set the max payload length is 2 byte.

| Flags  | Payload Length | Payload |
|--------|----------------|---------|
| 1      | 2              | 65535   |

A application layer pdu can be maximal 258 byte (3 byte header, 255 byte payload) and minimal 3 byte header.
With the extended payload length it is possible to send 65535 byte as payload (ATTENTION: when the whole payload is used the packet is larger as the allowed packet size when a packet is send via socket).



\pagebreak