# OSI Model (Open Systems Interconnection)

## What is OSI Model?

The **Open Systems Interconnection (OSI) Model** is a set of standards that defines how computers communicate over a network.

In the OSI model, data flow is broken down into **seven layers** that build upon each other.

The OSI model, created in **1984 by ISO**, is a reference framework that explains the process of transmitting data between computers.

## The 7 Layers of the OSI Model

1. Application Layer
2. Presentation Layer
3. Session Layer
4. Transport Layer
5. Network Layer
6. Data Link Layer
7. Physical Layer

---

## Before Understanding the OSI Model

But first, we should know about two important concepts.

### 1. DNS Resolution

DNS Resolution is the process of converting a human-readable domain name into an IP address, so the computer can locate the server.

It acts like a **digital phonebook**.

### 2. TCP Handshake (Three-Way Handshake)

The TCP Three-Way Handshake is the three-step process used by the Transmission Control Protocol (TCP) to set up a reliable connection between a client and a server before sending actual data.

It makes sure both sides are ready to communicate.

## Understanding the 7 Layers of the OSI Model

### 7. Application Layer

- In this layer, our browser initiates a request to connect to the server when we enter a website URL.
- It provides an interface for applications to access network services.
- It uses protocols to communicate with the server and exchange data.

**Examples:** HTTP, HTTPS, FTP, DNS.

### 6. Presentation Layer

- In this layer, the data is encrypted and formatted into a suitable format that the receiving system can understand.
- It is also responsible for data compression and decompression.
- Encryption helps protect the data during transmission.

### 5. Session Layer

- In this layer, a session is established between our browser and the server.
- This layer is responsible for creating, maintaining, and terminating the communication session.
- It helps keep the communication session active while data is being exchanged.
- If communication is interrupted, session management mechanisms can help resume the communication.

### 4. Transport Layer

- In this layer, the data is split into smaller segments before being transmitted.
- It is responsible for end-to-end communication between the sender and receiver.
- It uses protocols such as TCP and UDP to standardize how data is transmitted.
- TCP provides reliable data delivery, while UDP provides faster communication without guaranteeing delivery.

### 3. Network Layer

- In this layer, the data segments are encapsulated into packets.
- Each packet contains a source and destination IP address to identify where the data is coming from and where it needs to go.
- Routers operate at this layer and forward packets towards their destination using IP addresses.
- Packets may travel through multiple routers before reaching the destination server.

### 2. Data Link Layer

- The packets received from the Network Layer are converted into frames.
- Source and destination MAC addresses are added to the frames to identify devices within the local network.
- Along with IP addresses, MAC addresses help deliver data to the correct device within the local network.
- Switches operate at this layer and use MAC addresses to forward frames to the appropriate devices.

### 1. Physical Layer

- In the Physical Layer, the data is converted into raw bit streams (0s and 1s).
- These bits are transmitted through physical transmission media as electrical signals, optical signals, or radio waves.
- It deals with physical components such as network cables, connectors, and fiber optic cables.
- This layer is responsible for the actual transmission of data between connected devices.

  <img width="850" height="1177" alt="OSI-Model-Layers-1" src="https://github.com/user-attachments/assets/2582ed55-f355-4416-91eb-e03d2c3aceae" />





