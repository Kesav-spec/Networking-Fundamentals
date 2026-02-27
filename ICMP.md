[[IP Protocol]]

---

# **ICMP (Internet Control Message Protocol) – Study Notes**

---

## **1. Overview**

- **ICMP** = Internet Control Message Protocol
    
- Lives in **Layer 3 (Network Layer)** of the OSI model.
    
    - Only cares about **source and destination IP addresses**.
        
    - **No concept of ports** (ports are Layer 4).
        
    - Designed for **informational messages** between hosts and routers.
        
- Commonly used by:
    
    - **Ping**
        
    - **Traceroute (Trace Route)**
        
- **Key function:** Helps in reporting errors or operational information about network communication.
    

---

## **2. Layer 3 Context**

- Layer 3 = Network Layer → handles **IP addressing and routing**.
    
- Layer 4 = Transport Layer → handles **ports, TCP/UDP, congestion control, and connection establishment**.
    
- **ICMP is purely Layer 3** → no ports, no listeners needed.
    
    - Any host can send or receive ICMP messages if ICMP is enabled.
        

---

## **3. ICMP Message Types**

- Designed to provide **feedback about network issues**:
    
    - **Host unreachable**
        
    - **Port unreachable** (even though ports are Layer 4)
        
    - **Fragmentation needed**
        
    - **Time-to-live expired** (used in traceroute)
        
- **Examples:**
    
    - Sending a packet to a host that doesn’t exist → ICMP Host Unreachable.
        
    - Sending a packet to a closed port → ICMP Port Unreachable.
        
    - Packet too large → ICMP Fragmentation Needed.
        
    - Packet looping or TTL expired → ICMP Time Exceeded.
        

---

## **4. ICMP Packet Structure**
![[Pasted image 20260130130421.png]]

- Reference: RFC 792
    
- **Header fields:**
    
    - **Type:** Specifies the ICMP message type (e.g., Echo Request, Echo Reply).
        
    - **Code:** Specifies subtype/details of the message (0–255).
        
    - **Checksum:** Validates message integrity.
        
    - **Rest of Header:** Depends on the type (may include IDs, sequence numbers, or original packet info).
        
- **Key points:**
    
    - Very lightweight: just a few bytes.
        
    - Works **directly on IP packets**, no ports required.
        

---

## **5. ICMP Security & Firewall Considerations**

- Some firewalls **block ICMP**:
    
    - Prevents **Ping** and **Traceroute**.
        
    - Can cause **TCP blackhole**:
        
        - Occurs when ICMP messages (like fragmentation-needed) are blocked.
            
        - TCP handshake completes, but subsequent data fails because the sender never receives necessary ICMP feedback.
            
- ICMP can be misused in attacks:
    
    - **Flooding attacks** (DoS)
        
    - **Back-channel attacks** to probe servers
        

---

## **6. ICMP in Action – Examples**

### **Ping**

- Sends **ICMP Echo Request** to a host.
    
- Host replies with **ICMP Echo Reply**.
    
- Measures **latency (round-trip time)**.
    
- Example:
    
    ```text
    ping 192.168.2.245
    Reply from 192.168.2.245: icmp_seq=0 time=6ms TTL=64
    ```
    
    - Shows the TTL, response time, and sequence number.
        
    - Useful for checking **host reachability**.
        

### **Traceroute**

- Uses **TTL field** in IP headers:
    
    - Send packet with TTL = 1 → first router decrements TTL to 0 → sends back **ICMP Time Exceeded**.
        
    - Increment TTL sequentially to trace **all hops** to the destination.
        
- Helps identify **network path and latency** for each hop.
    
- Limitations:
    
    - ICMP might be blocked → missing hops.
        
    - Routing paths may vary → traceroute result may not be consistent.
        
- **Example Scenario:**
    
    - Host sends packet → router decrements TTL → TTL reaches 0 → router returns ICMP Time Exceeded.
        
    - Repeat with TTL = 2, 3, … → reveals path step-by-step.
        
    - Final TTL reaches destination → receives ICMP Echo Reply → confirms destination reached.
        

---

## **7. Practical Demonstrations**

1. **Ping local router**
    
    - `ping 192.168.2.245`
        
    - Shows RTT of 6–12 ms (depending on Wi-Fi, distance, and network conditions).
        
2. **Ping Google**
    
    - `ping google.com`
        
    - DNS resolves domain → ping sends ICMP packets → shows RTT for external host.
        
    - Larger packet size → may show higher latency.
        
3. **Traceroute to local and external hosts**
    
    - `traceroute 10.2.3.254` → local network, usually only one hop.
        
    - `traceroute google.com` → external network, shows multiple hops.
        
    - Each hop shows the router IP and RTT.
        

---

## **8. Important Concepts**

- **No ports required** → ICMP works directly at IP level.
    
- **TTL (Time to Live)** → controls packet lifetime; crucial for traceroute.
    
- **TCP blackhole** → occurs when ICMP messages are blocked; can stop data transmission.
    
- **Echo request/reply** → core of Ping.
    
- **Time exceeded / unreachable** → core of Traceroute.
    

---

## **9. Key Takeaways**

- ICMP is **fundamental for network troubleshooting**.
    
- Provides **feedback about network reachability, errors, and routing**.
    
- Essential for understanding:
    
    - Ping
        
    - Traceroute
        
    - Packet fragmentation issues
        
    - TTL and packet expiry
        
- Firewall restrictions may interfere with ICMP functionality.
    
- Potential for misuse exists, so some networks restrict it.
    

---

✅ **Examples to Remember**

- Ping router → shows local latency.
    
- Ping external host → shows external latency.
    
- Traceroute → shows path to host and identifies routers/hops.
    
- TTL expiration → generates ICMP Time Exceeded → used in traceroute.
    

---

If you want, I can also **draw a diagram summarizing ICMP flow for Ping and Traceroute**, similar to the examples in the transcript—it will make it much easier to visualize.

Do you want me to do that next?