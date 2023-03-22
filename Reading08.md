# Explain each of the three A’s as you would to a non-technical family member. Use an analogy or a story.

+ AAA is a standard-based framework used to control who is permitted to use network resources (through authentication), what they are authorized to do (through authorization), and capture the actions performed while accessing the network (through accounting). 

## Authentication – 
The process by which it can be identified that the user, which wants to access the network resources, valid or not by asking some credentials such as username and password.

## Authorization – 
It provides capabilities to enforce policies on network resources after the user has gained access to the network resources through authentication. After the authentication is successful, authorization can be used to determine what resources is the user allowed to access and the operations that can be performed.

## Accounting – 
It provides means of monitoring and capturing the events done by the user while accessing the network resources. It even monitors how long the user has access to the network.




# What should the administrator do if the ACS server fails to authenticate a user during AAA implementation?


 If the ACS server fails to authenticate, the administrator should mention using the local database of the device as a backup, in the method list, to implement AAA.cd



# What is the role of the NAS in the AAA implementation using an ACS server? Use a diagram.



# RADIUS Concepts

# What are the benefits of using RADIUS for authentication and authorization?

1. AAA framework increases the scalability of a network: Scalability is the property of a system to handle a growing amount of work by adding resources to the system.
2. It causes increased flexibility and better control of the network.
3. It helps maintain standard protocols in the network.
4. RADIUS allows for unique credentials for each user.
5. IT Admins will have a central point for the user and system authentication.

# What is RADIUS and what does it stand for?

RADIUS stands for Remote Authentication Dial-In User Service, is a security protocol used in the AAA framework to provide centralized authentication for users who want to gain access to the network. 


# Research: What encryption algorithms does RADIUS use?

When encryption is used in RADIUS, it typically involves the encryption of the user's password and other sensitive information that is transmitted over the network. RADIUS supports a number of encryption algorithms, including:

PAP (Password Authentication Protocol) - PAP is a simple plaintext authentication method that does not use encryption. It sends the user's password in clear text over the network.

CHAP (Challenge-Handshake Authentication Protocol) - CHAP uses a one-way hash function to encrypt the user's password before transmitting it over the network.

MS-CHAP (Microsoft Challenge-Handshake Authentication Protocol) - MS-CHAP is an extension of CHAP that uses a more secure encryption method and includes mutual authentication between the client and server.

EAP (Extensible Authentication Protocol) - EAP is a more flexible authentication protocol that supports a wide range of authentication methods, including encryption algorithms such as TLS (Transport Layer Security) and PEAP (Protected Extensible Authentication Protocol).

# Source: https://www.geeksforgeeks.org/radius-protocol/ and chatGPT