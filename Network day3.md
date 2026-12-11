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

# CIDR (Classless Inter-Domain Routing)

**CIDR (Classless Inter-Domain Routing)** is a method of representing IP address ranges using a prefix length (number after `/`) instead of writing the complete subnet mask.

It determines how many bits of an IP address are reserved for the **Network ID** and how many bits are available for the **Host ID**.

## 1. Example

```text
IP Address : 192.168.1.10
CIDR       : 192.168.1.10/24
Netmask    : 255.255.255.0
```

- **/24** means the first 24 bits represent the network portion.
- Remaining 8 bits represent the host portion.

## 2. What is a CIDR Range?

A **CIDR range** represents a group of IP addresses belonging to the same network.

Example:

```text
CIDR Range: 192.168.1.0/24
```

This range contains:

- **Starting IP:** `192.168.1.0`
- **Ending IP:** `192.168.1.255`
- **Total IP Addresses:** `256`
- **Usable Host IPs:** `254`

## 3. Why Can't We Use 2 IP Addresses?

In a traditional IPv4 subnet, **2 IP addresses are reserved** for special networking purposes.

1. **Network Address:** The first IP address identifies the network itself. It cannot be assigned to an individual device.
2. **Broadcast Address:** The last IP address is used to send data to all devices within the network. It cannot be assigned to an individual device.

### Example

For the CIDR range `192.168.1.0/24`:

| IP Address | Purpose |
|---|---|
| 192.168.1.0 | Network Address (Reserved) |
| 192.168.1.1 | Usable Host IP |
| 192.168.1.2 | Usable Host IP |
| ... | ... |
| 192.168.1.254 | Usable Host IP |
| 192.168.1.255 | Broadcast Address (Reserved) |

### Calculation

```text
Total IP Addresses = 2^(32 - CIDR Prefix)

For /24:

= 2^(32 - 24)
= 2^8
= 256

Usable IP Addresses = 256 - 2
                    = 254
```

**Note:** The 2-IP reservation rule applies to traditional IPv4 subnets. Special cases such as `/31` point-to-point networks work differently.
