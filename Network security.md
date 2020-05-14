# Network Security
## Perimeter Security Topologies
+ Using firewall and router on the network edge to block threat from the outside network.
+ Permit secure communication between org. and third parties
+ Key enable for many mission-critical network services.
+ Block or asmit data flow from other networks based on these criteria:
    + Type (Protocol: HTTP, SSH, SMS)
    + Source of IP address
    + Destination IP address
    + Content in the message

### __Example of perimeter__
#### One perimeter

![1p](onep.jpg)
#### Two perimeter

![1p](twop.jpg)

### Security Zones
+ ___DMZ___ 
+ ___Intranets___
+ ___Extranets___

#### DMZ
___DMZ___ : ___DMZ___ or ___demilitarized zone___ is a physical or logical subnetwork that contains and exposes an organization's external-facing services to an untrusted, usually larger, network such as the Internet. 
    + ___Purpose___: To add additional layer of security to an local area network(LAN) or organization
    + For extra security, the __DMZ__ is use with __2 firewalls__
    + Goal: 
        1. Contain any compromise to the DMZ
        2. Prevent attack that will spread to all area of network.

![dmz](dmz.jpg)

#### Intranets
+ __Intranets__ uses the same protocols as the p[ublic Internet, but it can only access by the inside users (employee of organization)
+ __Disadvantage__: trusted user cannot use remote to accesss to information

#### extranets
+ __Extranets__ is a cross between __Internet__ and __Intranert__, that mean not trusted internal users, vendors, business partners, and authorized set of customers can access information in extranet.

### Protection Equipments and Machanisms
+ Firewall
+ IDS/ IPS
    + Intrusion Detection System (IDS)
    + Intrusion Prevention System (IPS)
+ Spam mail filtering
+ Content scanner
+ Antivirus software

#### How to counter these attackes
+ Finding a way into the network: __Firewalls__
+ Exploiting software bugs, buffer Over flows: __IPS/ IDS__
+ Denail od Service (DoS attack): __Ingress filtering and IDS/ IPS__
+ Packet sniffing: __Encryption(SSH, SSL, HTTPS, TLS)__

## Security Attack in TCP/IP
+ TCP Port Scan
+ IP Address Spoofing Attack
+ Convert channet attack
+ IP Fragment Attack
+ TCP Flags Attack
+ TCP Session Hijacking
+ TCP SYN Attack
+ TCP DoS/DDoS Attack

### Port Scanning
__Port scanning steps__
1. Find the active IP Address by using command __ARP__ (local networks) and __PING__ (exertanl networks)
2. TCP PORT Scan: Sending __SYN__ to various ports, and wait for __SYN-ACK__ replies, If there are replies, it means there are opened port.


### IP Address Spoofing
+ The attackers replace the sender IP address with differnt address to hide attacker themselves
+ They might use DoS attack to make target cannot detect the attack
+ The attacker does not need to get data from the target, but they wants to deny ___use of the services___ by valid users without being revealed.

![spoofing](spoofing.jpg)

### TCP Covert Channels
+ They are the communication channel between two entities that can be exploited by a process or applicaiton tranfering information in a manner that can violates the system security policy.
+ Not allow in a normal process
+ Attacker can stole data from target by using this channel.

__Example__
+ ICMP messages are sent to provide control and error mechanisms
+ ICMP Echo Request message contains 8-byte header and 56- byte payload, and it should not carry any data in the payload
+ But, these packets are often used to carry secret data without alerting network admin.

__Solution__
There is only ine protection that can against this vulnerability, that is blocking ICMP packets that exceed a certain limit size

![convert1](c1.jpg)
![convert2](c2.jpg)
![convert3](c3.jpg)

### IP Fragment Attacks
+ Ping of death attack
+ Tiny fragment attack
#### IP fragmentation: Due to its large size
+ To tranmission the media, IP allow to breaking up the single large packets into smaller packets, called __fragments__.
+ TCP and UCP iis split up among the various fragment.
+ Need to reassembles those fragments by using sequence numbers and acknowledgement numbers at the destination
+ All fragments contains same ID(source, dest), and the offset indicates the starting posintion of each fragment
+ Many routers and firewalls do not perform packet reassembly.
+ __Attacker can create artificially fragment packet to mislead routers or firewall.__ 

![fragmentation](fragmentation.jpg)

#### Ping of death attack
+ Using PING command to create a packet, that have size exceed the maximum size (65535 bytes) 
+ The victiom host will crash, hang, or rebot

![ping](ping.jpg)
#### Tiny fragment attack
+ Use small fragments to force some of the TCP header info in the next fragment. The filter rules that specify patterns for those fragments will not be able to test these flags in the first octet, and thus bypass them in subsequent fragments
+ If the filter does not enforce the minimum fragment size, a disallowed packet might be passed.
+ It fools a firewall or packet filter by creating an initial fragment that is very small, that is too small to contain the TCP port number. Instead, the TCP port number will follow in the second packets.
+ Because a firewall use port number to filter the packet.
+ IDS may not notice the attack because it does not process the fragments properly
+ When the packets are reassembled at the Server, they will go to a port that should be filtered by firewall (e.g., telnetdon listening port 23).
+ __Solution__: Firewall drop all too small fragment that not include port number. 

![tiny](tiny.jpg)
![tiny](tiny2.png)

### TCP Flag Attacks
+ TCP’s three way handshake uses different flags to influence the way TCP segments are processed
+ Flag = 6-bit in TCP header
    + URG (urgent), ACK, PSH (push), RST (reset), SYN (sync seqno), FIN (finish)
+ Abuse the setting of these flags may cause the servers to crash or hang

![flag](flag.png)
#### Example
+ Send a packet with both SYN and FIN bits set
+ Victim host processes SYN flag first
+ It generates a reply segment with corresponding ACK flag set, and performs a state-transition to the state SYN-RCVD
+ Then, processes FIN flag, performs a transition to the state CLOSE-WAIT, and sends ACK segment back to attacker .. No more packets sent from attacker
+ Victim connection gets stuck in this state until keep-alive timer expires

![flag](flag2.jpg)
### TCP Session Hijacking
+ TCP session hijacking happens when a hacker takes over a TCP session between two machines
+ Since most authentication only occurs at the start of a TCP session, this allows the hacker to gain access to a machine.
+ Use __Source routing__ or __guess Seq. No.__ or __Use ARP Spoofing__

![hijack](hijacking.png)
### ARP Spoofing
+ ARP maps MAC addresses to IP addresses.
+ Attacker sends ARP reply telling his MAC address 
+ Attacker can get information from victim

![arp](arp.png)
### TCP SYN Attack
+ TCP/IP relies on the use of multiple timers during the lifetime of a session
    + FIN_WAIT and KEEP_ALIVE timer
+ They are critical for proper and accurate data transmission, and could be exploited
    + After receiving SYN,  no limit is set on the time to wait
    + Sending many packets cause multiple TCP sessions to stay open

![tcp](TCP.png)
![tcp](TCP2.jpg)
## DoS Attack
+ DoS attack is an attempt to compromise availability
+ NIST Computer Security Incident Handling Guide defines a DoSattack as: “DoS is an action that prevents or impairs the authorized use of networks, systems, or applications by exhausting resources such as central processing units (CPU), memory, bandwidth, and disk space.”

### Target
+ network bandwidth: huge traffic directed at the target server
+ system resources: overload (e.g. SYN spoofing) or crash network handling software (e.g. poison packet e.g. ping of death)
+ application resources: attack on a specific application e.g. a web server
+ Lots of web requests, each consumes significant application resources.

### Classic DoS attack
+ Use simple flooding attack, __Flooding ping command__
+ Ping command is commonly used to test connectivity
+ Aim of this attack is to __overwhelm__ the __capacity of the network__ connection to the target organization
+ Traffic can be handled by higher capacity links on the path, but packets are discarded as capacity decreases
+ Network performance is noticeably affected, __causing loss of traffic__
+ Attacker may generate large, costly queries to DB server causing valid queries are not available __(cyberslam)__
+ Attacker’s disadvantages
    + attack’s source could be clearly identified, so a legal action can be taken
    + Attackers want to hide the identity of the source. So they hide themselves by __IP Address spoofing__, __SYN Spoofing__

![classic dos](classic.png)
### IP Address Spoofing
+ use forged source addresses
+ generate large volumes of packets directed at target with different, random, source addresses
+ cause same congestion
+ responses are scattered across Internet (__back scatter traffic__)
+ real sources are much harder to identify

### SYN Spoofing Attack
+ TCP SYN attack + IP address spoofing
+ It attacks the ability of a server to respond to TCP connection requests 
+ overflowing tables used to manage them
+ Hence, this is an attack on system resources

![syn](syn.png)

#### Attackers often use spoofed addresses either
+ random source addresses
+ or that of an overloaded server
+ to block return of (most) reset packets
#### Has much lower traffic volume than flooding attack
+ attacker can be on a much lower capacity link
### Flooding Attack
+ It is depending on network protocol
+ Intent is to overloadthe network capacityon some link to a server
+ Virtually any type of network packet can be used
#### Protocol type
+ ICMP flood
    + Ping flood using ICMP echo request packets
    + Traditionally network administrators allow such packets into their networks because ping is a useful network diagnostic tool
+ UDP flood
    + Uses UDP packets directed to some port number on the target system
+ TCP SYN flood
    + Sends TCP packets to the target system
    + Total volume of packets is the aim of the attack rather than the system code
### Application-Based Bandwidth Attacks
+ Attempt to force the target to execute resource-consuming operations
+ __Effective strategy for DoSattack__
    + Example: simple request of searching may engage in lengthy operations
+ __SIP Flood__ and __HTTP-based Attacks__
#### SIP Flood
+ Exploits the INVITErequest in the SIP used in VoIP
+ INVITE request is a resource consumption  (see Figure for SIP INVITE Scenario)
+ Attacker can flood a SIPproxy with many INVITErequests with spoofed IP’s
+ Attacker can use Botnetto generate many INVITErequests for DDoS attack
+ A lot of load on SIP proxy will cause DoS

![initiation](initiation.png)
![invite](invite.png)
![sip](sip.png)
#### HTTP-based Attacks
+ __HTTP Flood__
    + Attack that bombards(ยิงรัวๆ) Web servers with HTTP requests
    + Consumes considerable resources (read, store, download etc.)
    + Spidering(Recursive HTTP flood)
        + Bots starting from a given HTTP link and following all links on the provided Web site in a __recursive__ way 
+ __Slowloris__
    + Attempts to monopolize by sending HTTP requests that never complete
    + Eventually consumes web server’s connection capacity
    + Utilizes legitimate HTTP traffic
    + Existing IDS/IPS that rely on signatures to detect attacks will generally not recognize Slowloris
__Spiders –Robots/ Bots/ Crawlers__ 
+ Web crawling is the process by which we gather pages from the web
+ Start with a comprehensive set of root URL’s from which to start the search
+ Follow all links on these pages recursively to find additional pages
+ Must obey page-owner restrictions: robot exclusion
__Slowloris__ 
+ Exploits the common server technique of using __multiple threads__ to support __multiple requests__ to the same server application
+ It attempts to utilize all available threads to handle many __incomplete__ HTTP requests (sending partial requests) e.g., finishing lines are missing
+ This causes a Web server to wait and keep open
+ The attack continues with __Slowloris__ sending  additional incomplete HTTP requests periodically to keep connection alive
+ __Result in long standing Slowris connecting__: It will consume more and more resource until server is unavailable to legitimate users
+ Countermeasure: 
    + __Limiting the rate__ of incoming connections from particular hosts
    + Varying the __timeout__ on connection
    + __Delayed binding__ : load balancer will delay HTTP request sending __until complete__ request is obtained
### Distributed DoS(DDoS) attack
+ Have limited volume if a __single source__ is used
+ __multiple systems__ generate much higher traffic volume to form a __DDoS Attack__
+ often compromised PC’s / workstations
    + __zombies__ with backdoor programs installed
    + Large collection of zombies form a botnet under attacker’s control

![ddos](ddos.png)
### Reflection Attack
+ use normal behavior of network
+ attacker sends packet with spoofed source addressbeing that of target to a server
+ server response is directed at target
+ if send many requests to multiple servers, response can flood target
+ various protocols e.g. UDP or TCP/SYN
+ ideally want response larger than request
+ prevent if block source spoofed packets
+ further variation creates a __self-contained loop__ between intermediary and target e.g. echo service
+ fairly easy to filter and block suspicious combinations of source & destination ports

![reflection](reflection.png)
### Amplification Attacks
+ Direct original request to broadcast address 
+ Prevention: notallow direct broadcast to be routed into network from outside

![amplification](amplification.png)
#### DNS Amplification Attacks
+ use DNS requests with spoofed source address being the target
+ exploit DNS behavior to convert a small request to a much larger response
    + A 60-byte request to a 512 –4000-byte response
+ attacker sends series of DNS requests to multiple well connected servers, which flood target by responses from servers
    + need only moderate flow of request packets
    + DNS servers will also be loaded
### DoSAttack Defenses
+ Attacks cannot be prevented entirely 
+ High traffic volumes may be legitimate
    + Results of high publicity sites
        + Slashdot news had led to “slashdotted”, “flash crowd”, “flash event”
    + Results of very popular sport site, e.g. Olympics 
+ Legitimate traffic may be created by an attacker
+ Difficult to prevent this type of either __accidental__ or __deliberate__ overload
### Defense Against DDoS
1. prevention and preemption (before)
    + Enforcing policies for resource consumption
    + Provide backup resources
    + modify system and protocol to reduce possible DDoS attacks
2. detection and filtering (during)
    + Looking for suspicious pattern of behavior
    + Filtering out suspicious packets
3. source tracebackand identification (during and after)-to identify the source of attacks
4. reaction (after) –attempt to eliminate the effects of attacks
### Attack Prevention
+ block spoofed source addresses
    + on routers as close to source as possible
    + still far too rarely implemented
+ rate controls in upstream distribution nets
    + on specific packets types 
    + e.g. some ICMP, UDP, TCP/SYN
+ use modified TCP connection handling
    + use SYN cookies when table is full
    + or selective or random drop when table full
    + modify parameters of TCP/IP, e.g., size of TCP connection table, timeout, rate limits, ...
+ block IP directed broadcasts by ISP –amplification attack
+ block suspicious services or combinations (of source and destination ports) –reflection attack
+ manage application attacks with “puzzles”(e.g., captcha) to distinguish legitimate human requests
+ Limit rate of some types of interactions
+ good general system security practices
+ use __mirrored__ and __replicated__ servers when high-performance and reliability required
### responding to Attacks
+ ideally have network monitors and IDS
    + to detect and notify abnormal traffic patterns
+ identify type of attack
    + capture and analyze packets 
    + identify and correct system/application bug
+ have ISP trace packet flow back to source
    + may be difficult and time consuming (if spoofed IP)
    + necessary if legal action desired
+ need good incident response plan
    + with contacts for ISP (division of responsibilities)
    + details of response process
+ implement contingency plan (IRP, BCP, DRP)
+ update incident response plan