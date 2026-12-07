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

