[[IP Protocol]]
# ARP (Address Resolution Protocol) - Study Notes

## 1. What is ARP?

**Definition**: Address Resolution Protocol - a protocol used to map IP addresses to MAC addresses

**Key Classification**:

- Not entirely an IP protocol, but works alongside IP
- Used to identify IP information (specifically IP addresses)

---

## 2. Foundation Concepts: MAC vs IP Addresses

### Why We Have Both MAC and IP Addresses

**MAC Addresses:**

- Global identifiers for network devices
- Unique hardware addresses

**IP Addresses:**

- Used for routing and indexing
- Eliminate the need to scan the whole internet
- Allow us to route traffic efficiently
- Help eliminate half of the networks during routing
- Enable immediate routing to desired destinations

**The Problem:**

- If we only used MAC addresses, we'd be scanning the entire internet constantly
- We need a hierarchical system for efficient routing

---

## 3. The Core Problem ARP Solves

### What Users Know vs What's Needed

**Typical User Knowledge Flow:**

1. Users know **hostnames** (e.g., google.com)
2. DNS converts hostname → **IP address**
3. Users almost never know or memorize **MAC addresses**

**The Gap:**

- We know the IP address (from DNS)
- We DON'T know the MAC address
- But we NEED the MAC address to send frames (Layer 2)

**Solution**: ARP maps IP addresses down to MAC addresses

---

## 4. ARP Table

### Definition

A **cached representation** that maps IP addresses to MAC addresses

### Purpose

- Stores previously resolved IP-to-MAC mappings
- Prevents repeated ARP requests for known hosts
- Acts as a lookup cache

---

## 5. Detailed Example #1: Local Network Communication

### Scenario Setup

**Network Configuration:**

- Host A: IP = 10.0.0.2, MAC = AA:07
- Host B: IP = 10.0.0.3, MAC = BB:33
- Host wants to send GET request to port 80 (HTTP)

### The Request Structure (Layer by Layer)

**Layer 7 (Application):**

- GET request
- Destination port: 80

**Layer 4 (Transport - TCP Segment):**

- Destination port: 80
- Source port: 231 (so server knows where to send response)

**Layer 3 (Network - IP Packet):**

- Destination IP: 10.0.0.3
- Source IP: 10.0.0.2

**Layer 2 (Data Link - Frame):**

- Destination MAC: BB:33
- Source MAC: AA:07

### Simplified Notation Used in Examples

- First two MAC digits represent the host (AA, BB, CC, etc.)
- Last digit of IP represents host number (2 = 10.0.0.2, 3 = 10.0.0.3)
- Ports removed for simplicity

---

## 6. Example #2: First-Time Communication (ARP Request)

### Scenario

Host 2 (10.0.0.2) wants to send to Host 5 (10.0.0.5)

### Step-by-Step Process

**Step 1: Check if Destination is on Same Subnet**

- Host 2 applies subnet mask to 10.0.0.5
- Determines: YES, same subnet
- **Important**: This check ALWAYS happens first

**Step 2: Check ARP Table**

- Host 2 checks its ARP table
- Question: "Do I have the MAC address for 10.0.0.5?"
- Answer: NO (never communicated before)
- Current ARP table only contains: Host 2's own entry

**Step 3: ARP Request (Broadcast)**

- Host 2 sends **broadcast message** to ALL machines on network
- Message: "Who has the MAC address for IP 10.0.0.5?"
- ALL hosts receive this broadcast:
    - Host 1 receives it
    - Host 3 receives it
    - Host 4 receives it
    - Host 5 receives it

**Step 4: ARP Reply (Unicast)**

- Host 5 responds: "It's me! My MAC is DD:DD"
- Only Host 5 replies

**Step 5: Update ARP Table**

- Host 2 immediately updates its ARP table
- Adds entry: 10.0.0.5 → DD:DD

**Step 6: Send Frame**

- Host 2 now inserts DD:DD as destination MAC address
- Frame can be sent successfully

**Step 7: Future Communications**

- Next time Host 2 wants to talk to Host 5:
    - No broadcast needed
    - Uses cached entry from ARP table
    - Direct communication

---

## 7. Example #3: Remote Communication (Gateway Routing)

### Scenario

Host 2 wants to communicate with server at 1.2.3.4 (different network, other side of world)

### Step-by-Step Process

**Step 1: Subnet Check (ALWAYS FIRST)**

- Question: "Is 1.2.3.4 on my subnet?"
- Host 2 applies subnet mask to 1.2.3.4
- Answer: NO, different network

**Step 2: Decision - Use Gateway**

- Since destination is NOT on local subnet
- Must send to **gateway** (router)
- Gateway will forward the packet
- Gateway knows (or will find) the route to destination

**Step 3: Gateway Routing Concept**

- Even if gateway doesn't know exact route
- Gateway knows someone who does
- Routing hierarchy handles the rest

**Step 4: Need Gateway's MAC Address**

- To send to gateway, need its MAC address
- Treat gateway like any other local host
- Gateway IP (example): 10.0.0.1

**Step 5: How Host Knows Gateway IP**

- Gateway IP is **pre-configured** on the machine
- You can check your device settings to see it
- It's "baked into your machine"

**Step 6: ARP for Gateway**

- Check ARP table for 10.0.0.1
- If not there, send ARP broadcast
- Question: "Who has IP 10.0.0.1?"

**Step 7: Gateway Responds**

- Gateway replies with its MAC (e.g., FF:FF)
- Host 2 updates ARP table
- Adds: 10.0.0.1 → FF:FF

**Step 8: Frame Construction**

- **Destination MAC**: Gateway's MAC (FF:FF)
- **Source MAC**: Host 2's MAC (AA:07)
- **IP packet inside contains**:
    - Destination IP: 1.2.3.4 (final destination)
    - Source IP: 10.0.0.2

**Step 9: NAT (Network Address Translation)**

- Source IP 10.0.0.2 (private) cannot be used on internet
- Remote server wouldn't know how to reply
- Gateway performs NAT:
    - Replaces source IP with gateway's public IP
    - Keeps track of connection for return traffic
- (NAT covered in future lectures)

---

## 8. Security Concern: ARP Poisoning

### The Vulnerability

**The Attack Vector:**

- ARP broadcasts are sent to ALL machines
- ANY machine can respond to ARP request
- No built-in authentication

### Attack Scenario

**Legitimate Flow:**

- Host asks: "Who has 10.0.0.1 (gateway)?"
- Real gateway responds: "Me! MAC is FF:FF"

**Attack Flow:**

- Host asks: "Who has 10.0.0.1 (gateway)?"
- **Malicious Host 4** responds: "Me! MAC is CC:CC" (FAKE)
- Host 4 pretends to be the gateway

### Consequences

- All traffic meant for gateway goes to attacker (Host 4)
- Attacker intercepts all internet-bound traffic
- Can perform:
    - Man-in-the-middle attacks
    - Data theft
    - Traffic monitoring
    - Session hijacking

### Why It's Dangerous

- Broadcast nature of ARP
- No verification of responses
- Trust-based system
- Can redirect ALL traffic

---

## 9. Key Takeaways Summary

### Core Principles

1. **ARP Purpose**: Maps IP addresses to MAC addresses
    
2. **Why ARP is Needed**:
    
    - Frames (Layer 2) require MAC addresses
    - We typically only know IP addresses
    - MAC addresses are rarely known/memorized
3. **ARP Table**:
    
    - Cache of IP-to-MAC mappings
    - Prevents repeated broadcasts
    - Improves efficiency
4. **Subnet Check is Critical**:
    
    - ALWAYS first step
    - Determines local vs remote communication
    - Different behavior for each case
5. **Local Communication**:
    
    - Same subnet → ARP for destination host
    - Direct MAC address resolution
6. **Remote Communication**:
    
    - Different subnet → ARP for gateway
    - Gateway handles routing
    - NAT translates addresses
7. **Security Risk**:
    
    - ARP poisoning is real threat
    - No built-in authentication
    - Can redirect all traffic

---

## 10. Advanced Use Cases

### Virtual Router Redundancy Protocol (VRRP)

**Concept**: Multiple machines share one IP address

**How It Works:**

- One IP address assigned to group of machines (e.g., 7 machines)
- All machines can answer ARP requests for that IP
- Load balancing and high availability

**Benefits:**

- IP address never changes
- If one machine fails:
    - Traffic automatically routes to backup
    - No downtime
    - Seamless failover

**ARP's Role:**

- Multiple machines can respond to "Who has this IP?"
- One machine is "online" (primary)
- Others are "offline" (backup)
- When primary fails:
    - Stops responding to ARP
    - Backup takes over
    - Starts responding to ARP requests

**Applications:**

- High availability systems
- Load balancing
- Fault tolerance
- No single point of failure

---

## 11. When You Need to Know ARP

### For Most Users

- Understanding ARP helps with network troubleshooting
- Not needed for daily use (network stack handles it)

### For Backend Engineers

**Critical Scenarios:**

- Understanding network performance
- Debugging connectivity issues
- Analyzing traffic patterns

### For Advanced Use Cases

**When Writing Custom Network Software:**

- Bypassing network stack
- Custom protocol implementation
- Low-level network programming

**Load Balancing with Virtual IPs:**

- VRRP implementation
- Controlling ARP responses
- Managing which machine answers
- High availability setups

**Security Tools:**

- Network scanning tools
- Penetration testing
- ARP spoofing detection
- Network monitoring

---

## 12. Technical Details Reference

### Frame Structure Example

```
[Application Layer]  - GET request, port 80
[Transport Layer]    - TCP, dst:80, src:231
[Network Layer]      - IP, dst:10.0.0.3, src:10.0.0.2
[Data Link Layer]    - Frame, dst_MAC:BB:33, src_MAC:AA:07
```

### ARP Broadcast Format

- Sent to: ALL hosts (broadcast)
- Question: "Who has IP X.X.X.X?"
- Contains: Sender's IP and MAC

### ARP Reply Format

- Sent to: Requesting host (unicast)
- Answer: "I have IP X.X.X.X, my MAC is YY:YY:YY:YY:YY:YY"

---

## 13. Common Questions & Answers

**Q: Why don't we just use MAC addresses for everything?** A: Would require scanning entire internet; no hierarchical routing; inefficient

**Q: Why don't we just use IP addresses for everything?** A: Layer 2 switching requires MAC addresses; can't eliminate data link layer

**Q: How long do ARP table entries last?** A: Typically timeout after several minutes of inactivity (implementation dependent)

**Q: Can ARP work across different networks?** A: No, ARP is Layer 2 and limited to local network (broadcast domain)

**Q: What happens if two devices claim same IP?** A: IP conflict; both devices may fail to communicate properly

**Q: How can I view my ARP table?** A:

- Windows: `arp -a`
- Linux/Mac: `arp -a` or `ip neighbor`

---

## 14. Related Concepts to Study

1. **DNS** - How hostnames become IP addresses
2. **NAT** - Network Address Translation for private/public IPs
3. **Subnetting** - How subnet masks work
4. **OSI Model** - Understanding all 7 layers
5. **Routing** - How gateways forward packets
6. **VRRP** - Virtual router redundancy
7. **Network Security** - Preventing ARP poisoning

---

## Study Tips

1. Draw out the network diagrams yourself
2. Practice subnet calculations
3. Use `arp -a` to examine your own ARP table
4. Try to trace a packet from your computer to a website
5. Understand the difference between local and remote communication
6. Remember: subnet check is ALWAYS first step
7. Practice explaining why we need both MAC and IP addresses