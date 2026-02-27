 # IP Protocol - Building Blocks Study Notes
[[OSI Model]] [[Host to host Communication]]

## Course Overview

- **Lecture Title**: IP Building Blocks
- **Purpose**: Understanding fundamental concepts needed to comprehend the IP protocol
- **Target Audience**: Software engineers who want to understand networking (not CCNA-level network engineers)

---

## Core Concepts

### 1. What is a Packet?

**Definition**: A packet is a Layer 3 (Network Layer) unit of data

**Packet Components**:

- Destination IP address
- Source IP address
- Headers
- Ports (contained within)
- Trace data
- Actual data payload

**Key Insight**: To routers, it's just an IP packet - this is the beauty of the layered design

---

### 2. IP Address Fundamentals

#### Basic Properties

- **Layer**: Layer 3 property
- **Assignment Methods**:
    - Automatically (via DHCP - Dynamic Host Configuration Protocol)
    - Statically (manually configured)

**Note**: DHCP details are network engineering level and not covered in depth in this course

#### IP Address Structure

**Format**: Four bytes (IPv4)

- Written as: `a.b.c.d/x`
- Example: `192.168.254.0/24`

**Two Portions**:

1. **Network Portion**: First X bits (defined by /X notation)
2. **Host Portion**: Remaining bits

---

### 3. Understanding the /X Notation (CIDR)

#### Example: 192.168.254.0/24

**Breakdown**:

- `/24` means first 24 bits are the network portion
- 24 bits = 8 + 8 + 8 = first three bytes
- Network portion: `192.168.254`
- Host portion: last 8 bits (fourth byte)

**Calculations**:

- **Number of hosts**: 2^8 = 256 possible hosts (0-255)
- **Number of networks**: 2^24 possible networks

**Question to Consider**: "Do we really need this many networks?"

- This is typically a network administrator's decision
- Backend engineers build applications and need to understand packet delivery
- Network configuration is better left to network engineers ("their bread and butter")

---

### 4. Subnet Concepts

#### What is a Subnet?

**Definition**: A subnet (subnetwork) is a logical subdivision of an IP network

**Example**: `192.168.254.0/24` is a subnet

**Each subnet requires**:

- A subnet mask
- Can contain up to 255 hosts (in /24 example)

---

### 5. Subnet Mask - CRITICAL CONCEPT

#### Purpose

**Primary Function**: Determine whether a destination IP address belongs to the same subnet or not

#### Why This Matters - The Decision Tree

**If IP is in my subnet**:

- Use MAC address to send directly to the host
- Host-to-host communication
- Literally in the same network

**If IP is NOT in my subnet**:

- "All bets are off"
- Need to talk to someone who knows how to route it
- Send to the router/gateway

---

### 6. Default Gateway

#### Definition and Purpose

**What it is**: A device (usually a router) that serves as an access point to other networks

**Key Characteristics**:

- Most networks consist of hosts + one default gateway
- One host must act as the gateway
- The gateway has multiple network interfaces

**Gateway Capabilities**:

- Has two (or more) network interfaces
- One interface belongs to the local network
- Other interface(s) belong to other networks
- Border routers can have hundreds of network connections

**Requirement**: Every network must have a gateway IP address assigned

**Philosophy**: "When things are unclear, send it to the gateway"

- "What do I know that I don't know? Send it to the gateway"

---

## Practical Examples

### Example 1: Same Subnet Communication

#### Scenario Setup

- **Host A**: `192.168.1.3`
- **Host B**: `192.168.1.2`
- **Subnet Mask**: `255.255.255.0`

#### Question: Are they in the same subnet?

**Step 1: Apply Subnet Mask to Host A**

```
IP:           192.168.1.3
Subnet Mask:  255.255.255.0
AND operation: 192.168.1.0
```

**Step 2: Apply Subnet Mask to Host B**

```
IP:           192.168.1.2
Subnet Mask:  255.255.255.0
AND operation: 192.168.1.0
```

**Result**: `192.168.1.0` = `192.168.1.0` ✓ **SAME SUBNET**

#### How the AND Operation Works

**Binary Logic**:

- `255` in binary = all ones (11111111)
- `0` in binary = all zeros (00000000)

**Rules**:

- Anything AND 1 = same value
- Anything AND 0 = 0

**Example Breakdown**:

- `192 AND 255 = 192` (all bits preserved)
- `168 AND 255 = 168` (all bits preserved)
- `1 AND 255 = 1` (all bits preserved)
- `3 AND 0 = 0` (nulled out)
- `2 AND 0 = 0` (nulled out)

#### Result: Same Subnet Behavior

**What happens**:

1. No routing needed
2. "I don't need you, gateway"
3. Router acts as a **switch** in this case
4. Only needs Layer 2 (MAC address)
5. Router looks at MAC address
6. "This MAC address is on this port - boom, send it"

**Final Network Result**: `192.168.1.0` matches `192.168.1.0`

---

### Example 2: Different Subnet Communication

#### Scenario Setup

- **Host A**: `192.168.1.3`
- **Host B**: `192.168.2.2`
- **Subnet Mask**: `255.255.255.0`

#### Question: Are they in the same subnet?

**Step 1: Apply Subnet Mask to Host A**

```
IP:           192.168.1.3
Subnet Mask:  255.255.255.0
Result:       192.168.1.0
```

**Step 2: Apply Subnet Mask to Host B**

```
IP:           192.168.2.2
Subnet Mask:  255.255.255.0
Result:       192.168.2.0
```

**Result**: `192.168.1.0` ≠ `192.168.2.0` ✗ **DIFFERENT SUBNET**

#### What Happens - The Routing Process

**Host A's Thought Process**:

1. "This is my network: `192.168.1.0`"
2. "The guy I want to talk to is: `192.168.2.0`"
3. "Different subnet - I don't know what to do"
4. "I need routing to someone who does"

**The Solution**: Send to default gateway

**Default Gateway**: `192.168.1.1`

#### Detailed Packet Journey

**Step 1: Host A to Gateway**

- Packet destination IP: `192.168.2.2` (Host B)
- Packet destination MAC: Router's MAC address
- This becomes a same-subnet scenario (Host A to Gateway)
- "Now you're sending that packet destined to this guy, but the MAC address is the router"

**Step 2: Gateway Processing**

- Router receives packet
- Router asks: "Where is this guy `192.168.2.2`?"
- Router has multiple IP addresses

**Router's Double Life**:

- Interface 1: `192.168.1.1` (connected to Host A's network)
- Interface 2: `192.168.2.1` (connected to Host B's network)

**Instructor's Quote**: "Router lives double lives. It lives two lives. It's an address here and an address here. You have two representations."

**Step 3: Router to Host B**

- Router uses its `192.168.2.1` interface
- Can now communicate with `192.168.2.2`
- Forwards packet to Host B

---

## Security Consideration: ARP Poisoning

### What is ARP Poisoning?

**Scenario**: During the MAC address resolution process

**Quote**: "This is where every attack possible happens. This is called ARP poisoning."

**How it Works**:

- Host needs to know router's MAC address
- If someone pretends to be the router
- All packets go through the attacker instead

**Note**: "Another topic for another day"

---

## Three Essential Network Configuration Items

### Required for Network Connectivity

**You MUST have these three pieces**:

1. **Your IP Address**
2. **Your Subnet Mask**
3. **Your Gateway**

**Quote**: "Without these, you cannot do anything. You're basically dead in the water. You cannot connect with anyone."

---

## Real-World Application: Database Performance

### The Database Subnet Problem

#### Scenario: Database in Different Subnet

**Setup**:

- Backend application: One subnet
- Database: Different subnet
- Communication: Goes through router

#### The Problem

**What happens**:

1. TCP connection requests from backend to database
2. Packets must go through the router
3. If router is congested → delays

**Router Congestion Causes**:

- Router talking to thousands of networks
- Routing packets for many hosts
- Router buffer fills up

**Impact on Your Application**:

- SQL statement requests transmitted as multiple segments
- Packets buffered in router
- Delayed by milliseconds
- "You will see those delays. You won't know why."

**Quote**: "I do have delays in my backend application."

#### The Solution: Use a Switch

**Best Practice**: Don't put database in different subnet

**Instructor's Clarification**: "Sometimes it's okay to put it in a different subnet, but..."

**Better Configuration**:

1. Put a network switch
2. Use a high-performing network switch
3. Connect database and application to the switch
4. "Application has no business talking to the router"

**Key Insight**: "Don't use the router to route application packets as a switch"

**Why Switches vs Routers**:

- Routers are NOT designed to be switches
- High-performance switches cost a lot of money
- Switches are purpose-built for this
- "That's why those high-performance switches cost a lot of money and they're priced switches"

---

## Network Engineering vs Backend Engineering

### The Gap Being Bridged

#### Network Administrator's Dilemma

**Quote**: "Do I need /24? A little bit too much. Let me reduce that. I need more hosts than networks actually."

**The Question**: "How many networks do I need?"

#### Course Philosophy

**Not Covered**:

- CCNA-level detail
- Low-level networking exams
- Network configuration specifics

**What IS Covered**:

- High-level understanding for software engineers
- How packets are delivered
- Bridge between software and network engineering

**Instructor's Goal**:

- "I want to bridge that gap"
- "We're closing the wound, as they say"

#### The Communication Problem

**Network Engineers**:

- Know everything about networking
- Don't know what YOU want

**Backend Engineers** (after this course):

- Understand the requirements
- Can communicate needs to network engineers
- "The moment you understand this, you will ask the network engineer to do this configuration"

**Quote**: "They know everything, but they don't know what you want."

---

## Application Layer Translation

### What "Talking" Really Means

**When Host A "talks" to Host B**:

- Actually means: sending data, sending packets
- In application terms:
    - Sending HTTP requests
    - Sending curl requests
    - DNS queries
    - Server requests

**The Beauty of Abstraction**:

- All of this fits into an IP packet
- Packet has: destination IP + source IP
- "That's the beauty of this"

**Router Behavior**:

- Most routers don't care about protocol content
- Some unfortunately do:
    - Look at content
    - Block certain protocols
    - But most don't

---

## IPv4 vs IPv6

### Course Scope

**Current Coverage**: IPv4 (32-bit addresses)

**IPv6**:

- Not covered in this course
- "Maybe in the future I'm going to add more"
- "There's so much content, we'll add more stuff in the future"

---

## Lecture Summary

### Topics Covered

1. **IP Address**: What it is and how it works
2. **Network vs Host Portion**: Understanding the split
3. **Subnet**: Definition and purpose
4. **Subnet Mask**: Critical concept for routing decisions
5. **Default Gateway**: How it enables inter-network communication

### Practical Knowledge Gained

**You can now**:

- Determine your network today
- Calculate how many hosts can possibly exist
- Configure your router to assign more or less hosts
- Understand why database placement matters for performance

### Looking Ahead

**Next Topic**: "IP packet RFP thing"

- "There's so much to discuss here"
- Moving to the first lecture of IP packet details

---

## Key Quotes for Memory

1. **On Packets**: "To the routers, it's just an IP packet and that's the beauty of this whole design"
    
2. **On Gateway**: "When things are unclear: 'What do I know that I don't know? Send it to the gateway'"
    
3. **On Network Requirements**: "Without these three, you cannot do anything. You're basically dead in the water"
    
4. **On Subnet Mask Operations**: "Anything AND 1 = same value. Anything AND 0 = 0. Zero and anything is zero - it just nulls it out"
    
5. **On Router's Nature**: "Router lives double lives. You know, it lives two lives. That's what it does"
    
6. **On Course Goals**: "I want to bridge that gap. We're closing the wound, as they say"
    
7. **On Database Performance**: "Do not put your database in a different subnet" (with caveats)
    
8. **On Switches vs Routers**: "Routers are not designed to be switches - that's why high-performance switches cost a lot of money"
    

---

## Personal Notes / Asides from Instructor

### On Course Depth

- "This is not really for an in-depth network engineer course"
- "Designed for software engineers who want to understand the network"
- "It's a bridge"

### On Future Content

- May add DHCP lecture in the future
- May add IPv6 content
- "Who knows? But yeah..."
- "Maybe I will change my mind and add a lecture for it in the future"

### On Network Engineering Career

- "If you're really interested in networking, you might take an actual networking course"
- "You might have actually better luck with it if you think about it, because now you get to understand the high level stuff"

### On His Expertise

- "I'm not very versed in this [network switch pricing], but if you really want to go to that level, that's network engineering bread and butter"

### Teaching Style

- "I'm just trying to demystify this as much as possible"
- "I'm going to disappear here so you can see the whole picture"
- "Let's spice things up a little bit"
- "That's just a tiny something, and immediately you understand it"

---

## Technical Prerequisites Assumed

- Understanding of network layers (Layer 2, Layer 3)
- Basic knowledge of MAC addresses
- Familiarity with binary operations (AND)
- Understanding of bytes and bits
- General software engineering background

---

## Out-of-Context Stories / Anecdotes

### The "Dead in the Water" Metaphor

Used to describe a computer without IP address, subnet mask, and gateway - completely unable to connect

### The "Double Life" Metaphor

Router living two (or more) lives with multiple network interfaces on different networks

### The "Bread and Butter" Reference

Used twice:

1. Network configuration is network engineers' "bread and butter"
2. High-performance switches are network engineers' "bread and butter"

### The "Closing the Wound" Expression

Used to describe bridging the gap between backend engineers and network engineers

### The Performance Mystery Story

Backend engineer experiencing delays, not knowing why, until they discover database is in different subnet with congested router

### The ARP Poisoning Teaser

Mentioned as "where every attack possible happens" but saved for "another topic for another day"

---

## Action Items / Practical Exercises

1. **Check your own network configuration**:
    
    - Find your IP address
    - Find your subnet mask
    - Find your gateway
    - Calculate your network and host portions
2. **Verify database placement**:
    
    - Check if your database is in different subnet than application
    - "It costs you nothing" to fix if needed
    - Consider putting in a switch instead
3. **Practice subnet calculations**:
    
    - Use the AND operation with different subnet masks
    - Determine if two IPs are in same subnet

---

## Common Misconceptions Addressed

1. **Routers as Switches**: Routers can act as switches for same-subnet traffic, but shouldn't be used this way for performance
    
2. **Need for Routing**: Not all communication requires routing - same-subnet uses Layer 2 (MAC addresses)
    
3. **Course Scope**: This is NOT a CCNA course - it's for software engineers to understand networking basics
    
4. **Subnet Mask Ownership**: You only need YOUR subnet mask, not the destination's subnet mask
    

---

## Instructor's Warnings / Cautions

1. "Do not put your database in a different subnet" (primary warning)
    
2. Router congestion can cause millisecond delays that are hard to diagnose
    
3. Some routers inspect and block protocol content (though most don't)
    
4. ARP poisoning attacks happen during MAC address resolution
    
5. "Cheap switches" shouldn't be used for routing application packets
    

---

## End of Notes

**Next Lecture Preview**: IP Packet RFP details

- "There's so much to discuss here"
- "Let's jump into it"