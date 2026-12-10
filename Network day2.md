# IPv4 (Internet Protocol Version 4)

## 1. Introduction to IPv4

**IPv4** stands for **Internet Protocol Version 4**.

It is a widely used version of the Internet Protocol that assigns **32-bit logical addresses** to network interfaces, enabling communication between devices across interconnected networks.

IPv4 operates at the **Network Layer (Layer 3)** of the OSI model and is responsible for addressing and routing data packets between networks.

### Key Features of IPv4

- IPv4 uses a **32-bit addressing system**.
- It consists of **four octets**, each containing 8 bits.
- Each octet represents a decimal value ranging from **0 to 255**.
- The four octets are separated by periods (`.`).
- This representation is known as **dotted-decimal notation**.
- IPv4 supports approximately **4.3 billion addresses**.
- It enables communication between devices on local and global networks.
- IPv4 supports **unicast, broadcast, and multicast** communication.

### Example

```text
IPv4 Address: 192.168.0.1
```

---

## 2. IPv4 Address Structure

An IPv4 address is a **32-bit numerical address** divided into four 8-bit sections called **octets** or **bytes**.

Each octet contains eight binary digits (0 or 1).

The four octets are separated by periods, forming dotted-decimal notation.

### Example

```text
185.107.80.231
```

### IPv4 Address Breakdown

| Octet | Decimal Value | Binary Representation | Bits |
|-------|---------------|-----------------------|------|
| First Octet | 185 | 10111001 | 8 |
| Second Octet | 107 | 01101011 | 8 |
| Third Octet | 80 | 01010000 | 8 |
| Fourth Octet | 231 | 11100111 | 8 |
| **Total** | | | **32** |

### Binary Representation

```text
Decimal:
185      . 107      . 80       . 231

Binary:
10111001 . 01101011 . 01010000 . 11100111

          8 bits × 4 octets = 32 bits
```

### Important Points

- **32-Bit Structure:** Four octets, each containing 8 bits.
- **Value Range:** Each octet represents values from 0 to 255.
- **Binary Representation:** Each octet consists of eight binary digits.
- **Dotted-Decimal Notation:** Four decimal values separated by periods.
- **Example:** `185.107.80.231` contains four decimal octets.

---

## 3. Why Does Each Octet Range from 0 to 255?

Each octet contains **8 bits**.

A bit can have one of two values:

```text
0 or 1
```

The number of possible combinations is:

```text
2^8 = 256
```

Therefore, each octet can represent 256 different values.

```text
Minimum Value = 0
Maximum Value = 255
```

### Binary Examples

| Decimal | Binary |
|---------|--------|
| 0 | 00000000 |
| 1 | 00000001 |
| 10 | 00001010 |
| 100 | 01100100 |
| 192 | 11000000 |
| 255 | 11111111 |

### Example

```text
192.168.1.10
```

Binary representation:

```text
11000000.10101000.00000001.00001010
```

Total:

```text
8 + 8 + 8 + 8 = 32 bits
```

---

## 4. Total Number of IPv4 Addresses

IPv4 uses a 32-bit addressing system.

The total number of possible IPv4 addresses is calculated using:

```text
2^32
```

Result:

```text
4,294,967,296
```

Therefore:

**IPv4 provides approximately 4.3 billion possible addresses.**

> Note: Not all IPv4 addresses are available for public internet use. Some address ranges are reserved for private networks, loopback, multicast, and other special purposes.

---
# Private IP Address and Public IP Address

## 1. Private IP Address

A **Private IP Address** is an IP address used to identify
devices within a local network, such as a home, office,
or organization.

Private IP addresses cannot be directly accessed
over the public internet.

### Example
192.168.1.10

### Private IP Address Ranges
- 10.0.0.0 to 10.255.255.255
- 172.16.0.0 to 172.31.255.255
- 192.168.0.0 to 192.168.255.255

---

## 2. Public IP Address

A **Public IP Address** is a globally unique IP address
used to identify a device or network on the internet.

Public IP addresses are typically assigned by an
Internet Service Provider (ISP).

### Example
8.8.8.8

---
# Static IP Address vs Dynamic IP Address

## 1. Static IP Address

A **Static IP Address** is an IP address that remains
the same unless manually changed by the user or
network administrator.

It is commonly used for servers, printers, and
network devices.

### Example:
- A database server is assigned `192.168.1.10`.
- This IP address remains fixed.
- Other devices can consistently connect to the server.

## 2. Dynamic IP Address

A **Dynamic IP Address** is an IP address that is
automatically assigned by a DHCP (Dynamic Host
Configuration Protocol) server.

The IP address is assigned for a specific period
called the **Lease Time**.

After the lease expires or the device reconnects,
the IP address may change.

### Example:
- A laptop connects to home Wi-Fi.
- The DHCP server assigns `192.168.1.105`.
- Later, the laptop may receive `192.168.1.110`.

## Key Difference

- **Static IP:** Manually configured and remains fixed.
- **Dynamic IP:** Automatically assigned and may change.

## Important Note

Dynamic IPv4 addresses are commonly assigned using DHCP.

IPv6 addresses can be assigned dynamically using
DHCPv6 or SLAAC.

# What is Subnetting?

Subnetting is the process of dividing a large network into smaller networks called subnets to improve IP address utilization, network performance, security, and management.

## Why Do We Use Subnetting?

1. **Efficient IP utilization:** Reduces IP address wastage.
2. **Better performance:** Reduces broadcast traffic.
3. **Improved security:** Helps isolate different network segments.
4. **Easy management:** Makes networks easier to organize and troubleshoot.


