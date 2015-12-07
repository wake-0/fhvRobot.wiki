# Network Layer
======

| Header | Payload |
|--------|---------|
| Size   | Payload |
| 1      | 255     |

+ **Size:** This is the size of the whole payload (1 byte)
+ **Payload:** This is the payload of the network layer pdu (max. 255 byte, because the _Size_ is 1 byte)

A network layer pdu can be maximal 256 byte (1 byte header, 255 byte payload) and minimal 1 byte header.

# Transport Layer
======

The transport layer pdu does not add any kind of information.

# Session Layer
======

<table>
<th>
  <tr>
    <td colspan="2">Header</td>
    <td>Payload</td>
  </tr>
</th>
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

A session layer pdu can be maximal 255 byte (2 byte header, 253 byte payload) and minimal 2 byte header.

# Presentation Layer
======

# Application Layer
======