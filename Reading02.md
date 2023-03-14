# What is a port?

A port is a virtual location where networking communication starts and ends (in a nutshell). For a more in-depth explanation, we need to establish a little background information. There are two kinds of network ports on each computer (65,536 of each for a total of 131,082 network ports):


# What does a port scanner send to a port to check the current status?

A port scanner sends a TCP or UDP network packet and asks the port about their current status

# When a port scanner sends a request to connect, what are the three possible responses? Describe them.

+ Open, Accepted: 
The computer responds and asks if there is anything it can do for you.
+ Closed, Not Listening:
 The computer responds that “This port is currently in use and unavailable at this time.”
+ Filtered, Dropped, Blocked:
 The computer doesn’t even bother to respond.


# What is the difference between TCP and UDP?

TCP and UDP are the two most common protocols in use for Internet Protocol (IP) networks. Transmission Control Protocol (TCP) is a nice orderly transaction protocol: TCP sends each packet in order, complete with error checking, verification, and a 3-way handshake to confirm each packet is successful.

UDP doesn’t have any error checking but tends to be faster. Live streaming and online video games often use UDP for this reason. UDP is a connectionless protocol, so programs that use UDP just send the data – and if you miss a packet, you will never get it again.

# Common Ports
+ List and describe the ports used for the following:
Telnet-  Telnet uses port number 23. It is a protocol used for remote access to a command-line interface (CLI) on a network device or server.

SSH - Port 22

DNS - DNS (Domain Name System) uses port number 53. It is a protocol used for resolving domain names into IP addresses and vice versa.

SMTP - SMTP (Simple Mail Transfer Protocol) uses port number 25. It is a protocol used for sending email messages between servers or from a client to a server.

HTTP - Port 80
HTTPS - Port 443
RDP - Port 3389

Ping - Ping does not use a specific port number. It is a network utility used for testing the reachability of a host on an Internet Protocol (IP) network and measuring the response time for messages sent from the originating host to a destination computer.




Source: https://www.varonis.com/blog/port-scanning-techniques
