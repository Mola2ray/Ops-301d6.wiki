# VirtualBox Network Settings Guide


# Which network mode in VirtualBox can be used to emulate unplugging the Ethernet cable from the network?

A virtual network adapter is installed in a VM, but the network connection is missing, much like when you unplug the Ethernet network cable when using a physical network adapter. This mode can be useful for testing. For example, you can enable this network mode for a short time to emulate unplugging the cable. When you disable the Not Attached mode by switching to another network mode, the network connection becomes available again. You can also check whether a DHCP client obtains the IP address correctly, whether the appropriate application can resume downloading after link interruption or packet loss, and so on.



# Which network mode would be best if you wanted to run a server on a VM that could be fully accessible from your physical local area network?



This mode is used for connecting the virtual network adapter of a VM to a physical network to which a physical network adapter of the VirtualBox host machine is connected. A VM virtual network adapter uses the host network interface for a network connection. Put simply, network packets are sent and received directly from/to the virtual network adapter without additional routing. A special net filter driver is used by VirtualBox for a bridged network mode in order to filter data from the physical network adapter of the host.

This network mode can be used to run servers on VMs that must be fully accessible from a physical local area network. When using the bridged network mode in VirtualBox, you can access a host machine, hosts of the physical network and external networks, including internet from a VM. The VM can be accessed from the host machine and from other hosts (and VMs) connected to the physical network.





# What are the three options of promiscuous mode and what does each do?  

Deny. Any traffic that is not intended to the virtual network adapter of the VM is hidden from the VM. This option is set by default.
Allow VMs. All traffic is hidden from the VM network adapter except the traffic transmitted to and from other VMs.
Allow All. There are no restrictions in this mode. A VM network adapter can see all incoming and outgoing traffic.

# What is Port Forwarding?

Port forwarding is a process of intercepting traffic addressed to the appropriate IP address and port in addition to redirecting that traffic to a different IP address and/or port. Special applications can be used on computers and other router devices to configure port forwarding. One of the most popular use cases for port forwarding is by providing access to particular network services that are hidden behind the NAT from external networks. After configuring port forwarding rules, clients can access the appropriate services from outside by connecting to the router’s (host’s) external IP address and specified port.


Sources: https://www.nakivo.com/blog/virtualbox-network-setting-guide/

