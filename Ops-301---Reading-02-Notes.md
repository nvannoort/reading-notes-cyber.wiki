# Ops 301 - Reading 02 Notes 

* What is a port? Describe it with an analogy that would help a family member understand.

* * A port is like a doorway into a room. Think of a computer as a hotel. It has alot of doors and different ones let you do different things.

* What does a port scanner send to a port to check the current status?

* * A port scanner primarily checks the status of a port by sending a variety of packets, depending on the type of scanning technique being used. One of the most common methods is TCP (Transmission Control Protocol) scanning, which sends a SYN (synchronize) packet as if it's initiating a TCP connection.

* When a port scanner sends a request to connect, what are the three possible responses? Describe them.

1. Open: 
The computer responds and asks if there is anything it can do for you.
1. Closed:
The computer responds that “This port is currently in use and unavailable at this time.”
1. Filtered:
The computer doesn’t even bother to respond.

* What is the difference between TCP and UDP?
* * Transmission Control Protocol (TCP) is a nice orderly transaction protocol: TCP sends each packet in order, complete with error checking, verification, and a 3-way handshake to confirm each packet is successful.
* * UDP doesn’t have any error checking but tends to be faster. Live streaming and online video games often use UDP for this reason. UDP is a connectionless protocol, so programs that use UDP just send the data – and if you miss a packet, you will never get it again.