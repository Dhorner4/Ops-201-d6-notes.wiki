* What is an SMB Port? A Detailed Description of Ports 445 + 139

SMB protocol is a way for computers to talk to one another. 

Response-request protocol occurs when SMB works through a client-server approach where a client makes a request and the server responds.

Once SMB is connected, users can make request to a server file and access resources such as the printer sharing, mail slot, and name pipes on a remote server. 

Barry Feigenbaum designed SMB originally to turn DOS INT 21h local file access into a network file system and to run on top of NetBIOS over TCP/IP (NBT) using port 139 and UDP ports 137 and 138.


In 1990, Microsoft started developing a LAN Manger product and merged SMB protocol with it. 

In 1996, Microsoft renamed SMB to Common Internet File System(CIFS). 

In 2000, Microsoft changed the SMB to operate over port 445.

After converting over to port 445, Microsoft estimated that SMB/CIFS would have less than 10 percent of network traffic in the average Enterprise network.

SMB 1.0 had performance issues due to block-level.

SMB 2.0 reduced the hundred of commands and subcommand down to 19 which improved the efficiency of the protocol.

* What are the SMB Protocol Dialects?

SMB 1.0 was created in 1984 by IBM for file sharing in DOS.

Samba was created in 1992 and works as an open source implementation for Microsoft Active Directory and SMB Protocol and support several services between linux/Unix and window clients. 

CIFS was created in 1996 created by Microsoft which debut in Windows 95 which adds support to the large files. 

NQ was created in 1998 and is portable to non-Windows platforms such as Linux, iOS. and Android and supports SMB 3.1.1 dialect.

Netsmb was created in 2004 and is a family of in-kernel SMB client and server implementations in BSD operating systems. 

SMB 2.0 was released in 2006 by Windows Vista and Windows Server. This version enhance scalability and resiliency and adds support for WAN acceleration.

Tuxera SMB is a product of SMB which runs in Kernel or user space.

Likewise developed an implemented multiprotocol version of CIFS/SMB. 

* What are Ports 139 and 445

Port 139 operates as an application layer network protocol for device communication in Windows operating system over a network. 

Port 445 is uses SMB to communicate over the internet. 

* Are Open Ports Dangerous?

Port 139 and 445 aren't dangerous, but there are known issues with exposing them to the internet. 

The myth of open ports being dangerous is driven by a lack of understanding of how open ports work, why they are open, and which ones shouldn't be open. 

Open ports are neccessary to communicate over the internet. 

Wormable ports are open by default in some operating systems. 

A Zero-day exploit called EternalBlue exploited WannaCry ransomware attacks in early versions of SMB protocol.




