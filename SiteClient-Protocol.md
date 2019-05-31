The SiteClient is a PHP program that communicates with the CommunityKit server on localhost.

SiteClient communicates with the CommunityKit server using TCP packets. This page describes the packet payload protocol.

Each packet begins with an unsigned short opcode and unsigned short packet length. The packet length is inclusive of the opcode and length, with a minimum packet length of 4 bytes, and maximum of 65536.

Packets may include data types u8 (unsigned byte), u16 (unsigned short), u32 (unsigned int), u64 (unsigned long), and str (length prefixed ascii string). Format for str is as follows:
```
    00  u8    byte length, from 0x00 to 0x7f
    01  ascii byte characters, valid values are inclusive of 0x20-0x7f.
```
# SiteClient packets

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

SiteClient informs server it is disconnecting, followed by closing socket.
```
    00  u16   Opcode = 0x0202
    02  u16   Length = 4
```

## 0x0203  SMSG_DISCONNECT

Server informs SiteClient it is disconnecting, followed by closing socket.
```
    00  u16   Opcode = 0x0203
    02  u16   Length = 4
```

## 0x0210  CMSG_CONFIRM_EMAIL

SiteClient requests Server to confirm that at least one account has this e-mail address.
```
    00  u16   Opcode = 0x0210
    02  u16   Length = ??
    04  str   Length-prefixed ascii e-mail
              E-mail addresses names are not case sensitive.
```
## 0x0211  SMSG_CONFIRM_EMAIL

Server responds to SiteClient's request to confirm an e-mail address.
```
    00  u16   Opcode = 0x0211
    02  u16   Length = 5
    04  u8    Confirm e-mail:
              00 = Does not exist.
              01 = Exists.
```
## 0x0212  CMSG_RESET_PASSWORD

SiteClient requests to change the password of the account associated with the given e-mail.
```
    00  u16   Opcode = 0x0212
    02  u16   Length = ??
    04  str   Length-prefixed ascii e-mail
              E-mail addresses names are not case sensitive.
    ..  str   Length-prefixed ascii new password
              Password characters may be any character between 0x20
              and 0x7f, min length of 6, max length of 16.
```
## 0x0213  SMSG_RESET_PASSWORD

Server responds to client's attempt to change an account password.
```
    00  u16   Opcode = 0x0213
    02  u16   Length = 5
    04  u8    Reset password response:
              00 = Password not changed, unknown reason.
              01 = Password changed.
              02 = Password not changed, email not associated with any accounts.
              03 = Password not changed, password does not meet minimum requirements or has bad characters.
```