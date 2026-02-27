[[IP packet]]
[[IP Protocol]]

# Network Address Translation (NAT) - Complete Study Notes

## Table of Contents

1. [Introduction & Problem Statement](#introduction--problem-statement)
2. [Private vs Public IP Addresses](#private-vs-public-ip-addresses)
3. [How NAT Works](#how-nat-works)
4. [NAT in Local Networks](#nat-in-local-networks)
5. [NAT with Internet Communication](#nat-with-internet-communication)
6. [NAT Table & Limitations](#nat-table--limitations)
7. [NAT Applications](#nat-applications)
8. [Layer 4 Load Balancing with NAT](#layer-4-load-balancing-with-nat)
9. [Key Takeaways](#key-takeaways)

---

## Introduction & Problem Statement

### IPv4 Limitation

- **IPv4 address limit**: 4 billion addresses
- **Problem**: In 2022+, everyone is connected to the internet
- 4 billion addresses is "literally nothing" for modern internet usage

### Solutions Considered

1. **IPv6**: Exists but not widely adopted
    
    - Reason: Supporting new protocol requires updating all routers
    - Considered a "huge job"
    - People started using it before, but adoption is slow
2. **NAT (Network Address Translation)**: The practical solution
    
    - Allows thousands of internal devices to share one public IP
    - Keeps devices private while allowing internet access

---

## Private vs Public IP Addresses

### Private IP Address Ranges

Reserved subnets for private use (not publicly routable):

- `10.0.0.x`
- `192.168.x.x`
- `172.x.x.x`

### Key Characteristics

- **Not publicly routable**: Any router seeing these addresses drops the packet
- **Used only internally**: For private networks only
- **Router requirement**: Only the router needs a public IP address
- **Internal devices**: None need public IP addresses

### Important Concept

> "You cannot go naked" in the wild internet with a private IP address

- Private IP packets would be immediately dropped
- Router acts as a "proxy at layer 3" to provide public presence

---

## How NAT Works

### Core Concept

**All devices share the same public IP address** (the router's IP)

### The Translation Process

NAT maps:

- **Source IP address** → Different source IP (router's public IP)
- **Source port** → Different source port (randomly generated)

### NAT Table

- Lives in the router
- Maps private IP addresses to public IP
- Stores mappings for routing responses back to correct devices

### Example Scenario

**Personal Network:**

- Multiple devices: Mac, Windows machines, phones (personal, wife's, kids'), TV, IoT devices
- All connected to internet
- All share the same public IP address (the router's)
- Router differentiates using source IP + source port mapping

---

## NAT in Local Networks

### Local Communication (Same Network)

**Setup Example:**

- Machine with Node.js server
- MAC address identified
- Listening on port 8080
- Another machine wants to send GET request

**Process:**

1. Build IP packet with:
    
    - Destination IP address
    - Source IP address
    - Destination port
    - Source port (e.g., 8999 - random port picked)
2. Check: "Are you in my network?"
    
    - Apply subnet mask
    - If yes: Find MAC address using ARP
    - Send frame directly (no need for internet)
3. Response process:
    
    - Flip everything
    - Destination becomes source
    - Source becomes destination
    - Example: JSON response sent from 8080 to 8999

**Key Point**: No NAT needed for local communication

---

## NAT with Internet Communication

### Detailed Example Walkthrough

**Initial Setup:**

- Private device: `192.168.1.2:8999`
- Router private IP: `192.168.1.1` (gateway)
- Router public IP: `44.115.17.x`
- Destination server: `55.122.33.88:8080`

### Step-by-Step Process

#### 1. Outbound Request (Client → Server)

**Client creates packet:**

- Source: `192.168.1.2:8999`
- Destination: `55.122.33.88:8080`

**Subnet check:**

- Apply mask `255.255.255.0`
- Destination network: `55.122.x.x`
- Source network: `192.168.1.x`
- **Result**: Not in same subnet → Send to router

**Router receives packet:**

- Recognizes private IP cannot go out as-is
- Would be dropped in the wild internet
- **Must rewrite the packet**

**Router's NAT translation:**

- Changes source IP: `192.168.1.2` → `44.115.17.x` (router's public IP)
- Generates random port: `8999` → `7777`
- **Creates NAT table entry:**
    
    ```
    192.168.1.2:8999 → 55.122.33.88:8080 = 44.115.17.x:7777
    ```
    

**Packet sent to internet:**

- Source: `44.115.17.x:7777`
- Destination: `55.122.33.88:8080`
- **No mention of private addresses**
- Appears as: "Someone on this public IP wants to talk to this server"

#### 2. Server Processing

Server receives request:

- Processes request
- Generates response (e.g., JSON document)
- Flips addresses for reply

**Response packet:**

- Source: `55.122.33.88:8080`
- Destination: `44.115.17.x:7777` (router's public IP and assigned port)

#### 3. Inbound Response (Server → Client)

**Router receives response:**

- Destination: `44.115.17.x:7777`
- Router checks: "Is this really for me?"
    - **Almost never** - Only exception is router admin access

**Router looks up NAT table:**

- Finds: `7777` was mapped from `192.168.1.2:8999`
- Looks up complete entry (needs full match to ensure uniqueness)
- Matches: Destination IP + Port = Specific internal device

**Router rewrites packet:**

- Changes destination: `44.115.17.x:7777` → `192.168.1.2:8999`
- Operates at **Layer 3 AND Layer 4**
    - Rewrites IP addresses (Layer 3)
    - Rewrites ports (Layer 4)
- Sends packet to internal client

**Response delivered** to original requesting device

### Important Notes

**Router's dual role:**

- Acts as both Layer 3 and Layer 4 device
- Regular routers only read IP addresses
- NAT routers rewrite both IP and port
- Exception: May rewrite ECN (Explicit Congestion Notification) bit

**Router as final destination:** Only when accessing router admin page:

- Changing Wi-Fi password
- Managing router settings
- Otherwise, router is **never** the final destination

---

## NAT Table & Limitations

### Multiple Clients Scenario

**Can two local clients talk to same server?**

- **Yes, absolutely fine**
- Each gets different random port
- Creates unique identity for each connection

**Example:**

- Client 1: `192.168.1.2:8999` → Router assigns `44.115.17.x:7777`
- Client 2: `192.168.1.3:9001` → Router assigns `44.115.17.x:8888`
- Different ports ensure unique identification

### Quiz Question & Answer

**Question:** What is the maximum number of records in NAT table when:

- Same machine: `192.168.1.2`
- Same destination: `55.122.33.88:80`
- Same destination port: `80`

**Variables:**

- Only source port changes
- Destination IP: Fixed
- Destination port: Fixed
- Source IP: Fixed

**Answer: ~65,000 connections maximum**

**Reasoning:**

- 16-bit port number = 65,536 possible values
- Some ports are reserved
- Router runs out of random source ports to assign
- **Limitation**: Same app can only make ~65,000 connections to same destination:port
- Other clients will be starved of available ports

**Key Limitation:** There IS a limit to local area network NAT capacity due to port exhaustion

---

## NAT Applications

### 1. Private to Public Translation

**Primary use case:**

- Avoid running out of IPv4 addresses
- Don't need to assign public IPv4 to every device
- "Can't assign your fridge a public IPv4 - doesn't make sense"
- NAT is better for this case

### 2. Port Forwarding

**Problem for Backend Engineers:**

- Trying to listen on Linux box on port 80
- Error: "Port less than 1024 is system-maintained"
- Workaround: Use `sudo` (root access)
- **Bad idea**: If app is exploited, attacker has root access - "Yikes"

**NAT Solution - Port Forwarding:**

**How it works:**

1. Listen on port 8080 (non-privileged port)
2. Add rule in router's NAT table
3. Rule: "If request comes to port 80 → forward to machine on port 8080"
4. This is a **forced/hardcoded NAT entry**

**Key differences:**

- Not automatic entry (created by default)
- Manual entry added to NAT
- "If someone visited 80, go to here"
- Hardcoded port forward

**Benefits:**

- No need for root access
- Can expose local web server publicly
- "Pretty cool stuff"

---

## Layer 4 Load Balancing with NAT

### Concept Overview

- "My favorite proxy ever"
- Use gateway as load balancer
- Uses HAProxy (mentioned as first implementation of this technique)
- Described as "genius"

### Complete Opposite of Port Forwarding

**Traditional flow:** Real IP → Forward to different port **Load balancing flow:** Bogus/Virtual IP → Forward to real servers

### Detailed Process

#### Setup

**Backend servers:**

- Server 1: Real physical IP
- Server 2: Real physical IP
- Server 3: Real physical IP

**Virtual IP:**

- `100.100.100.100` (or any bogus IP)
- "Doesn't have to exist in the real world"
- Called "Service IP" or "Virtual IP"

#### Step-by-Step Flow

**1. Client makes request:**

- Sends request to virtual IP: `100.100.100.100`
- IP is outside client's subnet

**2. Subnet check:**

- "Is `100.100.100.100` in my subnet?"
- Answer: "Definitely not"
- Decision: Send to gateway (router)

**3. Router/Proxy receives packet:**

- Router is custom-written or configured
- Understands: "This is not a real destination"
- Knows: "This is a virtual IP address"

**4. NAT table lookup:**

- Router configured with mappings:
    
    ```
    100.100.100.100 → Server 1 physical IP100.100.100.100 → Server 2 physical IP100.100.100.100 → Server 3 physical IP
    ```
    

**5. Load balancing decision:**

- First request: Pick Server 1
- Rewrite destination IP: `100.100.100.100` → Server 1's physical IP
- Send request to actual server
- Complete TCP connection (stateful)

**6. Subsequent requests:**

- Next connection: Router picks Server 2 (round-robin)
- Next connection: Router picks Server 3
- Algorithm: Round-robin distribution

### Key Characteristics

**Stateful connections:**

- Follows TCP rules
- Connection maintained properly
- Each new connection gets new server selection

**NAT's role:**

- Intercepts packets
- Replaces Service IP/Virtual IP with destination server IP
- "This is basically what Layer 4 reverse proxy is"

### Limitations

**Major limitation:**

- Need to configure fleet of clients
- Clients must use your router as gateway
- "Almost very hard to do"
- Practical mainly for controlled environments

### Why This Works

**Router capabilities:**

- Routers are "just software"
- Can be programmed/configured
- HAProxy developers had "genius idea" to use NAT for load balancing
- "It worked. Isn't that cool?"

---

## Key Takeaways

### IPv4 Limitations Summary

- Only 4 billion IP addresses
- Need to translate private to public
- That's why NAT exists

### NAT Capabilities

1. **Private to Public translation** - Primary use case
2. **Port forwarding** - Security and convenience
3. **Load balancing** - Layer 4 reverse proxy
4. **Solves IPv4 limitations** - Makes NAT "really powerful"

### Technical Insights

**NAT is stateful:**

- Maintains table of connections
- Maps private → public
- Can route responses back correctly

**Router's complex role:**

- Not just packet forwarding
- Operates at Layer 3 AND Layer 4
- Rewrites IP addresses and ports
- Acts as proxy for internal devices

**Limitations exist:**

- Port exhaustion (~65K connections per IP)
- Can starve other clients
- Load balancing configuration complexity

### The Big Picture

> "That's why NAT is really powerful, guys"

NAT solves fundamental internet infrastructure problems:

- IPv4 address scarcity
- Security (hiding internal network)
- Flexibility (port forwarding, load balancing)
- Enables modern internet usage patterns

---

## Additional Context & Stories

### Personal Network Example

- Speaker's actual home setup
- Router "right behind me"
- Multiple Macs, Windows machines
- Wife's phone, kids' phones
- TV, IoT devices
- ALL sharing one public IP
- Real-world demonstration of NAT necessity

### Router Admin Access Story

- Only time router is final destination
- Accessing admin page
- Changing Wi-Fi password
- Managing router settings
- "That's pretty much it"

### Backend Engineer Experience

- Common problem: Can't listen on port 80
- Sudo workaround temptation
- Security implications of root access
- Port forwarding as elegant solution

### Load Balancing Discovery

- HAProxy innovation
- "First time I've seen it in a proxy"
- Describes it as "genius"
- Personal favorite proxy
- Shows creative use of existing technology

---

## Technical Terms Glossary

- **IPv4**: Internet Protocol version 4 (4 billion address limit)
- **IPv6**: Internet Protocol version 6 (solution to IPv4 exhaustion)
- **NAT**: Network Address Translation
- **Private IP**: Non-routable IP for internal networks only
- **Public IP**: Routable IP for internet communication
- **Gateway**: Router that connects private network to internet
- **Subnet mask**: Determines network boundaries
- **ARP**: Address Resolution Protocol (finds MAC addresses)
- **MAC address**: Physical hardware address
- **Layer 3**: Network layer (IP addresses)
- **Layer 4**: Transport layer (TCP/UDP ports)
- **Port forwarding**: Redirecting traffic from one port to another
- **Virtual IP**: Non-physical IP used for logical addressing
- **Service IP**: Another term for Virtual IP in load balancing
- **Round-robin**: Load balancing algorithm (sequential distribution)
- **HAProxy**: High Availability Proxy (load balancer software)
- **ECN**: Explicit Congestion Notification
- **Stateful**: Maintains connection state/information

---

## Review Questions

1. Why can't we just use IPv6 instead of NAT?
2. What are the three private IP address ranges?
3. What happens if you try to send a packet with private IP to the internet?
4. How does NAT differentiate between multiple devices with same public IP?
5. What layers does a NAT router operate at?
6. When is a router actually the final destination of a packet?
7. What is the maximum connections one machine can make to same destination:port?
8. How does port forwarding solve the "port 80 requires root" problem?
9. How does Layer 4 load balancing with NAT work?
10. What is the main limitation of using NAT for load balancing?

---

_These notes cover every concept, example, and story from the transcript for comprehensive study and revision._