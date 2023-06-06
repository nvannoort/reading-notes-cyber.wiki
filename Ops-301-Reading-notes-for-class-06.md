# Ops 301 Reading notes for class 06

## The main purpose of implementing Network Address Translation (NAT) on a network:
NAT was designed for IP address conservation. It allows private IP addresses to be used on the internal network, while a relatively smaller set of public IP addresses can be used by those private addresses when communicating to the Internet. This comes in handy as the number of available IPv4 addresses is finite and rapidly depleting. NAT also provides a type of firewall by hiding internal IP addresses.

## The layer of the OSI model where NAT happens:
NAT operates at Layer 3, the Network Layer of the OSI model. At this layer, IP packets are routed and IP addresses are managed.

## What happens when NAT runs out of addresses in the pool of available IPs:
When the NAT device runs out of available public IP addresses, it cannot establish any new connections until some of the existing connections are closed and their corresponding IP addresses are released. This can lead to dropped connections or failed attempts to establish new connections.

## The disadvantage of using NAT for routers:
The major disadvantage of NAT is that it can cause complications with protocols and applications that require end-to-end connectivity, where the source and destination IP addresses must remain the same from start to finish. Because NAT alters the IP addresses in a packet, this can lead to issues with these protocols and applications.