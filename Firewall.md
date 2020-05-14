# Firewall
## Introduction
+ It ss a hardware or software preventing unauthorized traffic accessing our trusted network
+ Firewall is an effective means of protecting our network
    + Used as perimeter defense
    + Interconnect networks with differing trust
    + __A singlechoke point__ of control and monitoring
    + Auditing and controlling access → alarms for abnormal behavior

![firewall](firewall.jpg)
### Goals
1. All traffic must pass through the firewall
2. Only authorized traffic willo be allowed to pass through the organization
3. Firewall itself is immune to penetration (could secure workstations and servers)
    + Requires hardening system with secured OS
### Control technique
1. __Service control__ : control type of service, that can be accessed e.g. IP address, protocol, port number
2. __Direction control__ : direction in which particular service may be initiated and allowed to flow through the firewall
3. __User control__ : user identity. Identify user who can access to the system
4. __Behavior control__ :  how particular services are used e.g. spam mail filter
### Capabilities & Limits
#### capabilities
+ defines a single choke point to prevent unauthorized traffic
+ provides a location for monitoring security events
+ convenient platform for some Internet functions such as NAT, usage monitoring, IPSEC VPNs
#### Limitation
+ cannot protect against attacks bypassing firewall e.g. dial-up modem
+ may cannot protect __threats from internal__
+ improperly secure wireless LAN
+ laptop, PDA, portable storage device __infected outside__ then used inside => BYOD (Bring Your Own Device)
## Type of FW
+ __Positive filter__: allow packet that meets criteria
+ __Negative filter__: reject 
packet that meets criteria
1. Packet Filtering Firewall (Stateless)
2. Stateful Inspection Firewall
3. Application-Level Gateway
4. Circuit-Level Gateway

### Packet Filtering Firewall (Stateless)
Apply rules to packets in/out of firewall based on information in packet header
+ IP Source Address, Destination Address
+ Protocol/Next Header (TCP, UDP, ICMP)
+ TCP or UDP source & destination ports
+ TCP Flags (SYN, ACK, FIN, RST, PSH, etc)
+ ICMP message type

![filtering](fw_filtering.jpg)
#### FW acts according to its policy
+  Check rule on IP and TCP header in order
    + if match found, forwardor discard packet
    + If no match, use __default__ rule/policy
        + __discard-prohibit__ unless expressly permitted (close policy)
            + more conservative, controlled, visible to users
        + __forward-permit__ unless expressly prohibited (open policy)
            + easier to manage/but less secure

![ex1](fwex1.jpg)
![ex2](fwex2.jpg)
#### Port numbering
__TCP Port Permanent assignment__
+ Ports <1024 assigned permanently for servers, examples:
    + 20,21 for FTP and 23 for Telnet
    + 25 for server SMTP and 80 for HTTP

__TCP Client Port__
+ Ports >1024 must be available for client to make any connection
+ Client port number does not fix.

__This presents a limitation for stateless packet filtering__
+ If client wants to use port 2048, firewall must allow incoming traffic on this port
#### Weakness
+ cannot prevent attack on application bugs
+ limited logging functionality
+ no support for advanced user authentication
+ vulnerable to attacks on TCP/IP protocol bugs e.g., IP address spoofing
+ improper configuration can lead to security breaches
####  Possible attacks
+ IP address spoofing
+ Source routing attacks
+ Tiny fragment attacks
### Stateful Inspection Firewall
Review packet header information but also keeps info on TCP connections
+ Typically low “known” port no. for server and high port no. dynamically assigned client port no.
+ simple packet filter must allow all return high port numbered packets back in
+ stateful inspection firewall tightens rules for TCP traffic using a directory of TCP connections
+ only allow incoming traffic to high-numbered ports for packets matching an entry in this directory
+ may also track TCP sequence numbers as well

![stateful](statefile.jpg)

![stateful](stateful_fig.jpg)
+ created for outbound TCP
+ Incoming traffic to high-numbered ports are allowed if they fit to the profile of one in this directory

![outbounf](outbound.jpg)