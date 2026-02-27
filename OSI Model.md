![[Pasted image 20260110021727.png]]

   the request sent by nodejs application can run on any server because we can send signlas in wifi lite light signals radio wave but we need a standard its really takebn for granted
   
   if every equipment has a diffrent standard we cannot move on
   regardless of the underlining medium we can upgrade the actual network
   
   
   innovation can be done at each layer seperately without affecting the rest of the models
   
   lets say if we invent something that 

![[Pasted image 20260110023033.png]]
The json we talked about in [[Backend Communication Desgin Patterns (Request and Response)]] is deserialized in layer 6 encoding, serialization

the application sends the whole object but the conversion of encoding happensthere to serialization  or UTF 8 whatever is encoded 
# session layer
*TLS happens 
 where State effectively sets place
 TCP is a stateful protocol
 Capturing a connection and save it or do pooling about it
 
 layer 4 
 everything is built on either TCP/UDP ports establishing
 layer 3
 Network -IP we dont know what ports are yet
 we only know ip addresses routing of the IP addresses
Layer 2
 hey this wifi has this mac address i want to send a frame to it
  we dont know about ip address we only know about the mac addresses
  ethernet, wifi 8
  
  
  
  *We send frames at layer 2 and we send packets at layer 3, we send segments of the packets in TCP layer 4  we send datagrams at layer 4 if UDP*
  
  *physical layer*
 once we get the frames hoiw do we transport to its medium electric signal
 whether its fiber or light waves
 someone need to connect this electreic signal back to layer 2 frame
 well  first frames to binaries and then binaries to rames then frames to packets then packets to segments
 
# Example of OSI layers in senders
![[Pasted image 20260110025958.png]]
Post request can send body 
we cannot send body in GET request so POST example
POST request with Jso0n data to HTTPs Server in layer 1 application

the presentatation layer takes the json object and seserialize to flat byte strings

Session layer request tio establish TCP connection and TLS connection

Layer 4 Transport layer sends a Syn Request on target port 443
not sending data just Syn req as of now
Layer 3 Syn is placed an IP packet and then adds source and dest IP

Data link layer 
each packet goes intoa single frame and adds the source and dest mac Address
 
 physical layer
 Each frame becomes string of bits which cnverted into either a radio signal (wifi), electric signal (ethernet) or light (fiber)
 
# OSI layer from receiver
![[Pasted image 20260110032558.png]]
  Receiver received electric signals light is converted into digital digits
  bits from layer 1 are assembled into frames 
  frames from layer 2 are assembled into ip packet
  ip packets from layer 3 assembled into tcp segments
  Deals with congesion comtrol flow / retransimission 
  
  if segment is a syn no further layers still processing connection req
  once we have connection we get the json back in our next request
  deserialize flat byte strings back to json object  
  
serialize python and deserialize into go ? doesnt mtter

to create session from session to session not really need to go thriougfh all 7 layers

![[Pasted image 20260111003238.png]]
Syn- ack client session to server session
to create a session
![[Pasted image 20260111003447.png]]
 ![[Pasted image 20260111003739.png]]
 switch can connect diffrenrt subnet together and can connect hosts in the same subnet


Load balancers
![[Pasted image 20260111004139.png]]

Layer 4 
IP address and ports as layer 4 load balancers
everyone can read your ports


if you go to application layer you need to stop the session and decrypyt
 you need a certficate to decrypt
 load balancing based on the port
 VPN is a layer 3 protocol
 
 takes the ip packets and put them in another ipp packets
 

 if i want to access a web /images
 / path is encrypted most of the times
  thats where layer 7 proxies come into pkay
  
  ![[Pasted image 20260111005130.png]]
  TCP IP stack



 
 