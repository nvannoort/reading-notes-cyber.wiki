# Ops 301 Reading 04 Notes

1. Which network mode in VirtualBox can be used to emulate unplugging the Ethernet cable from the network?
* In VirtualBox, you can emulate unplugging the Ethernet cable by simply disconnecting the network adapter. You can do this by going to the settings of the VM, then under the "Network" section, you can uncheck the "Enable Network Adapter" box.

1. Which network mode would be best if you wanted to run a server on a VM that could be fully accessible from your physical local area network?
* If you want a VM to be fully accessible from your physical local area network (LAN), you would want to use the "Bridged Adapter" mode. This effectively makes the VM appear as a separate device on your network.

1. What are the three options of promiscuous mode and what does each do?
* Deny: This is the default mode. In this mode, the guest operating system cannot receive or send packets that are not intended for it. It can only communicate with other machines on the network using its own MAC address.

* Allow VMs: This mode allows the guest operating system to exchange packets with other VMs that are part of the same virtual network (on the same host), even if those packets are not explicitly addressed to it.

* Allow All: This mode allows the guest operating system to exchange packets with any machine on the network, regardless of MAC addresses. It essentially puts the VM's network adapter into a state where it receives all traffic on the network, much like a network sniffer.
1. What is Port Forwarding?