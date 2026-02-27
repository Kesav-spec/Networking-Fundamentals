# UDP Study Notes
[[IP Protocol]]

## User Datagram Protocol

---

## Overview

**UDP (User Datagram Protocol)** is a Layer 4 (Transport Layer) protocol that sits on top of the Internet Protocol (IP).

### Key Characteristics

- **Simple protocol** for sending and receiving data
- **Stateless** - no state stored on server or in routers
- **Connectionless** - no prior communication required
- **Minimal overhead** - only 8-byte header (compared to IP's 20-byte header)

---

## Core Concept: Ports

UDP introduces the ability to **address processes within a host** using ports.

### How It Works

- Single IP address can run multiple applications
- Each application is identified by a unique **port number**
- Same IP address can receive multiple requests for different applications
- **Port** = unique identifier for the application/process

### Port Components

Every UDP datagram requires:

1. **Source Port** - identifies sending application (needed for responses)
2. **Destination Port** - identifies receiving application
3. **Source IP** - sender's IP address
4. **Destination IP** - receiver's IP address

This **4-tuple** (Source IP:Port, Destination IP:Port) uniquely identifies each communication.

---

## Multiplexing & Demultiplexing

### Multiplexing

- Take **multiple inputs** (from different apps/ports)
- Combine into **one output** (single IP packet on the wire)

### Demultiplexing

- Take **one input** (incoming IP packet)
- Distribute to **multiple outputs** (different target applications)

**Example**: Multiple apps (Port 53, Port 68, Port 69) all send data through one IP address to different destinations.

---

## Advantages

1. **No connection establishment required** - just send data
2. **Low overhead** - minimal header size
3. **Fast** - no handshaking or connection management
4. **Stateless** - no server-side state management

---

## Disadvantages

1. **No guaranteed delivery** - packets may be lost
2. **No ordering** - packets may arrive out of order
3. **No flow control** - no built-in congestion management
4. **No error correction** - no automatic retransmission

---

## Common Use Cases

### 1. Video Streaming

- **Why**: Occasional frame drops acceptable
- Lost frames cause minor distortion rather than blocking
- Speed more important than 100% accuracy

### 2. VPN (Virtual Private Network)

- **Why**: Avoids "TCP meltdown" (retransmission of retransmissions)
- Most VPNs use UDP or IP-in-IP encapsulation
- VPN encrypts inner IP packet within outer IP packet
- ISP only sees packets going to VPN server, not final destination

### 3. DNS (Domain Name System)

- **Port**: 53 (well-known DNS port)
- Resolves hostnames (google.com) to IP addresses
- **Security risk**: DNS poisoning - attacker intercepts UDP packets and modifies responses to redirect traffic

### 4. WebRTC (Web Real-Time Communication)

- Peer-to-peer communication in browsers
- Uses UDP for real-time audio/video
- **Note**: Raw UDP sockets not directly exposed in browsers for security

### 5. Gaming

- **Why**: Low latency critical, occasional packet loss acceptable
- Avoids TCP overhead for real-time gameplay

### 6. Custom Applications

- Any scenario where you need speed over reliability
- Peer-to-peer applications
- Applications that implement their own reliability layer

---

## UDP vs TCP Comparison

| Feature     | UDP            | TCP                  |
| ----------- | -------------- | -------------------- |
| Connection  | Connectionless | Connection-oriented  |
| State       | Stateless      | Stateful             |
| Reliability | No guarantees  | Guaranteed delivery  |
| Ordering    | No ordering    | Ordered delivery     |
| Speed       | Faster         | Slower               |
| Header Size | 8 bytes        | 20+ bytes            |
| Use Case    | Speed-critical | Reliability-critical |

---

## UDP Packet Structure

### Header Components (8 bytes total)

1. **Source Port** (2 bytes)
2. **Destination Port** (2 bytes)
3. **Length** (2 bytes)
4. **Checksum** (2 bytes)
5. **Data** (variable length)

### Layer Structure

- **Layer 3 (Orange)**: IP header with source/destination IP addresses
- **Layer 4 (Green)**: UDP header with source/destination ports
- **Payload**: Application data

---

## Example Communication Flow

### Scenario

- App 1 on 10.0.0.1:5555 sends data to App X on 10.0.0.2:53

### Outgoing Packet

```
IP Layer:
  Source IP: 10.0.0.1
  Destination IP: 10.0.0.2

UDP Layer:
  Source Port: 5555
  Destination Port: 53
  Data: [application payload]
```

### Response Packet

```
IP Layer:
  Source IP: 10.0.0.2
  Destination IP: 10.0.0.1

UDP Layer:
  Source Port: 53
  Destination Port: 5555
  Data: [response payload]
```

---

## Security Considerations

### DNS Poisoning

- Attacker intercepts UDP DNS requests
- Sends fake response with malicious IP address
- User redirected to attacker's server instead of legitimate site
- **Prevention**: DNSSEC, DNS-over-HTTPS (DoH), DNS-over-TLS (DoT)

### General UDP Vulnerabilities

- No authentication built-in
- Easy to spoof source addresses
- Susceptible to amplification attacks (DDoS)
- No built-in encryption

---

## Key Takeaways

✓ UDP is **simple, fast, and stateless**  
✓ Ideal for applications where **speed > reliability**  
✓ Uses **ports** to identify applications on a host  
✓ **No connection setup** - just send packets  
✓ **No guarantees** - packets may be lost or arrive out of order  
✓ Perfect for **streaming, gaming, DNS, VPNs, real-time communication**  
✓ Avoid for scenarios requiring **guaranteed delivery** (use TCP instead)

---

## Questions to Review

1. Why does UDP need both source and destination ports?
2. What is the difference between multiplexing and demultiplexing?
3. Why is UDP preferred over TCP for VPNs?
4. What is DNS poisoning and how does it exploit UDP?
5. How does the 4-tuple uniquely identify a UDP communication?
6. Why is UDP called "stateless"?

---

_Next Topic: UDP Packet Anatomy (detailed header structure)_