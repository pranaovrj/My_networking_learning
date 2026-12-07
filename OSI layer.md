# OSI Model (Open Systems Interconnection)

## What is the OSI Model?

The **Open Systems Interconnection (OSI) Model** is a set of standards that defines how computers communicate over a network.

In the OSI model, data flow is broken down into **seven layers** that build upon each other.

The OSI model, created in **1984 by ISO**, is a reference framework that explains the process of transmitting data between computers.

### The 7 Layers of the OSI Model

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

---

## Understanding the 7 Layers of the OSI Model

### 7. Application Layer

- In this layer, our browser initiates the request to connect to the server.

### 6. Presentation Layer

- In this layer, the data will be encrypted and formatted.

### 5. Session Layer

- In this layer, a session is created between our browser and the server.
- This layer is responsible for keeping the session/connection between our browser and server active.
- If the session is inactive, the session layer will close the session and reopen it when the session becomes active.

### 4. Transport Layer

- In this layer, the data will be split into segments and their protocol will be standardized.

### 3. Network Layer

- In this layer, the segmented data will be split into packets inside the router.
- Each packet has a source and destination IP address.

### 2. Data Link Layer

- The data packets will be sent to a switch from the router.
- The packets will be turned into frames.
- Along with the source and destination IP addresses, a MAC address is also added to identify the components attached to the IP.

### 1. Physical Layer

- In the Physical Layer, the data is converted into optical signals/bit streams.
- These signals are carried through optical cables.

---

## Summary of the 7 Layers

| Layer | Name |
|:---:|---|
| 7 | Application |
| 6 | Presentation |
| 5 | Session |
| 4 | Transport |
| 3 | Network |
| 2 | Data Link |
| 1 | Physical |
