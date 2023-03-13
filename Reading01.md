## Network Traffic Analysis with Wireshark

Layers of OSI Model

+ What does “OSI” stand for?
Open Systems Interconnection Reference Model

+ List the 7 layers of the OSI model and what each one is responsible for.


# Layer 1 - The Physical Layer

The physics of the network
– Signaling, cabling, connectors – This layer isn’t about protocols
• You have a physical layer problem.”
– Fix your cabling, punch-downs, etc.
– Run loopback tests, test/replace cables,
swap adapter cards


# Layer 2 - Data Link Layer

• The basic network “language”
– The foundation of communication
at the data link layer
• Data Link Control (DLC) protocols
– MAC (Media Access Control) address on Ethernet
• The “switching” layer

# Layer 3 - The Network Layer

• The “routing” layer
• Internet Protocol (IP)
• Fragments frames to traverse different networks
What is IP Fragmentation?
• Fragments are always in multiples of 8 because of the number of fragmentation offset bits in the IP header

# Layer 4 - Transport Layer
• The “post office” layer – Parcels and letters
• TCP (Transmission Control Protocol) and UDP (UserDatagram Protocol)

# Layer 5 - Session Layer

• Communication management between devices – Start, stop, restart
• Half-duplex, full-duplex
• Control protocols, tunneling protocols

# Layer 6 - Presentation Layer

• Character encoding
• Application encryption
• Often combined with the Application Layer


# Layer 7 - Application Layer

• The layer we see - HTTP, FTP, DNS, POP3
Follow the conversation
• Application: https://mail.google.com
• Presentation: SSL encryption
• Session: Link the presentation to the transport • Transport: TCP encapsulation
• Network: IP encapsulation
• Data Link: Ethernet
• Physical: Electrical signals


 # Which layers are the “hardware layers”? 
Physical layer and data link layer

+ What does that mean?

The physical layer is responsible for the physical transmission of data between devices, including the transmission medium, such as copper wires, fiber optic cables, or wireless frequencies. This layer is concerned with the mechanical, electrical, and timing aspects of data transmission.

The data link layer is responsible for ensuring reliable data transmission over a physical link, typically between two adjacent devices. It does this by dividing data into frames, adding error detection and correction, and controlling access to the transmission medium

+ Which layers are the “software layers”? 
Network, Transport, Session, Presentation and Application

+ What does that mean?

# Layer 7 - Application
The layer we see - Google Mail, Twi2er, Facebook
# Layer 6 -Presentation
Encoding and encryp;on (SSL/TLS)
# Layer 5 - Session
Communica;on between devices (Control protocols, tunneling protocols)
The “post office” layer (TCP segment, UDP datagram)

# Layer 4 - Transport
The layer we see - Google Mail, Twi2er, Facebook

# Layer 3 - Network
The routing layer (IP address, router, packet)








# What Is Wireshark and How Is It Used?

Few tools are as useful to the IT professional as Wireshark, the go-to network packet capture tool. Wireshark will help you capture network packets and display them at a granular level. Once these packets are broken down, you can use them for real-time or offline analysis. This tool lets you put your network traffic under a microscope, and then filter and drill down into it, zooming in on the root cause of problems, assisting with network analysis and ultimately network security. This free Wireshark tutorial will teach you how to capture, interpret, filter and inspect data packets to effectively troubleshoot.



Feel free to stop at “How to Use Wireshark”
# What is Wireshark?
Wireshark is a network protocol analyzer, or an application that captures packets from a network connection, such as from your computer to your home office or the internet. Packet is the name given to a discrete unit of data in a typical Ethernet network.


# What is a packet?



#  What 3 high-level things does Wireshark accomplish?

+ Packet Capture: Wireshark listens to a network connection in real time and then grabs entire streams of traffic – quite possibly tens of thousands of packets at a time.
+ Filtering: Wireshark is capable of slicing and dicing all of this random live data using filters. By applying a filter, you can obtain just the information you need to see.
+ Visualization: Wireshark, like any good packet sniffer, allows you to dive right into the very middle of a network packet. It also allows you to visualize entire conversations and network streams.




Sources: chatGPT, https://www.comptia.org/content/articles/what-is-wireshark-and-how-to-use-it