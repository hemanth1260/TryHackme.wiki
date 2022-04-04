#SMB:

## What is SMB:
   1.  SMB - Server Message Block Protocol - is a client-server communication protocol used for sharing access to files, printers, serial ports and other resources on a network
   2.  The SMB protocol is known as a response-request protocol, meaning that it transmits multiple messages between the client and server to establish a connection. Clients connect to servers using TCP/IP (actually NetBIOS over TCP/IP as specified in RFC1001 and RFC1002), NetBEUI or IPX/SPX.
   3.  Microsoft Windows operating systems since Windows 95 have included client and server SMB protocol support. Samba, an open source server that supports the SMB protocol, was released for Unix systems.

## Enumerating SMB:
    1. SMB can often be a great starting point for an attacker looking to discover sensitive information — you'd be surprised what is sometimes included on these shares.
    2. Look for open ports 139/445 for SMB
    3 Run enum4linux ip to get basic details about smb like share names, workgroup and OS versions.

## Exploiting:
    1. smbclient //10.10.10.2/secret -U suit -p 139   (used to connect to server using smbclient)
(administrator, guest, krbtgt, domain admins, root)
   2. 