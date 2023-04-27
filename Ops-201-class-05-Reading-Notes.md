# Ops 201 class 05 Reading Notes

The SMB protocol typically uses two TCP ports: port 139 and port 445.

Port 139 was the original port used by SMB in Windows operating systems prior to Windows Vista. This port is used for NetBIOS session service and provides backward compatibility with older operating systems.

Port 445 is the port used by SMB in newer versions of Windows operating systems, including Windows Vista, Windows 7, Windows 8, and Windows 10. This port uses the TCP/IP protocol and provides improved security and performance over port 139.

Some firewalls and routers may block these ports by default, so you may need to configure them to allow SMB traffic if you're having trouble accessing network resources using SMB.