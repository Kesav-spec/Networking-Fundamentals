# TCP (Transmission Control Protocol) - Complete Study Notes
[[IP Protocol]]
[[TCP DUMP]]

## Overview

### What is TCP?

- **Full Name**: Transmission Control Protocol
- **Popularity**: One of the most popular protocols; most applications are built on top of it
- **Key Feature**: Reliable protocol used constantly
- **Nature**: Layer 4 protocol (just like UDP)
- **Trade-offs**: Has pros and cons

### Key Focus Areas

- **Transmission**: Handles data transmission
- **Control**: Controls the transmission process (unlike UDP which just sends)

---

## Core Characteristics

### 1. Port-Based Addressing

- **Capability**: Address processes in a host using ports
- **Benefit**: Multiple processes can receive packets on the same host
- **Multiplexing**: Process 1 and Process 2 can receive different content using the same IP address
- **Use Case**: Ideal for multiplexing and demultiplexing

### 2. Connection-Oriented

- **Unique Feature**: Has concept of a connection (doesn't exist in IP or UDP)
- **Requirements**:
    - Connection establishment required
    - Session management
    - Knowledge between client and server
- **State Management**:
    - State stored on both server and client
    - Uses memory
    - Stateful protocol
- **Establishment**: Requires a handshake to build state

### 3. Header Size

- **Minimum**: 20 bytes
- **Maximum**: 60 bytes (same as IP)
- **Comparison**: IP packet needs 20 bytes minimum
- **Worst Case Scenario**:
    - 60 bytes TCP header + 60 bytes IP header = 120 bytes total
    - Just for headers before any actual data
    - Example: Sending "ls" command would have 120 bytes of headers + minimal data = wasteful

### 4. Stateful Protocol

- Very stateful
- Maintains session information
- Memory-intensive

---

## Use Cases

### 1. Reliable Communication

- **Critical Need**: Messages must be received in order and complete
- **Examples**:
    - Chat applications: Messages cannot be scrambled
    - Cannot reconstruct text like you can with video frames
    - Example: "Hello" cannot become "Go away" - text doesn't work that way

### 2. Remote Shell

- **Requirement**: Commands must be transmitted accurately
- **Risk**: Scrambled commands could execute wrong operations

### 3. Database Connections

- **Critical**: SQL queries must arrive correctly
- **Example Risk**:
    - Send: "SELECT * FROM employees"
    - Scrambled could become: "DROP TABLE employees" - disaster!
    - Or "SELECT" could turn into "TRUNCATE"
- **Note**: This is somewhat exaggerated but illustrates the point

### 4. Web Communication

- **HTTP**: All web traffic uses HTTP protocol
- **Evolution**:
    - **HTTP/1 and HTTP/2**: Built on TCP
    - **HTTP/3**: Built on QUIC (which is built on UDP)

### 5. Bi-Directional Communication

- **Nature**: Not request-response like HTTP
- **Comparison**: Similar to WebSockets
- **Flow**: A can talk to B, B can talk to A - no fixed order
- **Contrast**: HTTP is request-response (synchronous - send request, wait for response)

---

## QUIC Protocol (Side Note)

### What is QUIC?

- Complete revamping of TCP
- Built on UDP instead of TCP
- Similar to TCP but with more features
- **Stream Awareness**:
    - Understands the content being sent
    - Has streams/channels (instructor prefers "channels" over "streams")
- Used by HTTP/3

---

## Connection Concept

### What is a Connection?

- **State**: Client and server have knowledge of each other
- **Session**: Layer 5 concept that identifies the connection
- **Agreement**: Connection is an agreement between client and server
- **Security**: Must create connection before sending data

### Why Require Connection?

1. **Security**: Primary reason
2. **Authentication**: Mini-authentication (not full)
    - Anyone can connect to anyone
    - Don't know if attacker or legitimate user
    - But at least know that someone connected
3. **Control**: Can choose to block connections
4. **Prevention**: Cannot just send data without establishment

### Connection Identification

**Four Properties** (4-tuple):

1. Source IP address
2. Source port
3. Destination IP address
4. Destination port

### How It Works

- Operating system hashes these four properties
- Hash is looked up in the OS
- Hash matches a **file descriptor**
- File descriptor contains the session/state
- **Storage**: Usually in memory (possibly preserved to disk)
- **Memory**: Takes finite amount of memory

### Connection Validation Process

1. Hash the 4-tuple
2. Look up in table
3. If found: Connection exists
4. If not found:
    - Drop the segment
    - Or return ICMP message saying "Who are you?"

### Cannot Send Data Outside Connection

- Must have established connection
- Unauthorized segments are dropped

---

## Socket / File Descriptor

### Terminology

- Also called "socket" or "file descriptor"
- **Layer**: Layer 5 concept (Session layer)
- **Nature**: Not stateless segments - has knowledge
- **Session**: Established and stored session

### Requirements

- **Handshake**: Requires three-way handshake
- **Sequencing**: Every segment gets a sequence number
    - Start with sequence 1
    - Add length of packet
    - Continue: 2, 3, 4, 5...

---

## Segment Ordering and Delivery

### Sequence Numbers

- Each segment has a sequence number
- Segment 1: sequence 1
- Segment 2: sequence 2
- Segment 3: sequence 3

### IP Packet Behavior

- Segments are encapsulated in IP packets
- **No Guaranteed Delivery**: IP has no delivery guarantee
- **No Fixed Path**: Each packet may take different route
- **Router Decisions**:
    - Each router decides next hop
    - May choose different paths based on congestion
    - Example: "This path is busy, send it another route"

### Path Characteristics

- IP packets don't know/care about TCP segment content
- Most packets take _almost_ the same path
- Path is not hard-coded
- Can change dynamically
- Different TCP connections take different paths based on source/destination

### Out-of-Order Arrival

- **Cause**: Different paths lead to different arrival times
- **Result**: IP packets arrive out of order
- **Example**:
    - Receive: Segment 2, Segment 3, Segment 1
    - TCP reorders: Segment 1, 2, 3
    - Or: Segment 3, Segment 2, missing Segment 1

### Handling Missing Segments

- **Scenario**: Segment 1 is missing
- **Action**: Cannot acknowledge
- **Result**: Request retransmission
- **Power**: Retransmission makes TCP reliable

---

## Multipath TCP (MPTCP)

### Concept

- Use multiple network interfaces simultaneously
- **Mobile Example**:
    - Wi-Fi interface
    - LTE interface
- **Desktop Example**:
    - Wi-Fi interface
    - Ethernet interface

### How It Works

1. Establish two TCP connections (one per interface)
2. Multiplex/demultiplex requests
3. Send through different connections
4. Reorder on the backend

**Note**: Advanced topic, keep in back of mind

---

## Retransmission

### Key Feature

- **Power**: Lost segments are retransmitted
- **Result**: Makes TCP reliable
- **Process**: If segment not received, retransmit until acknowledged

---

## Multiplexing and Demultiplexing

### Concept (Same as UDP)

- **Problem**: IP targets host only
- **Solution**: Host runs many apps
- **Identification**: Use port to identify specific app

### Process

1. **Sender Side** (Multiplexing):
    - Multiple apps send to TCP
    - All multiplexed into TCP connections
2. **Receiver Side** (Demultiplexing):
    - TCP receives segments
    - Demultiplexed back to respective apps
    - Based on 4-tuple identification

### Connection Check

- Operating system checks: "Do we have a connection?"
- Only delivers if connection exists
- No connection = drop segment

### Edge Cases

- **Problem**: App closes without cleanly closing connection
- **Result**: Can cause leakage and unpredictable issues
- **Description**: "Nasty stuff"

---

## Connection Establishment (Three-Way Handshake)

### Scenario

- **App 1** on 10.0.0.1 wants to send data to **App X** on 10.0.0.2

### Step 1: SYN (Synchronize)

- **Sender**: App 1
- **Action**: Sends SYN flag in segment header
- **Purpose**:
    - Establish connection
    - Agree on sequences
    - Need to know each other's sequence numbers
    - Can send data bidirectionally after
- **Details**:
    - Destination: Port 22 (SSH example)
    - Source: Port 5555 (ephemeral port for App 1)
    - Source IP: 10.0.0.1
    - Message: "I start from sequence 1000"

**Thought**: Could build unidirectional system if you know it's only one-way (other side won't send data, could skip this)

### Step 2: SYN-ACK (Synchronize-Acknowledge)

- **Sender**: 10.0.0.2 (App X)
- **Action**: Sends SYN-ACK
- **Purpose**:
    - Send own sequence number
    - Acknowledge receipt of SYN
- **Message**: "I start from sequence 5000, and I got your SYN"

### Step 3: ACK (Acknowledge)

- **Sender**: App 1
- **Action**: Sends ACK
- **Purpose**: Complete handshake
- **Message**: "Got it"

### Result: File Descriptors Created

**On 10.0.0.1**:

- File descriptor: 10.0.0.1:5555 ↔ 10.0.0.2:22
- Hash of 4-tuple

**On 10.0.0.2**:

- File descriptor: 10.0.0.2:22 ↔ 10.0.0.1:5555
- Hash of 4-tuple

### Connection Established

- Both sides now have connection
- Synchronized sequence numbers
- Part of state stored
- Sequence numbers stored
- Window sizes stored (discussed later)
- All takes memory

### Memory Implications

- State increases with number of connections
- Each connection uses memory
- Server has limit on number of connections

---

## Connection Limits

### WhatsApp Example

- **Record**: 3 million TCP connections per server
- **Highest publicly known**
- Mentioned as impressive achievement

### Understanding the Math

- **Question**: "But port limit is 65,000, how can there be 3 million connections?"
- **Answer**:
    - All connections go to same port (server side)
    - All connections to same IP (server side)
    - BUT coming from different source IPs and source ports
    - No limit on source combinations

### Calculation

- Source combinations = (Number of IPs) × 65,000 ports
- IP addresses in IPv4 = ~4 billion
- Theoretical limit is massive when both source IP and port vary

### Practical Limits

1. **Memory**:
    - Each connection uses memory
    - State size × number of connections
    - Eventually run out of RAM
2. **CPU**:
    - Hashing takes CPU cycles
    - Hash the 4-tuple for every packet
    - Many connections = more hashing = more CPU usage
3. **Hash Table Management**:
    - Hash lookup is very fast
    - Take the numbers, immediately look up table
    - Find connection quickly
    - **Problem**: When connection destroyed
        - Must remove from cache
        - Hash table changes size
        - Hash rehashing can cause issues
        - "Hash gets screwed, set result"
        - Can cause trouble in certain situations

### Memory Calculation Example

- Assume 2KB per connection
- 3 million connections
- 2KB × 3,000,000 = 6GB RAM just for connections
- Reach limit eventually

### Public Information

- WhatsApp: 3 million connections known
- Other servers: Not much public information
- Hard to find other benchmarks

---

## Sending Data

### After Connection Established

- **Scenario**: App 1 wants to send data to App X
- **Example**: SSH command, database query, file transfer
- **Status**: Connection already established via handshake

### Process

1. **App 1**: Encapsulates data into segment
2. **Segment Info**:
    - Destination port
    - Source port
3. **Send**: Transmit segment

### Reception at 10.0.0.2

1. **OS Receives**: Segment arrives
2. **Check**: "Do you have a connection with me?"
3. **Hash**: Calculate hash of 4-tuple
4. **Lookup**: "Bom bom bom bom" (immediately found)
5. **Found**: "Oh, there's your file descriptor. Yes, you're good."
6. **Data Extraction**: Take the data
7. **Port Check**: Where do you want to go? Port 22
8. **App Mapping**: Port 22 is App X
9. **Delivery**: Here's your data, App X
10. **Event**: Trigger event in App X
11. **Processing**: SSH takes over, processes, responds

### Acknowledgement Before Response

- **Important**: Before responding with data, acknowledge receipt
- **Message**: "I acknowledged sequence number X"
- **Purpose**: Confirm data received

---

## Pipelining and Flow Control

### Critical Question

**Can App 1 send new segment before ACK of old segment arrives?**

### Answer: YES, but with limits

### Without Pipelining

- Send segment → Wait for ACK → Send next segment → Wait
- **Problem**: Paying roundtrip time (RTT) for each segment
- **Result**: Very slow
- "It's a new way to know. You can send it up."

### With Pipelining

- **Capability**: Can send multiple segments without waiting
- **Limit**: There IS a limit to how many
- **Factors**:
    1. **Server**: Can it handle multiple segments?
    2. **Routers**: Can intermediate routers handle it?

### Control Mechanisms

1. **Flow Control**: Prevents overwhelming receiver
2. **Congestion Control**: Prevents overwhelming network

### Multiple Segments in Flight

- **Example**: Send Segment 1, 2, 3 in parallel
- All are IP packets
- Will arrive out of order (maybe)
- Some might fail
- Eventually all arrive (retransmission if needed)

---

## Acknowledgement Mechanism

### Cumulative Acknowledgement

- **ACK 3**: Means received 1, 2, AND 3
- **ACK 2**: Means received 1 AND 2
- **ACK 1**: Means received only 1

### Power of Cumulative ACK

- **Feature**: Acknowledge multiple segments with one ACK
- **Efficiency**: Very powerful concept
- Don't need separate ACK for each segment

### Sequence Handling

- Receiver gets: Segment 1, Segment 2, Segment 3
- Connection validated: "You have a connection, sir. You're good."
- Can acknowledge by specifying sequence number
- Acknowledging higher sequence confirms all lower sequences

---

## Lost Data Handling

### Scenario

- **Sent**: Segment 1, 2, 3
- **Lost**: Segment 3
- **Received**: Only Segment 1 and 2

### Reasons for Loss

- Timeout
- Stuck in router
- Needed fragmentation but too big
- Router sent ICMP "too big" message
- Any reason

### Recovery Process

1. **Receiver**: Gets Segment 1 and 2
2. **Receiver**: "I received 1 and 2 at same time"
3. **Receiver**: Sends ACK 2
4. **Sender**: "Wait a minute, what happened to 3?"
5. **Sender**: "I sent you 3 as well"
6. **Sender**: Detects missing segment (didn't get ACK 3)
7. **Sender**: Retransmits Segment 3
8. **Receiver**: Receives Segment 3
9. **Receiver**: Sends ACK 3
10. **Complete**: "Boom" - all segments received

### Retransmission Logic

- **Guarantee**: Always resend until ACK received
- **Reliability**: Make sure data gets through
- Send data already sent again if necessary

### File Descriptor Note

- Always have file descriptor on both sides during this process
- Maintained throughout communication

---

## Connection Closing (Four-Way Handshake)

### Fundamental Rule

- If you open a connection, you must close it

### Initiation

- Either side can initiate closing
- Either side can receive close request
- **Security**: Cannot close connection that doesn't exist
- **Validation**: Check for existing session first before closing
- **Attack Prevention**: Cannot forge and close connections that aren't yours

### Potential Attack Vector

**Scenario**: Malicious actor knows 4-tuple:

- Source IP
- Source Port
- Destination IP
- Destination Port

**Attack**:

1. Forge/spoof IP address
2. Send fake FIN request
3. Server checks 4-tuple
4. Matches existing connection
5. Server closes connection
6. **Result**: Can shut down other computer's connections while spoofing

**Note**: Not easy to spoof, but possible

### Step 1: FIN (Finish)

- **Sender**: Client (App 1)
- **Flag**: FIN bit set
- **Content**: Event to destination port
- **Purpose**: Request to close connection

### Step 2: ACK (Acknowledge FIN)

- **Sender**: Server
- **Action**: Acknowledges the FIN
- **Purpose**: Confirm received close request

### Step 3: FIN (Server's Finish)

- **Sender**: Server
- **Action**: Sends its own FIN
- **Message**: "I'm ready to close"
- **Purpose**: Tell client okay to close

### Step 4: ACK (Final Acknowledge)

- **Sender**: Client
- **Action**: Sends final ACK
- **Result**: Connection completely closed

### File Descriptor Cleanup

**Server Side**:

- Receives final ACK
- Can immediately destroy file descriptor
- Connection completely cleaned up

**Client Side** (who initiated FIN):

- File descriptor remains in **TIME_WAIT state**
- Cannot immediately destroy
- **Reason**: Wait for old segments

### TIME_WAIT State

**Purpose**:

- Wait for any old segments that have been:
    - Lost and retransmitted
    - Delayed in network
- Allow them to arrive and be cleaned out

**Problem It Prevents**:

1. Close connection
2. Immediately open new connection with same 4-tuple
3. Receive old segment from previous connection
4. Causes corruption/undesirable behavior

**Duration**:

- Approximately 4 minutes (varies)
- Basically double the Maximum Segment Lifetime (MSL)
- Will be discussed in future lectures

**Observation**:

- Run `netstat` or similar command
- See many connections in TIME_WAIT state
- All from whoever initiated the close

---

## TCP Summary

### Protocol Basics

- **Stands For**: Transmission Control Protocol
- **Layer**: Layer 4 (Transport layer)
- **Ports**: Uses concept of ports (just like UDP)

### Key Features

1. **Flow Control**: Manages rate of data transmission
2. **Ordered Packets**: Ensures packets arrive in order
3. **Guaranteed Delivery**: Ensures data gets through
4. **Congestion Control**: Manages network congestion (future lectures)

### State and Connection

- **Stateful**: Maintains state information
- **Connection**: Has concept of connection
- **File Descriptor**: On both server and client
- **Location**: Lives in memory (RAM)
- **Cost**: Takes finite amount of RAM
- **Limit**: Limit to how many connections can open

### Performance Characteristics

- Very powerful protocol
- Industry standard for reliable communication
- Used extensively in applications

---

## Next Topics

### Control Mechanisms

- Deep dive into control aspects
- What exactly is the level of control TCP provides?
- Detailed examination of TCP control features

---

## Key Terminology Reference

|Term|Definition|
|---|---|
|**TCP**|Transmission Control Protocol|
|**SYN**|Synchronize - connection establishment flag|
|**ACK**|Acknowledge - confirmation flag|
|**FIN**|Finish - connection termination flag|
|**4-tuple**|Source IP, Source Port, Dest IP, Dest Port|
|**File Descriptor**|OS structure storing connection state|
|**Sequence Number**|Number identifying segment order|
|**TIME_WAIT**|State after closing connection|
|**RTT**|Round Trip Time|
|**Segment**|TCP data unit|
|**MSL**|Maximum Segment Lifetime|
|**Flow Control**|Receiver-based rate limiting|
|**Congestion Control**|Network-based rate limiting|

---

## Important Comparisons

### TCP vs UDP

|Feature|TCP|UDP|
|---|---|---|
|Connection|Required|Not required|
|Reliability|Guaranteed delivery|Best effort|
|Ordering|Ordered|Unordered|
|Header Size|20-60 bytes|8 bytes|
|State|Stateful|Stateless|
|Speed|Slower (overhead)|Faster (less overhead)|
|Flow Control|Yes|No|

### TCP vs IP

|Feature|TCP|IP|
|---|---|---|
|Layer|Layer 4|Layer 3|
|Reliability|Reliable|Unreliable|
|Connection|Connection-oriented|Connectionless|
|Delivery|Guaranteed|Best effort|
|Ordering|Ordered|Unordered|

---

## Examples and Stories

### Example 1: Chat Application

- Messages must arrive in correct order
- Cannot reconstruct text like video frames
- "Hello" cannot become "Go away"
- Text doesn't allow extrapolation

### Example 2: Database Query Gone Wrong

- Send: `SELECT * FROM employees`
- Could scramble to: `DROP TABLE employees`
- Or: `SELECT` turns into `TRUNCATE`
- Would be a disaster
- Shows need for reliability

### Example 3: WhatsApp Scale

- Can handle 3 million TCP connections per server
- Highest publicly known
- Shows power of TCP at scale
- Limited by memory and CPU, not port numbers

### Example 4: TIME_WAIT Problem

- Run `netstat` command
- See many TIME_WAIT connections
- All from whoever initiated close
- Lasts about 4 minutes
- Prevents segment corruption from old connections

### Example 5: Connection Limit Confusion

- Student asks: "Port limit is 65,000, how 3 million?"
- Answer: Source IP and port also variable
- Server port fixed, client combinations unlimited
- 4 billion IPs × 65,000 ports = theoretical limit

---

## Instructor's Asides and Teaching Notes

### On Formatting

- "I'm going to disappear if I'm covering a slide"
- Moves around a lot
- Uses hands a lot while talking
- Slides available for download
- Refers to first lecture for slide download

### On Level of Detail

- "Not diving into the weeds of networking"
- "High level of how things work"
- "As close as possible to the application"
- "I hope I'm doing a good job. I don't know if I am."
- Not showing actual numbers on purpose
- Focus on concepts, not implementation details

### Tongue Twisters

- "Firehose and firewall - it's a tongue twister, man"

### On UDP (from TCP perspective)

- "UDP is literally a firehose"
- "Just send and send"
- "Can be dangerous"
- "Why firewalls sometimes block UDP"

### On MPTCP

- "Probably something I shouldn't have talked about"
- "Don't want to confuse you"
- "Keep it in the back of your head"

### Course Purpose

- Trying to separate networking details from application concepts
- Focus on application layer perspective
- Provide high-level understanding

---

## Memory Aids

### Three-Way Handshake Mnemonic

**SYN, SYN-ACK, ACK**

- **S**tart
- **S**ynchronize & **A**gree
- **A**cknowledge & go

### Four-Way Handshake Mnemonic

**FIN, ACK, FIN, ACK**

- **F**irst goodbye
- **A**cknowledge goodbye
- **F**inal goodbye
- **A**cknowledge final

### 4-Tuple Components

**SSDP**

- **S**ource IP
- **S**ource Port
- **D**estination IP
- **P**ort (Destination)

---

## Common Misconceptions Addressed

### Misconception 1: Port Limits Connection Count

- **Wrong**: "Only 65,000 connections possible"
- **Right**: Server port fixed, but source IP+port variable
- Can have millions of connections to same server port

### Misconception 2: All Packets Take Same Path

- **Wrong**: "All packets follow same route"
- **Right**: IP packets can take different paths
- Paths can change based on network conditions

### Misconception 3: Must Wait for ACK Before Sending

- **Wrong**: "Must wait for ACK after each segment"
- **Right**: Can send multiple segments (pipelining)
- Limited by flow control and congestion control

### Misconception 4: TCP Guarantees Same Path

- **Wrong**: "TCP guarantees fixed path"
- **Right**: TCP runs on IP, which doesn't guarantee path
- TCP handles out-of-order arrival through sequencing

### Misconception 5: Cumulative ACK is Wasteful

- **Wrong**: "Need separate ACK for each segment"
- **Right**: One ACK can confirm multiple segments
- Very efficient mechanism

---

## Security Implications

### Connection Spoofing

- Difficult but possible to spoof IP
- Can potentially close other connections
- Requires knowing 4-tuple
- Server validates before closing

### SYN Flood Attack (Implied)

- Not mentioned directly but relevant
- Attacker sends many SYN packets
- Server allocates resources for each
- Can exhaust server memory

### Connection Validation

- Every segment checked against file descriptor
- No connection = packet dropped
- Provides some protection against spoofing

---

## Performance Considerations

### Latency Sources

1. Three-way handshake before data
2. Waiting for acknowledgements
3. Retransmission delays
4. Out-of-order segment reordering

### Throughput Factors

1. Window size (flow control)
2. Network congestion
3. RTT (Round Trip Time)
4. Packet loss rate

### Resource Usage

1. Memory for file descriptors
2. CPU for hashing operations
3. CPU for retransmission logic
4. State maintenance overhead

---

## Real-World Applications Using TCP

### Mentioned in Transcript

1. SSH (Secure Shell) - Port 22
2. HTTP/1.x and HTTP/2
3. Database connections (SQL)
4. Chat applications
5. WhatsApp (3M connections per server)

### Why These Use TCP

- Need reliability
- Message ordering critical
- Cannot tolerate data loss
- Bi-directional communication needed

---

## Future Topics Teased

1. **Flow Control**: Detailed mechanisms
2. **Congestion Control**: Network management
3. **Window Sizes**: How they work
4. **Maximum Segment Lifetime (MSL)**: Timing details
5. **Control Level**: Detailed examination of TCP control

---

## Exam/Review Questions to Consider

1. Explain the three-way handshake process
2. What is the 4-tuple and why is it important?
3. How does TCP handle out-of-order packets?
4. Why does TIME_WAIT state exist?
5. How can millions of connections exist with only 65K ports?
6. What's the difference between flow control and congestion control?
7. Explain cumulative acknowledgement
8. Why is TCP stateful and what does that mean?
9. What are the trade-offs between TCP and UDP?
10. How does retransmission work in TCP?

---

## Visual Concepts to Remember

### Connection Establishment Flow

```
Client (10.0.0.1:5555)          Server (10.0.0.2:22)
        |                                |
        |-------- SYN (seq=1000) ------->|
        |                                |
        |<----- SYN-ACK (seq=5000) ------|
        |                                |
        |-------- ACK ------------------>|
        |                                |
   [Connection Established]
```

### Data Transmission with ACK

```
Client                          Server
  |                               |
  |------ Segment 1 ------------->|
  |------ Segment 2 ------------->|
  |------ Segment 3 ------------->|
  |                               |
  |<------- ACK 3 ----------------|
  (ACK 3 confirms 1, 2, and 3)
```

### Lost Segment Retransmission

```
Client                          Server
  |                               |
  |------ Segment 1 ------------->|
  |------ Segment 2 ------------->|
  |------ Segment 3 ----X (lost)  |
  |                               |
  |<------- ACK 2 ----------------|
  |                               |
  |------ Segment 3 (resend) ---->|
  |                               |
  |<------- ACK 3 ----------------|
```

### Connection Closing

```
Client                          Server
  |                               |
  |-------- FIN ------------------>|
  |<------- ACK -------------------|
  |<------- FIN -------------------|
  |-------- ACK ------------------>|
  |                               |
[Client: TIME_WAIT]         [Server: Closed]
```

---

## Additional Notes and Context

### HTTP Evolution Context

- **HTTP/1 & HTTP/2**: Built on TCP
- **HTTP/3**: Built on QUIC
- **QUIC**: Built on UDP (reimagining of TCP)
- Shows evolution of protocol thinking

### Firewall Implications

- Firewalls sometimes block UDP
- Reason: UDP is a "firehose" - uncontrolled
- TCP's controlled nature more firewall-friendly

### Layer Architecture

- **Layer 2**: Ethernet frame
- **Layer 3**: IP packet (20-60 bytes header)
- **Layer 4**: TCP segment (20-60 bytes header)
- **Layer 5**: Session (file descriptor/socket)

### Real-World Constraints

- Memory limits connection count
- CPU limits processing speed
- Hash table performance matters at scale
- TIME_WAIT can cause port exhaustion on clients

---

## End of Notes

**Total Topics Covered**: All major TCP concepts from transcript **Level**: Comprehensive with all examples and stories **Format**: Structured for easy revision and study **Usage**: Can be used for exam prep, quick review, or deep study

**Note**: These notes capture everything from the transcript including:

- Out-of-context stories (tongue twisters, instructor movements)
- All examples (database, chat, WhatsApp)
- All technical details
- All asides and teaching notes
- Security implications
- Performance considerations