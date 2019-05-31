The SiteClient is a PHP program that communicates with the CommunityKit server on localhost.

SiteClient communicates with the CommunityKit server using TCP packets. This page describes the packet payload protocol.

Each packet begins with an unsigned short opcode and unsigned short packet length. The packet length is inclusive of the opcode and length, with a minimum packet length of 4 bytes, and maximum of 65536.

Packets may include data types u8 (unsigned byte), u16 (unsigned short), u32 (unsigned int), u64 (unsigned long), and str (length prefixed ascii string). Format for str is as follows:
```
    00  u8    byte length, from 0x00 to 0x7f
    01  ascii byte characters, valid values are inclusive of 0x20-0x7f.
```
# SiteClient packets


## 0x0008  SMSG_HEARTBEAT

Server requests client to confirm that it is still connected.
```
    00  u16   Opcode = 0x0008
    02  u16   Length = 12
    04  u64   c# DateTime object ticks
```
## 0x0009  CMSG_HEARTBEAT_RESPONSE

Client responds to server's heartbeat request.
```
    00  u16   Opcode = 0x0009
    02  u16   Length = 12
    04  u64   object tick value from SMSG_HEARTBEAT packet.
```
## 0x000A  SMSG_PING

Server informs client of lag in milliseconds.
```
    00  u16   Opcode = 0x0205
    02  u16   Length = 8
    04  u32   integer milliseconds lag
```

## 0x0200  CMSG_CONNECT

Sent after connection is established with server.
```
    00  u16   Opcode = 0x0200
    02  u16   Length = 12
    08  u64   Magic token
```
## 0x0201  SMSG_CONNECT_ACK

Server's response to CMSG_CONNECT.
```
    00  u16   Opcode = 0x0201
    02  u16   Length = 5
    04  u08   Connection response:
              0x00 = connection not allowed, expect listening socket is closed.
              0x01 = connect ok.
```
## 0x0202  CMSG_DISCONNECT

Client informs server it is disconnecting, followed by closing socket.
```
    00  u16   Opcode = 0x0202
    02  u16   Length = 4
```
## 0x0203  SMSG_DISCONNECT

Server informs client it is disconnecting, followed by closing socket.
```
    00  u16   Opcode = 0x0203
    02  u16   Length = 4
```
## 0x0210  CMSG_RESET_PASSWORD

Client requests to change the specified account's password.
```
    00  u16   Opcode = 0x0210
    02  u16   Length = ??
    04  str   Length-prefixed ascii account name
              Account names are not case sensitive, and must be all
              letters and digits, no spaces.
    ..  str   Length-prefixed ascii new password
              Password characters may be any character between 0x20
              and 0x7f, min length of 6, max length of 16.
```
## 0x0211  SMSG_RESET_PASSWORD

Server responds to client's attempt to change an account password.
```
    00  u16   Opcode = 0x0211
    02  u16   Length = 5
    04  u8    Reset password response:
              00 = Password not changed.
              01 = Password changed.
```