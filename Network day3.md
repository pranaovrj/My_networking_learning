# Netmask

A **Netmask (Network Mask)** is a 32-bit number used in IPv4 networking to divide an IP address into two parts: the **Network ID** and the **Host ID**. It helps identify which network a device belongs to and which portion of the IP address identifies the device within that network.

### Example

```text
IP Address : 192.168.1.10
Netmask    : 255.255.255.0
CIDR       : /24
```

- **Network ID:** 192.168.1
- **Host ID:** 10

Here, `255.255.255.0` indicates that the first 24 bits represent the network portion, while the remaining 8 bits represent the host portion.
