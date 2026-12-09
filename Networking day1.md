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

DNS Resolution is the process of converting a human-readable domain name into an IP address, so the computer can locate the server. It acts like a **digital phonebook**.

# How DNS Works

When a user enters a domain name like `www.google.com`,
DNS first checks the browser cache and operating system cache.
It acts like a **digital phonebook**.

If the IP address is not found, the request is sent to the
configured DNS server, which may be the home router.

The home router may check its DNS cache and forward the
request to the ISP's DNS resolver.

If the ISP resolver doesn't have the IP address cached,
it queries the Root DNS Server, TLD Server, and
Authoritative DNS Server.

Once the IP address is obtained, it is returned to the
user's device, and the browser connects to the web server
to load the website.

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

# Network Protocols and Ports

## 1. Network Protocol

A **network protocol** is a set of rules and standards that define how devices format, transmit, and receive data over a network, enabling communication between different devices.

## 2. TCP (Transmission Control Protocol)

TCP is a **connection-oriented protocol** that ensures reliable data transmission by delivering data in the correct order without loss or duplication.

## 3. UDP (User Datagram Protocol)

UDP is a **connectionless protocol** that provides faster data transmission with low overhead but does not guarantee data delivery or packet ordering.

### TCP vs UDP

| TCP | UDP |
|---|---|
| Connection-oriented | Connectionless |
| Reliable data delivery | No guaranteed delivery |
| Maintains data order | No guaranteed order |
| Higher overhead | Lower overhead |
| Example: HTTP, HTTPS, SSH | Example: DNS, online gaming, live streaming |

## 4. What is a Port?

A **port** is a logical communication endpoint used by an operating system to identify and direct network traffic to the appropriate application or service.

- Port numbers range from **0 to 65,535** (16-bit unsigned number).
- Each network service uses a specific port number to receive and process incoming traffic.
- Ports allow multiple applications to communicate over the same network connection.

**Example:** HTTP uses port `80`, while HTTPS uses port `443`.
## Important Network Ports for DevOps

| Port | Protocol / Service | Description |
|---:|---|---|
| 22 | SSH | Secure remote access to Linux servers |
| 53 | DNS | Domain name resolution |
| 80 | HTTP | Unencrypted web communication |
| 443 | HTTPS | Secure web communication |
| 3306 | MySQL | MySQL database connections |
| 5432 | PostgreSQL | PostgreSQL database connections |
| 2375 | Docker | Docker API without TLS |
| 2376 | Docker | Docker API with TLS |
| 3000 | Grafana | Monitoring dashboard |
| 3306 | MySQL | Database connections |
| 3389 | RDP | Remote access to Windows servers |
| 5000 | Flask | Flask application server (default) |
| 5432 | PostgreSQL | Database connections |
| 6379 | Redis | Redis cache connections |
| 8080 | Jenkins | Jenkins web interface (default) |
| 8443 | HTTPS | Alternative secure web access |
| 9090 | Prometheus | Monitoring and metrics collection |
| 27017 | MongoDB | MongoDB database connections |

## Port Number Ranges

| Range | Category |
|---|---|
| 0–1023 | Well-Known Ports |
| 1024–49151 | Registered Ports |
| 49152–65535 | Dynamic / Private Ports |




### IP Address vs Port

- **IP Address:** Identifies a device on a network.
- **Port Number:** Identifies the application or service running on that device.

**Tip:** An IP address identifies *where* the data should go, while a port number identifies *which application* should receive it.






