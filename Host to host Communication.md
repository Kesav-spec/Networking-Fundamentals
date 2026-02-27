[[OSI Model]]
# Host-to-Host Communication - Complete Study Notes

## Overview

This lecture covers the fundamental concepts of how hosts communicate with each other at the lowest networking levels (Layer 2 and Layer 3 concepts).

---

## 1. MAC Addresses (Media Access Control)

### What is a MAC Address?

- **Definition**: A unique identifier assigned to network interface cards (NICs)
- **Purpose**: Lowest level of communication between network devices
- **Uniqueness**: Every network device has a globally unique MAC address
- **Examples from lecture**:
    - MAC addresses are shown in simplified form (e.g., A, B, C, D)
    - Real MAC addresses are longer (multiple bytes)

### How to Find Your MAC Address

- Check your network properties
- Virtual machines (VMs) get virtual MAC addresses created automatically

### Layer 2 Communication

- MAC addresses operate at Layer 2 of the OSI model
- This is the data link layer

---

## 2. The Problem with MAC Addresses

### Mesh Network Communication

**Scenario**: In a mesh network where everyone is connected to each other:

- When Host A sends a message to Host B
- **EVERYONE on the network receives the message**
- Each host must check if the message is for them

### The Message Delivery Process

1. Host A broadcasts: "Message for MAC address B"
2. All hosts (B, C, D, etc.) receive the frame
3. Each host goes to Layer 2 to check the destination MAC address
4. Host C checks: "Is this for me? No, I'm C. DROP IT."
5. Host D checks: "Is this for me? No, I'm D. DROP IT."
6. Host B checks: "Is this for me? Yes, I'm B. ACCEPT IT."
7. Host B sends the frame up to higher layers (Layer 3, Layer 4, etc.)

### Security Issues with MAC Address Broadcasting

#### Wi-Fi Security Problems

- **Public Wi-Fi operates like a mesh network**
- All devices on the Wi-Fi network receive all MAC addresses
- Unlike wired connections where you're directly connected to specific machines
- In Wi-Fi: "Everyone is connected, everyone will get the MAC address"

#### Network Sniffing

- **Historical issue**: Password sniffing on public Wi-Fi
    
- **How it worked**:
    
    1. Attacker runs a "sniffer" program
    2. Sniffer receives frames even if not addressed to them
    3. Instead of dropping frames, attacker captures them
    4. Attacker thinks: "This is not for me, but I want this beautiful frame. Give it to me. Give me that frame. I need it."
    5. This allowed stealing of unencrypted data and passwords
- **Current status**: "It doesn't happen anymore" (due to encryption)
    
- **Key principle**: "As long as the data passes through you" - sniffing is possible
    

### Scalability Problem

- **Challenge**: "Imagine millions of machines. Can you connect with each other?"
- **Problem**: Cannot scale by sending data to everyone
- **Need**: Eliminate the need to broadcast to all machines
- MAC addresses are random and don't provide routing information
- No information about WHERE to send or WHERE NOT to send

---

## 3. The Need for IP Addresses

### Why We Need IP Addresses

> "We need routability. I don't know if that's a word I, I just used it. So I'm sorry if it's not a word, but we need to route the IP address."

**Instructor's philosophy**: "We only invent things when we absolutely need it." _(Note: Instructor even "spoke in a British accent just to understand it")_

### Common Misconception Addressed

**Question**: "MAC addresses are supposed to be global. Why do we need IP addresses?"

- Your iPhone has a unique global MAC address
- Your fridge has a unique global MAC address
- No two machines have the same MAC address
- **So why complicate our lives with another address?**

**Answer**: Because of **routability**

### The Global Routing Problem

**Scenario**: Someone gives you their MAC address from across the globe

- **Problem**: "Absolutely no way you're going to get it"
- **Why**: You would need to scan the entire network to find it
- **Database analogy**: "It's just like scanning the whole entire table is slower than using an index"
- **Solution**: Need to "slash the number of machines that we need to scan"

---

## 4. IP Address Structure

### Two-Part Architecture

An IP address has **two parts**:

1. **Network portion** - Identifies which network
2. **Host portion** - Identifies which host on that network

### Size and Capacity

- **Total size**: 4 bytes (32 bits for IPv4)
- **Capacity**: Describes ~4 billion devices
- **Efficiency**: Don't scatter/scan all 4 billion devices

### How IP Routing Works

1. Use the **network portion** to eliminate many networks
2. Send packet only to the destination network
3. Within that network, use the **host portion** to find the specific host
4. **Important**: Still need MAC addresses at the local level for frame delivery

---

## 5. Network Example: Two Networks Communicating

### Network Setup

**Network 1 (N1)**:

- Contains hosts A, B, C

**Network 2 (N2)**:

- Contains additional hosts
- Connected to Network 1 via a router

**Router**:

- Operates at Layer 3 (network layer)
- Needs to see IP packets to read addresses
- Allows networks to communicate together

### Communication Flow

**Example**: Host A (on network 1) wants to talk to Host B (on network 2)

1. A sends packet to router
2. Router examines IP address
3. Router forwards packet to B

---

## 6. IP Address Examples and Network Identification

### Sample IP Addresses from Lecture

- `192.168.1.23`
- `192.168.1.2`
- `192.168.1.21`
- `192.168.2.x` (different network)

### Network vs Host Portions

#### Example Network: 192.168.1.x/24

- **Network portion**: First 24 bits (192.168.1)
- **Host portion**: Last 8 bits (the final number)
- **Shared network part**: 192.168.1
- **Different hosts**: .23, .2, .21, etc.

#### Different Network Example

- `192.168.2.x` is a **different network**
- Network portion changed (192.168.2 vs 192.168.1)

---

## 7. Subnet Masks and CIDR Notation

### The /24 Notation (CIDR)

- **Slash notation**: /24 means "first 24 bits are the network"
- **Range**: Can use 1 bit to 31 bits for network portion
- **Total bits available**: 32 bits (4 bytes × 8 bits)

### Historical Context: Classful Addressing

#### Old System (Classful)

- **Class A, Class B, Class C** networks
- **Problem**: "They made a mistake" - wasteful use of IP addresses
- **Instructor's note**: "Personally, I don't... I never seen them used."
- "I don't want to explain things that you're not going to mention in reality"
- "It's theoretical at the end of the day"

#### Modern System (Classless)

- **CIDR (Classless Inter-Domain Routing)**
- **Flexibility**: "Let me know how many bits is your network"
- Can specify exactly how many bits for network vs host

### Subnet Mask Function

**Purpose**: Determine if two IP addresses are on the same network

**How it works**:

1. Apply the subnet mask to both IP addresses
2. Compare the results
3. **Same result** = Same network
4. **Different result** = Different networks

---

## 8. Routing Decisions

### Same Network Communication

- If subnet mask results match: Communicate directly on local network
- Use MAC addresses for delivery

### Different Network Communication

**Scenario**: 192.168.1.23 wants to talk to 192.168.2.22

1. Apply subnet mask (/24)
2. Results are different (192.168.1 ≠ 192.168.2)
3. **Decision**: "All bets are off. Send it to the router."
4. Router is your **gateway**
5. Gateway handles routing to other networks
6. Router "changes things in the process"

### Efficiency Gain

**Without routing logic**:

- Would need to scan through all machines sequentially
- Example given: "You have to scan six machines just to find that"

**With routing**:

- Router knows exactly where the destination machine is
- Sends packet immediately to correct network
- Much more efficient

---

## 9. Ports - Application-Level Addressing

### The Problem: Multiple Applications per Host

**Scenario**: Packet arrives at the correct host

- Host receives the packet (router did its job)
- **But**: Machine runs many applications
- "My machine's not really running one thing. No, it has all sorts of things."
- **Question**: Which application should receive this packet?

### What are Ports?

**Definition**: Fine-grained level control beyond IP addresses

- Used in addition to IP addresses
- Identify specific processes/applications on a host

### Port Examples from Lecture

All running on the **same server**, **same IP address**:

- **Port 80**: HTTP request
- **Port 53**: DNS request
- **Port 22**: SSH request

### Port Types

1. **Destination Port**: Where the packet needs to go (which process)
2. **Source Port**: Where the response should be sent back

### Why Ports are Critical

- Host has "thousands of processes"
- Need to know "where exactly you need to go"
- Allows multiple services on one machine

---

## 10. Localhost Concept

### What is Localhost?

**Note**: Instructor wished they "added another slide to talk about localhost"

### Localhost Characteristics

- **IPv4 address**: 127.0.0.1
- **IPv6 address**: ::1 (colon colon one)
- **Purpose**: Loopback address
- "Never leaves the machine"
- "You're talking to the same IP address"

### Use Cases

**Example**: Local database server

- Listen on localhost
- Send requests to localhost
- **Security**: "Nobody else can talk to this machine because we listened on localhost"
- Only the local machine can connect

---

## 11. Lecture Summary and Key Concepts

### Main Topics Covered

1. **IP addresses** - Why we need them (routability)
2. **MAC addresses** - Lowest level communication
3. **Problem with MAC addresses** - Broadcasting to everyone
4. **Why IP addresses were introduced** - Solve routing problems
5. **Ports** - Application-level addressing
6. **Networks concept** - What it means to be on different networks
7. **Network communication** - Same network vs different network packets

### Fundamental Building Blocks

According to the instructor, these are "really critical to understand":

- **IP address**
- **MAC address**
- **Network**
- **Host**
- **Port**

**Instructor's note**: "Simple things. You deal with them on a daily basis."

---

## 12. Instructor's Teaching Philosophy

### The "Why" Approach

**Instructor's explanation**: "I say, why do we need something? And I just why, you know."

**Reasoning**:

- "Maybe a little bit annoying. I'm sorry."
- **Personal experience**: "I personally ran into these questions before"
- Was frustrated asking: "Why do we need ports? Why do we need IP addresses? Why do we need a network?"
- **Goal**: "Frame them in a way so that I have an answer that will reveal and demystify things"
- "Let me know if this helps or not"

### Target Audience

Who needs to understand these concepts:

- **Backend engineers**
- **Network engineers**
- **Frontend developers** - "You send port requests or requests to port all the time"
- "You specify the IP address as well"

---

## 13. Real-World Applications

### Daily Usage Examples

- Sending HTTP requests to specific ports
- Specifying IP addresses in applications
- Running local development servers
- Connecting to databases
- SSH connections to remote servers

### Security Considerations

- Public Wi-Fi vulnerabilities (historical)
- Network sniffing risks
- Importance of encryption
- Localhost security for development

---

## 14. Additional Technical Details

### Layer Model References

- **Layer 2**: Data Link Layer (MAC addresses)
- **Layer 3**: Network Layer (IP addresses, routers)
- **Layer 4**: Transport Layer (ports)

### Frame Delivery

- Frames are passed up through layers when accepted
- Layer 2 → Layer 3 → Layer 4 (and beyond if necessary)

### RPC Mention

**Context**: Example of host-to-host communication

- "I'm sending an RPC call"
- "Hey, B, do my work for me, please"
- Illustrates request/response pattern

---

## Key Takeaways for Studying

1. **Understand the progression**: MAC → IP → Ports (each solves a specific problem)
2. **Know the "why"**: Each technology was invented to solve a specific limitation
3. **Scalability matters**: Solutions must work for millions of machines
4. **Security awareness**: Broadcasting creates vulnerabilities
5. **Layered approach**: Different layers handle different aspects of communication
6. **Practical application**: These concepts underpin all network communication you do daily

---

## Study Tips

- Review the routing example with two networks
- Practice subnet mask calculations
- Understand when packets stay local vs go to router
- Remember the security implications of mesh networks
- Know common port numbers (80, 53, 22, etc.)
- Understand localhost (127.0.0.1) use cases

---

_Notes compiled from lecture transcript on Host-to-Host Communication_