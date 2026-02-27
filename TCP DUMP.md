# TCP Dump Study Notes - Network Protocol Analysis
[[IP packet]]

## Overview

TCP dump is a powerful command-line packet analyzer tool used to capture and analyze network traffic for various protocols including IP, ICMP, ARP, TCP, and UDP.

---

## Tool Availability

### Platform Support

- **macOS**: Pre-installed by default
- **Linux**: Pre-installed by default on most distributions
- **Windows**: Must be downloaded and installed separately

### Key Characteristic

- Despite its name "TCP dump", it can capture and analyze almost any network protocol
- Works with protocols at various network layers (TCP, IP, ICMP, ARP, etc.)

---

## Basic Usage and Syntax

### Interface Selection

**Command Structure:**

```bash
tcpdump -i <interface_name>
```

**Example:**

```bash
tcpdump -i en0
```

### Understanding Network Interfaces

- Computers can have multiple network interfaces:
    - WiFi interface
    - LAN (Ethernet) interface
    - Docker container interfaces
    - Virtual interfaces (user-created)

**Interface Options:**

- `-i en0`: Captures traffic only on the specified interface (e.g., en0)
- `-i all`: Captures traffic on all interfaces (requires administrator privileges)

---

## Capturing ARP Traffic

### What is ARP?

- **ARP** = Address Resolution Protocol
- **Layer**: Layer 2 (Data Link Layer)
- **Purpose**: Maps IP addresses to MAC addresses
- **Key Point**: ARP has nothing to do with IP - it's a lower-level protocol

### ARP Capture Example

**Command:**

```bash
tcpdump -i en0 arp
```

**Sample Output Interpretation:**

#### ARP Announcement

```
[timestamp] ARP, announcement hostname puro
```

- Device announces its presence on the network
- Provides hostname and MAC address mapping

#### ARP Request

```
Who has gateway.home.local?
```

- A device is trying to send a packet to the router
- Doesn't know the router's MAC address
- Asks the network "Who has this IP address?"

#### Real Network Example

The instructor's home network showed:

- Amazon thermostats
- IP cameras
- Various other IoT devices
- All constantly requesting IP-to-MAC mappings

### Improving ARP Output Readability

**Problem:** TCP dump shows hostnames by default

**Solution:** Use `-n` flag to show only numbers

**Command:**

```bash
tcpdump -i en0 -n arp
```

**Improved Output:**

```
Who has 192.168.245.1? Tell 192.168.245.144
```

**Breakdown:**

- `192.168.245.1`: Target IP address being queried
- `192.168.245.144`: IP address of the requesting MacBook
- Shows actual IP addresses instead of hostnames

#### ARP Reply Example

```
Reply: MAC address is at [MAC_ADDRESS]
```

- Response from the device that has the requested IP
- Provides the MAC address for future communication

---

## Capturing ICMP Traffic

### What is ICMP?

- **ICMP** = Internet Control Message Protocol
- Used by utilities like:
    - `ping`
    - `traceroute`

### ICMP Capture Example

**Command:**

```bash
tcpdump -i en0 -n icmp
```

**Demonstration Setup:** In a separate terminal window:

```bash
ping example.com
```

### ICMP Output Analysis

**Echo Request (Outgoing Ping):**

```
192.168.245.144 > 93.184.216.34: ICMP echo request, id [unique_id], seq [sequence], length [bytes]
```

**Components:**

- **Source IP**: `192.168.245.144` (your machine)
- **Destination IP**: `93.184.216.34` (example.com)
- **Type**: ICMP echo request
- **Unique Identifier**: Used to match requests with replies
- **Sequence Number**: Increments with each ping (12, 13, 14, 15...)
- **Length**: Total IP packet size including headers

**Echo Reply (Incoming Response):**

```
93.184.216.34 > 192.168.245.144: ICMP echo reply, id [unique_id], seq [sequence], length [bytes]
```

**Key Observation:**

- Reply is the exact opposite direction
- Server responds to us with an echo reply
- Sequence numbers allow matching requests to replies

### ICMP Sequences

- Sequences increase continuously: 12, 13, 14, 15...
- Used to:
    - Match replies to requests
    - Measure round-trip time
    - Detect packet loss

---

## Verbose Mode - Deep Packet Inspection

### Enabling Verbose Mode

**Command:**

```bash
tcpdump -i en0 -n -v icmp
```

**Flag:** `-v` enables verbose mode

### Additional Information Displayed

**IP Packet Header Fields:**

1. **TOS** (Type of Service) bits
2. **TTL** (Time To Live): e.g., `ttl 64`
3. **ID**: Packet identifier
4. **Offset**: Fragmentation offset
5. **Flags**:
    - Don't Fragment (DF)
    - More Fragments (MF)
    - Fragmentation flags
6. **Protocol Field**: Number indicating the protocol
    - `proto 1` = ICMP
7. **Length**: Total IP packet length including ~20-byte header

**Example Verbose Output:**

```
IP (tos 0x0, ttl 64, id 12345, offset 0, flags [DF], proto 1, length 84)
    192.168.245.144 > 93.184.216.34: ICMP echo request, id 1234, seq 12, length 64
```

### Output Structure

- First line: IP packet header information
- Second line (indented): Parsed packet contents
- TCP dump automatically parses and identifies:
    - Protocol type (ICMP)
    - Request/reply type
    - All relevant fields

---

## Advanced Features

### Saving Packets to File

**Command:**

```bash
tcpdump -i en0 -w capture.pcap
```

**Key Points:**

- `-w` flag writes packets to a file
- **File Format**: Binary (not plain text)
- **Use Case**: Save traffic for later analysis
- **Reading Back**: Requires TCP dump to read the file
- **Common Practice**: Share pcap files with other analysts

### Reading from File

```bash
tcpdump -r capture.pcap
```

---

## Filtering Traffic

### The Problem

When monitoring multiple connections simultaneously, output becomes overwhelming with mixed traffic from different sources.

### Filtering by Source IP

**Scenario:** Pinging both example.com and google.com simultaneously

**Without Filter:**

```bash
tcpdump -i en0 -n icmp
```

Result: Mixed output from both destinations

**With Source Filter:**

```bash
tcpdump -i en0 -n icmp src 93.184.216.34
```

**Breakdown:**

- `src`: Keyword for source IP filtering
- `93.184.216.34`: IP address of example.com
- **Captures**: Only packets FROM this IP address (echo replies)
- **Does NOT Capture**: Packets TO this address (echo requests)

**Result:** Clean output showing only example.com traffic

### Filtering by Destination IP

**Command:**

```bash
tcpdump -i en0 -n icmp dst 93.184.216.34
```

**Captures:** Only packets going TO this destination

### Combining Filters (OR Logic)

**Command:**

```bash
tcpdump -i en0 -n icmp src 93.184.216.34 or dst 93.184.216.34
```

**Logic:**

- Captures packets if source = specified IP **OR** destination = specified IP
- Shows bidirectional traffic (both requests and replies)
- Complete conversation view

---

## Important Protocol Layer Notes

### IP Protocol Characteristics

- **No Port Concept**: Ports don't exist at the IP layer
- **Only Contains:**
    - Source IP address
    - Destination IP address
    - Few other headers (TTL, protocol, flags, etc.)

### Where Ports Are Introduced

- **Layer**: Transport Layer
- **Protocols**: TCP and UDP
- **Note**: Covered in a separate section of the course

### Protocol Stack Reminder

```
Application Layer
    ↓
Transport Layer (TCP/UDP) ← Ports introduced here
    ↓
Network Layer (IP) ← No ports, just IP addresses
    ↓
Data Link Layer (ARP) ← MAC addresses
```

---

## Practical Examples Summary

### Example 1: Basic ARP Capture

```bash
tcpdump -i en0 arp
```

**Shows:** Hostname-based ARP announcements and requests

### Example 2: Numeric ARP Capture

```bash
tcpdump -i en0 -n arp
```

**Shows:** IP addresses and MAC addresses without hostname resolution

### Example 3: Basic ICMP Capture

```bash
tcpdump -i en0 -n icmp
```

**While running:** `ping example.com` **Shows:** Echo requests and replies with basic information

### Example 4: Verbose ICMP Capture

```bash
tcpdump -i en0 -n -v icmp
```

**Shows:** Detailed IP header fields (TTL, flags, protocol, etc.)

### Example 5: Filtered ICMP by Source

```bash
tcpdump -i en0 -n icmp src 93.184.216.34
```

**While running:** `ping example.com` and `ping google.com` **Shows:** Only replies from example.com

### Example 6: Bidirectional Filter

```bash
tcpdump -i en0 -n icmp src 93.184.216.34 or dst 93.184.216.34
```

**Shows:** All traffic to/from example.com (requests and replies)

---

## Command Reference Sheet

### Essential Flags

|Flag|Purpose|Example|
|---|---|---|
|`-i`|Specify interface|`-i en0`|
|`-n`|Show numbers, not hostnames|`-n`|
|`-v`|Verbose mode (more details)|`-v`|
|`-w`|Write to file|`-w capture.pcap`|
|`-r`|Read from file|`-r capture.pcap`|

### Filter Expressions

|Expression|Purpose|Example|
|---|---|---|
|`arp`|Capture only ARP|`tcpdump arp`|
|`icmp`|Capture only ICMP|`tcpdump icmp`|
|`src [IP]`|Filter by source IP|`src 93.184.216.34`|
|`dst [IP]`|Filter by destination IP|`dst 93.184.216.34`|
|`or`|Logical OR operator|`src 1.2.3.4 or dst 1.2.3.4`|

### Getting Help

```bash
man tcpdump
```

Shows complete manual with all available options and filters

---

## Key Takeaways

1. **TCP dump is protocol-agnostic** - despite its name, it works with many protocols
2. **Layer awareness matters** - ARP is Layer 2, ICMP is Layer 3
3. **Filtering is essential** - use expressions to focus on relevant traffic
4. **Verbose mode reveals details** - use `-v` to see IP header fields
5. **Save for analysis** - use `-w` to capture traffic for later review
6. **No ports in IP** - ports are a transport layer (TCP/UDP) concept
7. **Sequence numbers track conversations** - especially important in ICMP
8. **Numeric mode is clearer** - `-n` flag prevents DNS lookups and shows raw IPs

---

## Study Tips

1. **Practice with real traffic**: Run TCP dump while browsing or pinging
2. **Start simple**: Master basic captures before adding filters
3. **Compare outputs**: Try same capture with and without `-v` flag
4. **Read the manual**: `man tcpdump` contains detailed documentation
5. **Experiment with filters**: Try different combinations of src, dst, and protocols
6. **Understand the layers**: Remember which protocols operate at which layer
7. **Watch sequence numbers**: Track how they increment in ICMP
8. **Analyze real scenarios**: Capture traffic during actual network operations

---

## Common Use Cases

1. **Debugging network connectivity**: See if packets are being sent/received
2. **Security analysis**: Monitor for suspicious traffic patterns
3. **Performance troubleshooting**: Identify packet loss or delays
4. **Learning protocols**: Understand how protocols work in practice
5. **Network documentation**: Capture and save traffic for documentation
6. **Protocol development**: Test new protocol implementations
7. **Forensics**: Analyze captured traffic after incidents

---

## End of Notes

These notes cover the complete TCP dump lecture including all examples, demonstrations, and practical applications discussed. Use these for revision and hands-on practice with the tool.