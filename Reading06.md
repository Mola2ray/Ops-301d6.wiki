# What is the main purpose for implementing NAT on a network?

+ The main purpose of implementing Network Address Translation (NAT) on a network is to enable multiple devices on a local network to share a single public IP address, while still being able to communicate with devices on the Internet.

NAT works by translating the private IP addresses of the devices on the local network into a single public IP address that is used to communicate with devices on the Internet. This allows a network with limited public IP addresses to support a larger number of devices than would otherwise be possible.

NAT can also be used as a security measure by providing a form of firewall that hides the internal network from the outside world, making it more difficult for unauthorized access to occur.




# At what layer of the OSI model does NAT happen?

Network Address Translation (NAT) operates at the Network Layer (Layer 3) of the OSI model. Specifically, NAT is a technique used to modify the source and/or destination IP addresses in IP packets as they traverse a router or firewall, in order to allow devices on a private network to communicate with devices on a public network.

NAT modifies the IP headers of packets, which are processed at the Network Layer of the OSI model. This is in contrast to other networking technologies such as firewalls and switches, which operate at different layers of the OSI model.


# What happens to packets when NAT runs out of addresses in the pool of available IPs?

If NAT runs out of addresses, i.e., no address is left in the pool configured then the packets will be dropped and an Internet Control Message Protocol (ICMP) host unreachable packet to the destination is sent. 


# What disadvantage does using NAT pose for routers?

 + The router being a network layer device, should not tamper with port numbers(transport layer) but it has to do so because of NAT. 

 # Source: https://www.geeksforgeeks.org/network-address-translation-nat/, chatGPT