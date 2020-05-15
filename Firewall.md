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
---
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

### Application-Level Gateway(Proxy server)
+ Act as a relay of application-level traffic
+ user contacts the gateway with remote host name to access
+ __Authenticate themselves__
+ gateway contacts application on remote host and relays TCP segments between server and user
+ Like abufferfrome.g.portscan,applicationattacks
+ must have proxy code for each application
+ Can work as content filtering
+ __more secure than packet filters__
+ easy to log and audit•but have higher overheads 

![ap1](application_level.jpg)
![ap2](ap2.jpg)

#### Advantage
+ Proxy can log all connections, activity in connections
+ Proxy can provide caching
+ Proxy can do intelligent filtering based on contents
+ Proxy can perform user-level authentication 
#### Disadvantage
+ Not all services have proxies versions
+ May need different proxy servers for each service
+ Require modification of client
+ low performance
### Circuit-Level Gateway
+ Set up two TCP connections: one for inside users and one for outside hosts
+ Relay TCP from one connection to the other without examining contents
    + independent of application logic
    + determine whether relay is permitted

![circuit](circuit.jpg)

+ typically used with __trusted inside users__
+ may use application-level gateway for ___inbound traffic___ and circuit-level gateway for ___outbound traffic___
+ hence lower overheads

![circuit](curcuit2.jpg)

---
## Base firewall
+ It can be stand alone machine
+ Running on Common OS e.g. Window, Linux. OSX
+ Implement firewall functions as a software module in a router or LAN switch
+ Several options for locating firewall:
    + bastion host
    + host-based firewall
    + personal firewall
### Bastion host
+ It is a strongpoint in the network
+ platform for __application/circuit-level gateways__
+ Characteristic
    + run secure OS version and install only essential services
    + may require user authentication to access proxy or host
    + each proxy allows access only to specific hosts
    + each proxy be small, simple, checked for security
    + each proxy is independent, run as non-privileged
    + limited disk access, hence read-only code

![bastion](bastion_based.jpg)

### Host-Based Firewall
+ Used to secure individual host
+ available in many OS or can be installed as an add-ons
+ filter packet flows
+ often use in server
+ advantages
    + tailored filter rules for specific host needs
    + protect from internal and external threats
    + __additional layer of protection__ to organization firewalls
### Personal firewall
+ controls traffic flow to or from PC or workstation
+ for both home or corporate use
+ may be a software module on PC
+ Can be installed in home cable/DSL gateway
+ typically much less complex
+ __Primary role is to deny unauthorized remote access__
+ may also monitor outgoing traffic to detect/block worm/malware activity
## Firewall Locations and configurations
+ Firewall is positioned to provide a protective barrier
+ It is between internal and external network
+ Security admin must decide on the location and number of firewalls needed
+ Many options proposed
---
## DMZ
+ Goal is to add an additional layer of security to Internal network
+ External attacker only has access to equipment in the DMZ, but they cannot access to another part of network

![dmz](dmz2.jpg)
---
## Virtual Private Networks (VPN)

![vpn](vpn.jpg)
---
## Firewall Topologies
### Host-based firewall & Personal firewall & Screening router
For home-office and small office

![screen](screen.jpg)

### Single bastion inline
For small and medium organization

![single](single.jpg)

### Single bastion T
For medium-large organizations

![single](singleT.jpg)

### Double bastion inline
For large businesses and government organizations

![double](double.jpg)

### Double bastion T
For large company or government network

![single](doubleT.jpg)
---
## NGFW VS WAF
### NGFW (Next-Generation Firewall)
+ Combine several functions of network security devices e.g.,
    + NAT
    + IDS/ IPS
    + Packet filtering FW, Stateful inspection FW
    + May include deep packet inspection (look at actual data)
### WAF (Web Application Firewall)
+ Design specifically for protection from Web attacks
+ Check only at the specific Application layer fields of a web application
+ compensate for insecure coding practices