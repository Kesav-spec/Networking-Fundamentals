[[DNS]]
[[IP Protocol]]
# TLS (Transport Layer Security) - Comprehensive Study Notes

## Table of Contents

1. [Introduction to TLS](#introduction-to-tls)
2. [TLS in the OSI Model](#tls-in-the-osi-model)
3. [Vanilla HTTP (Unencrypted)](#vanilla-http-unencrypted)
4. [HTTPS and TLS](#https-and-tls)
5. [Symmetric vs Asymmetric Encryption](#symmetric-vs-asymmetric-encryption)
6. [TLS 1.2 Handshake with RSA](#tls-12-handshake-with-rsa)
7. [Forward Secrecy Problem](#forward-secrecy-problem)
8. [Diffie-Hellman Key Exchange](#diffie-hellman-key-exchange)
9. [TLS 1.3 Improvements](#tls-13-improvements)
10. [Additional Concepts](#additional-concepts)

---

## Introduction to TLS

### What is TLS?

- **Transport Layer Security** - fundamental way to encrypt communication between any two parties
- Built as a standard for encryption because we can't send IP packets with plain text data that everyone can read
- TLS is a rich topic with extensive history, deserving its own course

### Why Standards Matter

- Encryption can happen anywhere, but we need standardized approaches
- Standards ensure interoperability and security best practices

### Lecture Coverage

- TLS discussion through HTTP (though TLS can be built on literally any protocol)
- Anything from layer 7 down to the TLS layer can be encrypted
- Focus on practical implementations: TLS 1.2 and TLS 1.3

### Version History

- **TLS 1.0 and 1.1**: Insecure, no longer used or recommended
- **TLS 1.2**: Still widely used for backward compatibility
- **TLS 1.3**: Current best candidate, most secure and efficient

---

## TLS in the OSI Model

### Layer Placement

**TLS is arguably Layer 5 (Session Layer)**

**Reasoning:**

- TLS is **stateful** - maintains state information
- Has state associated with file descriptors of TCP handshake
- While TCP is Layer 4, session variables and window sizes live in Layer 5
- Has a "session" that is agreed upon between parties

**Important Note:** This placement isn't written in stone - it's more intellectual/theoretical discussion

---

## Vanilla HTTP (Unencrypted)

### How HTTP Works Without Encryption

#### Architecture

```
Client ←--TCP Handshake--→ Server (Port 80)
   |                           |
   |-------- Request ------→   |
   |                           |
   |←------- Response ------   |
   |                           |
   └------ Connection Close ---|
```

#### Request Structure

```http
GET / HTTP/1.1
[Headers]
[Body - if present, GET usually doesn't have bodies]
```

#### Process Flow

1. **TCP Handshake** - Establish connection with SYN, SYN-ACK, ACK
2. **Request Sent** - Client sends HTTP request
3. **Segmentation** - Request moves into TCP segment(s)
    - Number of segments depends on MTU (Maximum Transmission Unit)
4. **IP Encapsulation** - Segments move into IP packets
5. **Response** - Server responds with headers and body (e.g., index.html)
6. **Response Segmentation** - Response becomes one or more segments
    - Number depends on TCP congestion control algorithm
    - Initially slow (Slow Start algorithm)
7. **Connection Close**

### The Problem

**Everything is UNENCRYPTED**

- Anyone in the middle can read the request
- Routers can see the content
- ISPs can see all IP packets passing through
- **This is not acceptable for secure communication**

---

## HTTPS and TLS

### The Solution: Encryption

#### HTTPS = HTTP over TLS

#### Modified Process

```
Client ←--TCP Handshake--→ Server
   |                           |
   |←--TLS Handshake------→    |  (Key Exchange)
   |                           |
   |--Encrypted Request--→     |
   |                           |
   |←-Encrypted Response--     |
```

### The Critical Challenge

**How do we share a symmetric key?**

**Requirements:**

1. Same key must exist on both client and server
2. Nobody in the middle should have this key
3. Key exchange must happen securely

**The Process:**

1. Open TCP connection
2. Perform TLS handshake to share symmetric encryption key
3. Encrypt GET request with shared key
4. Server decrypts with same key
5. Server encrypts response with same key
6. Client decrypts response

### TLS Goals

1. **Encrypt communication** - Protect data in transit
2. **Authenticate the server** - Verify server identity through certificates
3. **Maintain integrity** - Ensure data isn't tampered with

### Authentication Process

- Server sends a certificate
- Certificate relies on **PKI (Public Key Infrastructure)**
- Uses asymmetric key algorithms
- Certificate contains public key
- Verification chain goes back to Certificate Authority (CA)
- CA verification goes back to root CA

### TLS Extensions

**Client Hello Extensions Include:**

- **SNI (Server Name Indication)** - Indicates which hostname client is connecting to
- **Pre-shared Key** - For resuming previous connections
    - Enables **Zero RTT (0-RTT)** - No roundtrips needed
    - Can encrypt from first step if previous connection was established

---

## Symmetric vs Asymmetric Encryption

### Symmetric Encryption

#### Characteristics

- **Same key encrypts and decrypts**
- **Much faster** than asymmetric encryption
- Uses XOR operations on content blocks
- XORs blocks of content (if block-based algorithm)
- Extremely fast execution

#### Why It's Fast

- Simple XOR operations
- Block-based processing
- Minimal computational overhead

#### The Problem

- **Key distribution challenge**
- Cannot just send key across the network (anyone can grab it)
- This is "the gist of the situation" - how to exchange the key without getting caught

### Asymmetric Encryption

#### Characteristics

- **Two different keys:**
    - One key encrypts
    - Different key decrypts
- Cannot use encryption key to decrypt
- Cannot use decryption key to encrypt

#### Common Algorithm

**RSA** - One of the most popular asymmetric encryption algorithms

- **Public Key** - Can be shared, contained in certificates
- **Private Key** - Never shared, kept secret

#### Why It's Slow

- Relies on **exponential operations**
- Exponentials require significant computation
- Needs more CPU power
- Requires more processing time
- Consumes more energy

### Why We Use Symmetric for TLS

**Speed is critical:**

- Encrypting large files (e.g., 16KB JavaScript files) with asymmetric encryption would be extremely slow
- Symmetric encryption handles bulk data efficiently
- Asymmetric encryption only used for key exchange

### Exception: SSH

- SSH uses public/private key encryption
- Works because SSH sends commands (small data)
- Not transferring large files in typical SSH sessions
- File transfers via SSH (SCP/SFTP) would be slower with pure asymmetric encryption

---

## TLS 1.2 Handshake with RSA

### Important Note

**Avoiding complex mathematics** - Not essential for network engineers, but mentioned for those interested

### Architecture Overview

```
Client ←--TCP Connection--→ Server
   |                           |
   |--TLS Client Hello--→      |
   |                           |
   |←-Server Cert + Public Key-|
   |                           |
   |--Encrypted Pre-Master--→  |
   |                           |
   [Both now have symmetric key]
   |                           |
   |←--Encrypted Traffic---→   |
```

### Detailed Process

#### Step 1: TLS Client Hello

**Client sends encryption request:**

- "Hey, I want to encrypt"
- Specifies key exchange algorithm (e.g., RSA)
- Specifies symmetric key algorithm:
    - **AES** - Advanced Encryption Standard
    - **ChaCha** - Alternative symmetric algorithm

**Two algorithms needed:**

1. **Key exchange algorithm** - To securely exchange the symmetric key
2. **Symmetric key algorithm** - For actual data encryption (must be fast)

#### Step 2: Server Response

**Server replies with:**

- Server certificate
- Server's public key
- Request: "Generate a pre-master secret and send it to me"

#### Step 3: Client Generates Key

**Client creates the "golden key" (symmetric key):**

- Actually generates a "pre-master secret"
- Pre-master is input to generate the actual symmetric key
- Takes server's public key
- **Encrypts the pre-master secret with server's public key**
- Sends encrypted pre-master across the wire

#### Step 4: Secure Transmission

**What happens in the middle:**

- Anyone intercepting sees encrypted data
- Cannot decrypt without corresponding private key
- TLS handshake labeled as "Change Cipher Spec" and "Finish"

#### Step 5: Server Decryption

**Server receives encrypted pre-master:**

- Uses **private key to decrypt** the content
- Extracts the pre-master secret
- Derives the symmetric key from pre-master
- **Both client and server now have the same symmetric key**
- Nobody in the middle can obtain it

#### Step 6: Encrypted Communication

**Symmetric encryption begins:**

- Both parties use the symmetric key
- All subsequent traffic is encrypted/decrypted with this key
- Fast and efficient for bulk data

### Why Not Use Public Key for Everything?

**Could we use public key encryption for all data?**

- Theoretically yes - client encrypts with public key, server decrypts with private key
- **Problem: Extremely slow**
- Sending large files (e.g., 16KB JavaScript) would be painfully slow
- Public/private key encryption only practical for small data amounts

---

## Forward Secrecy Problem

### The Scenario: Perfect Forward Secrecy Issue

#### Attacker Position

**Man-in-the-middle attacker (e.g., ISP):**

- All IP packets pass through ISP infrastructure
- ISP can see all traffic (encrypted, but visible)
- **ISP can record everything to disk**

#### The Recording Attack

**Attacker strategy:**

1. Record all encrypted traffic for extended period (months/years)
2. Store terabytes of encrypted communications
3. Cannot currently decrypt - encryption is strong
4. Wait for an opportunity to obtain the server's private key

**Initial Assessment:**

- "Who cares if you record? You can't decrypt anything"
- "Run quantum computers against it - still takes millions of years to break"

### The Critical Vulnerability

#### Question: What if attacker gets the private key?

**How could this happen?**

- "You can't just get it - you're an ISP, no server access"
- **BUT - It has happened before**

### Real-World Example: Heartbleed

#### The Heartbleed Bug

**OpenSSL Vulnerability:**

- **OpenSSL** - Library used for TLS and encryption
    - People can't write this complex code themselves
    - Standard library used across the internet
- **The Bug:** Allowed memory leakage from server

#### How Heartbleed Worked

1. Bug allowed attackers to crash OpenSSL
2. Crash leaked parts of server memory
3. Memory dump contained "junk" data
4. **Within that junk: The private key (GOLD)**
5. Attackers extracted private keys from server memory

### The Attack Execution

#### Once Private Key is Obtained

**What the ISP/attacker can do:**

1. Loop through all recorded encrypted traffic
2. For each TLS session:
    - Find "Change Cipher Spec" messages
    - Use private key to decrypt the encrypted pre-master secret
    - Derive the symmetric key for that session
    - Decrypt all traffic for that session
3. Repeat for every recorded session

#### Why This Works

- **Private key is the same across sessions**
- **Symmetric keys differ per session** - Doesn't matter!
- With private key, attacker can derive any session's symmetric key
- Can decrypt past communications retroactively

### The Problem Statement

**Lack of Forward Secrecy:**

- Future compromise of private key exposes past communications
- "Forward secrecy" means: past sessions remain secure even if current keys are compromised
- RSA key exchange **lacks perfect forward secrecy**

### Industry Response

#### Avoiding RSA

**People try to avoid RSA key exchange because:**

- Lacks forward secrecy
- Future private key compromise = all past traffic compromised
- Recorded conversations can be decrypted retroactively

#### Mitigation Strategy: Short-Lived Certificates

**Reduce exposure window:**

- Certificate validity reduced to **3 months** or less
- **Cloudflare** uses **2-week certificates** for enhanced security
- Even if private key is compromised, only limited window of traffic is exposed

**Benefits:**

- Limits damage from private key compromise
- Reduces value of recording encrypted traffic
- Encourages more frequent key rotation

---

## Diffie-Hellman Key Exchange

### Why Diffie-Hellman?

**Better key exchange algorithm:**

- Provides forward secrecy
- More secure than RSA key exchange
- Requires different compromise model

### Mathematical Foundation

#### The Math (High Level)

**Note:** This section covers mathematics for those interested - not essential for network engineers

#### Key Components

**Three numbers needed to generate symmetric key:**

1. **Private Key X** (Client) - Must remain private
2. **Private Key Y** (Server) - Must remain private
3. **Public Parameters (G and N)** - Can be shared publicly

**Formula:**

- Combine all three → Get the "golden key" (symmetric key)

### The Brilliant Property

#### Unbreakable Combinations

**Key insight:**

- Combine private key + public parameters = **Unbreakable result**
- This combined value can be shared publicly
- **Cannot extract private key from combined value**

#### Two Unbreakable Values

1. **G^X mod N** - Client's public value
2. **G^Y mod N** - Server's public value

### Mathematical Details

#### Public Parameters

- **G** - Must be a prime number
- **N** - Must be a large prime number
- Both can be shared publicly

#### Client's Calculation

```
G^X mod N
```

- G raised to power of private key X
- Result modulo N
- **Cannot reverse to find X**
- Cannot use logarithms to extract X (modulo operation prevents this)

#### Server's Calculation

```
G^Y mod N
```

- G raised to power of private key Y
- Result modulo N
- **Cannot reverse to find Y**

### The Exchange Process

#### What Can Be Shared

- **G^X mod N** - Can be transmitted publicly (unbreakable)
- **G^Y mod N** - Can be transmitted publicly (unbreakable)
- Even if attacker knows G and N, cannot extract X or Y

#### Final Key Derivation

**Server's Computation:**

```
(G^X mod N)^Y mod N = G^(X*Y) mod N
```

- Server receives G^X mod N from client
- Raises it to power Y (server's private key)
- Gets symmetric key

**Client's Computation:**

```
(G^Y mod N)^X mod N = G^(X*Y) mod N  
```

- Client receives G^Y mod N from server
- Raises it to power X (client's private key)
- Gets same symmetric key

**Mathematical Property:**

```
G^(X*Y) = G^(Y*X)
```

- Order doesn't matter
- Both arrive at identical symmetric key
- This is the "input to the symmetric key algorithm"

### Why It's Slower

**Performance consideration:**

- Relies on **exponential operations**
- Exponentials are computationally expensive
- Slower than simple XOR operations
- But only done once during handshake
- Bulk data still uses fast symmetric encryption

### Security Levels

- **Standard Diffie-Hellman** - Secure but can be broken with certain attacks depending on key size
- **Elliptic Curve Diffie-Hellman (ECDH)** - Even better algorithm than standard DH
    - Provides same security with smaller key sizes
    - More efficient computationally

---

## TLS 1.3 Improvements

### Background

**TLS 1.2 Options:**

- TLS 1.2 has option to use Diffie-Hellman
- Can also use Elliptic Curve Diffie-Hellman (better algorithm)
- These alternatives address forward secrecy problems

### TLS 1.3 Philosophy

**Simplification and Security:**

- **Removes negotiation round trip**
- **Mandates Diffie-Hellman (or ECDH)**
- No option to use insecure RSA key exchange

### Handshake Comparison

#### TLS 1.2 Handshake (2 Round Trips)

```
Client → Server: "What should we use?"
Server → Client: "Let's use RSA/DH and AES/ChaCha"
Client → Server: [Key exchange begins]
Server → Client: [Key exchange completes]
```

**Problems:**

- First round trip is just negotiation
- Additional latency before encryption can begin
- Total: **2 round trips** before encrypted communication

#### TLS 1.3 Handshake (1 Round Trip)

```
Client → Server: "Here's my DH parameters immediately"
Server → Client: "Here's mine, we're done"
[Encrypted communication begins]
```

**Improvements:**

- **No negotiation phase** - Just use Diffie-Hellman
- Client sends DH parameters in first handshake
- Server immediately knows what to do
- Total: **1 round trip** before encrypted communication

### TLS 1.3 Detailed Process

#### Step 1: Client Hello with DH

**Client immediately sends:**

- Private key (X) - kept secret locally
- Public parameters (G and N)
- **G^X mod N** - Computed and sent immediately

**What can be intercepted:**

- Attacker can see G^X mod N
- Attacker knows G and N
- **Cannot extract X** - mathematically infeasible

#### Step 2: Server Response

**Server receives G^X mod N:**

1. Generates its own private key (Y)
2. Computes symmetric key: **(G^X mod N)^Y = G^(X*Y) mod N**
3. Prepares response: Combines Y with public parameters
4. Computes **G^Y mod N**
5. Sends G^Y mod N to client (unbreakable)

#### Step 3: Client Derives Key

**Client receives G^Y mod N:**

1. Takes received value
2. Raises it to power of X (client's private key)
3. Computes **(G^Y mod N)^X = G^(X*Y) mod N**
4. **Both now have identical symmetric key**

#### Step 4: Encrypted Communication

- Exchange complete after single round trip
- Both parties have symmetric key
- Encryption begins immediately

### Zero RTT (0-RTT) - Even Faster

#### Concept

**No round trips at all:**

- Client and server have communicated before
- They agree on a **pre-shared key (PSK)**
- Client can encrypt data in the very first handshake

#### How It Works

1. Previous connection established PSK
2. Client includes PSK in Client Hello
3. Client **immediately encrypts application data**
4. Server looks up PSK
5. Server uses PSK to decrypt immediately
6. **Zero round trips** - data encrypted from first packet

#### Trade-offs

- Slightly stateful (must remember PSK)
- Replay attack concerns
- Not as secure as full handshake
- But extremely fast for resuming connections

---

## Additional Concepts

### Certificate Size Problem

#### The Issue

**Certificates are large:**

- Server sends certificate in handshake
- Certificate contains significant data:
    - Public key
    - Server information
    - Signature chain
    - Extensions

#### Impact on Performance

**Multiple TCP segments required:**

- Lecture shows "one arrow" for certificate
- Reality: **Many TCP segments**
- Increases handshake latency

#### Proposed Solution

**RFC for Certificate Compression:**

- Request For Comments (RFC) exists
- Proposes compressing certificates
- **Currently NOT implemented** (as of lecture)
- Would reduce segment count
- Would improve handshake performance

### TCP Layer Integration

#### Important Reminder

**TLS sits on top of TCP:**

- All TLS 1.2 and 1.3 handshakes use TCP
- Must consider TCP segment sizes
- MTU (Maximum Transmission Unit) affects segmentation
- Must understand TCP congestion control

#### Segment Considerations

**Need to know:**

- How large TLS handshake messages are
- How they get segmented into TCP segments
- Impact of TCP slow start on handshake performance
- Certificate payload size affects number of segments

### Slow Start Reference

**TCP Slow Start:**

- Mentioned in lecture context
- Affects how quickly segments are sent
- Initially conservative (slow)
- Gradually increases sending rate
- Impacts TLS handshake performance
- "We talked about this" - referenced earlier in course

---

## Key Takeaways and Summary

### Protocol Evolution

1. **Vanilla HTTP** - Unencrypted, insecure
2. **HTTPS with TLS 1.2** - Encrypted, 2 round trips
3. **HTTPS with TLS 1.3** - Encrypted, 1 round trip (or 0 with PSK)

### Encryption Methods

1. **Symmetric** - Fast, same key encrypts/decrypts, used for bulk data
2. **Asymmetric** - Slow, different keys, used for key exchange
3. **Hybrid Approach** - Use asymmetric to exchange symmetric key, then use symmetric for data

### Key Exchange Algorithms

1. **RSA** - Older, lacks forward secrecy, vulnerable to private key compromise
2. **Diffie-Hellman** - Better, provides forward secrecy, mathematically elegant
3. **Elliptic Curve DH** - Best, more efficient than standard DH

### Security Principles

1. **Forward Secrecy** - Past sessions remain secure even if current keys compromised
2. **Authentication** - Verify server identity through certificates and PKI
3. **Key Rotation** - Use short-lived certificates (2 weeks to 3 months)

### Performance Optimization

1. **TLS 1.3** - Reduces handshake from 2 to 1 round trip
2. **0-RTT** - Eliminates round trips for resumed connections
3. **Certificate Compression** - Proposed but not yet implemented
4. **Symmetric Encryption** - Fast enough for large data transfers

### Real-World Lessons

1. **Heartbleed** - Example of how implementation bugs can expose private keys
2. **ISP Recording** - Threat model for why forward secrecy matters
3. **Library Dependencies** - Can't write TLS yourself, rely on OpenSSL/similar
4. **Backward Compatibility** - Why TLS 1.2 still exists alongside 1.3

---

## Questions and Further Study

### Suggested Areas for Deeper Understanding

1. Certificate chains and PKI infrastructure
2. SNI (Server Name Indication) in detail
3. Elliptic Curve Cryptography mathematics
4. TLS extension mechanisms
5. Zero RTT security implications
6. Certificate transparency logs
7. Modern attacks on TLS
8. Performance tuning of TLS implementations

### Practical Considerations

1. How to choose cipher suites
2. When to use TLS 1.2 vs 1.3
3. Certificate management best practices
4. Monitoring TLS performance
5. Debugging TLS handshake failures
6. Load balancer TLS termination
7. TLS session resumption strategies

---

## Glossary

**Terms and Definitions:**

- **Asymmetric Encryption** - Encryption using two different keys (public and private)
- **Certificate** - Digital document containing public key and server identity
- **Certificate Authority (CA)** - Trusted entity that signs certificates
- **ChaCha** - Symmetric encryption algorithm (alternative to AES)
- **Change Cipher Spec** - TLS protocol message indicating encryption parameters are changing
- **Diffie-Hellman** - Key exchange algorithm providing forward secrecy
- **ECDH** - Elliptic Curve Diffie-Hellman, more efficient variant
- **Forward Secrecy** - Property where past sessions remain secure if current keys are compromised
- **Heartbleed** - OpenSSL vulnerability that leaked private keys from memory
- **HTTPS** - HTTP over TLS (encrypted HTTP)
- **MTU** - Maximum Transmission Unit, affects packet segmentation
- **OpenSSL** - Common library for implementing TLS
- **PKI** - Public Key Infrastructure, system for managing certificates
- **Pre-Master Secret** - Input used to derive the symmetric encryption key
- **Private Key** - Secret key in asymmetric encryption, never shared
- **PSK** - Pre-Shared Key, used for 0-RTT connections
- **Public Key** - Shareable key in asymmetric encryption, contained in certificates
- **RFC** - Request For Comments, internet standards documents
- **RSA** - Asymmetric encryption algorithm named after Rivest, Shamir, Adleman
- **SNI** - Server Name Indication, TLS extension for virtual hosting
- **Symmetric Encryption** - Encryption using the same key for encrypt and decrypt
- **TLS** - Transport Layer Security, protocol for encrypted communication
- **Zero RTT (0-RTT)** - Connection resumption with no handshake round trips

---
