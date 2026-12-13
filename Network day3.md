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

# Linux Networking Commands

## 1. CIDR and Netmask Quick Reference

| CIDR | Netmask | Usable Hosts |
|---|---|---:|
| `/24` | 255.255.255.0 | 254 |
| `/25` | 255.255.255.128 | 126 |
| `/26` | 255.255.255.192 | 62 |
| `/27` | 255.255.255.224 | 30 |
| `/28` | 255.255.255.240 | 14 |
| `/29` | 255.255.255.248 | 6 |
| `/30` | 255.255.255.252 | 2 |

> **Shortcut:** Every time the CIDR prefix increases by 1, the number of available IP addresses gets cut approximately in half.

---

## 2. `ip` Command

**Purpose:** Displays and manages IP addresses, network interfaces, and routing information.

It is the modern replacement for the older `ifconfig` command.

### Check IP Address

```bash
ip addr
```

Short form:

```bash
ip a
```

**Example Output:**

```text
2: ens33:
    inet 192.168.1.100/24
```

**Meaning:**
- Interface: `ens33`
- IP Address: `192.168.1.100`
- Subnet: `/24`

**Real-Time DevOps Scenario:**

Your application is not accessible. First, check whether the server has an IP address.

```bash
ip a
```

If the interface does not have an IP address, investigate its network configuration.

---

## 3. `ping` Command

**Purpose:** Tests network connectivity between two systems using ICMP packets.

### Syntax

```bash
ping google.com
```

**Example Output:**

```text
64 bytes from google.com
time=15 ms
```

**Meaning:**
- The destination responded.
- `15 ms` indicates the round-trip time.

**Real-Time DevOps Scenario:**

Jenkins cannot download plugins. Check internet connectivity:

```bash
ping google.com
```

If it fails, investigate possible issues such as:
- DNS resolution
- Firewall rules
- Network connectivity

> Note: Some servers block ICMP requests, so a failed ping does not always mean the server is unreachable.

---

## 4. `traceroute` Command

**Purpose:** Displays the network path (hops) packets take to reach a destination.

### Install

```bash
sudo apt install traceroute
```

### Run

```bash
traceroute google.com
```

**Example Network Path:**

```text
Server
  |
Router
  |
ISP
  |
Google
```

**Real-Time DevOps Scenario:**

An application hosted on AWS is experiencing network delays.

```bash
traceroute application.com
```

Use the output to identify network hops where delays or packet loss may occur.

---

## 5. `tracepath` Command

**Purpose:** Traces the network path to a destination and helps identify network issues, including Path MTU problems.

Unlike many `traceroute` configurations, it generally does not require root privileges.

### Syntax

```bash
tracepath google.com
```

**Real-Time DevOps Scenario:**

Quickly investigate the network route from an EC2 instance to an external server without installing additional tools (if already available).

---

## 6. `ss` (Socket Statistics)

**Purpose:** Displays network socket information, including listening ports and active connections.

It is the modern replacement for `netstat`.

### Check Listening Ports

```bash
ss -tuln
```

**Options:**
- `-t` : TCP sockets
- `-u` : UDP sockets
- `-l` : Listening sockets
- `-n` : Display numerical addresses and ports

**Example Ports:**

| Port | Service |
|---|---|
| 22 | SSH |
| 80 | HTTP |
| 443 | HTTPS |

**Real-Time DevOps Scenario:**

Nginx should be listening on port 80.

```bash
ss -tuln
```

If port 80 is missing, check whether Nginx is running and listening correctly.

### Find Which Process Uses a Port

```bash
sudo ss -tulpn
```

**Example Output:**

```text
LISTEN
*:8080
users:(("java",pid=1234))
```

**Meaning:**

A Java process with PID `1234` is listening on port `8080`.

---

## 7. `netstat` Command

**Purpose:** Displays network connections, listening ports, routing information, and network statistics.

It is an older networking utility provided by the `net-tools` package.

### Check Listening Ports

```bash
sudo netstat -tulnp
```

**Displays:**
- Listening ports
- TCP and UDP connections
- Process IDs and process names

> Note: `ss` is preferred on modern Linux systems.

---

## 8. `lsof` Command

**Purpose:** Lists open files and identifies which processes are using network ports.

### Find Which Process Uses a Port

```bash
sudo lsof -i :8080
```

**Example Output:**

```text
COMMAND  PID
java     2345
```

**Meaning:**

A Java process with PID `2345` is using port `8080`.

**Real-Time DevOps Scenario:**

Tomcat fails to start because port `8080` is already occupied.

Use:

```bash
sudo lsof -i :8080
```

Identify the process occupying the port before resolving the conflict.

---

## 9. `nslookup` Command

**Purpose:** Queries DNS servers to retrieve domain name and IP address information.

### Syntax

```bash
nslookup google.com
```

**Example Output:**

```text
Address: 142.250.x.x
```

**Real-Time DevOps Scenario:**

A website opens using its IP address but not its domain name.

Check DNS resolution:

```bash
nslookup company.com
```

If resolution fails, investigate DNS configuration and DNS server availability.

---

## 10. `dig` Command

**Purpose:** Retrieves detailed DNS information, including A, AAAA, MX, and other DNS records.

It provides more detailed DNS information than `nslookup`.

### Basic DNS Lookup

```bash
dig google.com
```

### Display Only IP Addresses

```bash
dig +short google.com
```

**Real-Time DevOps Scenario:**

A Kubernetes Ingress domain is not resolving correctly.

Verify its DNS records:

```bash
dig myapp.company.com
```

---

## 11. `host` Command

**Purpose:** Performs simple DNS lookups to retrieve IP addresses associated with domain names.

### Syntax

```bash
host google.com
```

**Example Output:**

```text
google.com has address 142.250.x.x
```

Useful for quickly checking whether a domain name resolves to an IP address.

---

## 12. `curl` Command

**Purpose:** Transfers data to or from a server using URLs. It is commonly used to test HTTP APIs and application endpoints.

### Basic Request

```bash
curl https://google.com
```

### Display Only HTTP Headers

```bash
curl -I https://google.com
```

### Test a Local Application

```bash
curl http://localhost:8080
```

**Example Response:**

```text
HTTP/1.1 200 OK
```

**Real-Time DevOps Scenario:**

After deploying an application using Jenkins and Docker, use `curl` to verify whether the application is responding.

A successful HTTP `200` response indicates that the endpoint responded successfully.

---

## 13. `wget` Command

**Purpose:** Downloads files from web servers using HTTP, HTTPS, or FTP.

### Download a File

```bash
wget https://example.com/file.zip
```

### Real-Time DevOps Scenario

Download the Jenkins WAR file:

```bash
wget https://get.jenkins.io/war/latest/jenkins.war
```

The file will be downloaded into the current working directory.

---

## Quick Command Reference

| Command | Purpose |
|---|---|
| `ip a` | Display IP addresses |
| `ping` | Test network connectivity |
| `traceroute` | Trace network path |
| `tracepath` | Trace route and check Path MTU |
| `ss -tuln` | Display listening ports |
| `netstat -tulnp` | Display network connections and ports |
| `lsof -i :PORT` | Identify process using a port |
| `nslookup` | Perform DNS lookup |
| `dig` | Perform detailed DNS queries |
| `host` | Perform simple DNS lookup |
| `curl` | Test URLs and HTTP APIs |
| `wget` | Download files |
                    = 254
```

**Note:** The 2-IP reservation rule applies to traditional IPv4 subnets. Special cases such as `/31` point-to-point networks work differently.
