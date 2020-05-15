# IDS/ IPS
## Intruders
+ significant issue hostile/unwanted trespass
    + range from being to malicious
+ user trepass
    + unauthorized logon, privilege abuse
+ software trespass
    + virus
    + worm
    + Trojan
    + botnet
### Classes
+ Broad classes
    + Cyber criminals-Financial motvated
    + Activists–social/political motivated
    + State-sponsored organizations –espionage/sabotage activities
    + Other –hackers with other motivation
+ Range of Skills(Hacker)
    + Apprentice : minimum
    + Journeyman : sufficient
    + Master : high
### Example of Intrusions
+ remote root compromise
+ web server defacement
+ cracking passwords
+ copying viewing sensitive data / databases
+ running a packet sniffer
+ distributing pirated software
+ using an unsecured modem to access internal network
+ impersonating a user to reset password
+ using an unattended workstation
### Intruder Behavior
+ Target acquisition and information gathering
+ Initial access, typically remote network vulnerability
+ Privilege escalation
+ System information gathering and exploit
+ Maintaining access, install backdoors or malware
+ Covering tracks, remove evidence of attack activity e.g. edit logs
### Security Intrusion
“A security event, or combination of multiple security events, that constitutes a security incident which an intruder gains, or attempts to gain, access to a system resources without having authorization to do so”
### Intrusion Detection
“A security service that monitors and analyzes system events for the purpose of providing real-timeor near real-time warning of attempts to access system resources in an unauthorized manner”
### Criminal Enterprise
+ organized groups of hackers are now a threat
    + corporation/government/loosely affiliated gangs
    + typically young
    + __common target on credit cards on e-commerce servers__
+ criminal hackers usually have specific targets
    + once penetrated, will act quickly and get out as soon as possible without traces
+ IDS / IPS can help but less effective
+ sensitive data needs strong protection __(encryption)__
### Insider Attacks
+ the most difficult to detect and prevent
+ employees have access & systems knowledge
+ Mostly motivated by revenge
    + when employment is fired
    + taking customer data when they moved to competitor
+ IDS / IPS may help but need more measures
    + least privilege, monitor logs, strong authentication, termination process to block access & mirror data
#### Behavior
1. create network accounts for themselves and their friends
2. access accounts and applications they wouldn't normally use for their daily jobs
3. e-mail former and prospective employers
4. conduct furtive (sneaking) instant-messaging chats
5. visit web sites that cater to disgruntled employees
6. perform large downloads and file copying
7. access the network during off hours
---
## IDS
Intrusion Detection Systems
+ is a system monitoring for suspicious traffics 
+ 3 Types:
    + Host-based IDS (HIDS): monitor single host activity
    + Network-based IDS (NIDS): monitor network traffic
    + Distributed or Hybrid IDS : HIDS + NIDS
+ logical componrnts of IDS:
    + sensors-collect data of events/activities
    + analyzers-determine if intrusion has occurred
    + user interface -manage / direct / view IDS
### Host-Based IDS (HIDS)
+ Specialized  software to monitor system activities to detect suspicious behavior
+ Goal is to detect __intrusions__, __log suspicious events__, and __send alerts__
![hids](hids.jpg)
### Network-Based IDS (NIDS)
+ monitor traffic at selected points on a network in (near) real time to detect intrusion patterns
+ may examine network, transport and/or application level protocol activities
![nids](nids.jpg)
+ has a number of sensors
    + Passive (monitors copy of trffic)
    + Inline (possibly as part of other net devices)
![nids](nids2.jpg)
![nids](nids3.jpg)
### HIDS VS NIDS
Based on data sources
+ HIDS
    + Data collected from individual hosts
    + Directly monitor the host data files and OS processes
    + Determine exactly which host resources are the targets of a particular attack
+ NIDS
    + Data collected is the traffic across the network
     + A set of traffic sensors within the network
     + Easily harder against attacks and hide from the attackers
### Requirement
+ run continually
+ be fault tolerant: recover from crashes
+ resist subversion: monitor itself and detect if modified by attacker
+ impose a minimal overhead on system
+ can be configured according to system security policies 
+ adapt to changes in systems and users
+ scale to monitor large numbers of systems
+ provide graceful degradation of service: less effect on IDS system when some components not working
+ allow dynamic reconfiguration without restart
### Loging
Logging is a fundamental tool for intrusion detection 
1. native audit records -provided by OS
    + always available but may not contain neccessary information or may not be in convenient form
2. detection-specific audit records -IDS specific
    + additional overhead but specific to IDS task
    + often log individual actions
    + may contain fields for: subject, action, object, exception-condition, resource-usage, time-stamp
---
## IDS techniques
+ Two approaches, often used in combination:
    + __signature detection__ –define a fixed pattern behavio
        + Set of rules or attack patterns
        + it is at application, transport, network layers
    + __anomaly detection__ -define normal/expected behavior
        + threshold detection: frequency of occurrence
        + profile based: detect changes in user behavior
        + of denial of service attacks, scanning, worms
+ Goal : high detection rate with low rate of false alarm
### Signature detection
+ __observe events on system and applying a set of rules to decide whether it is an intrusion__
+ Two approaches
    +  rule-based anomaly detection
        + analyze historical audit records to identify usage patterns and to generate automatically rules
        + then match with current behavio
    + rule-based penetration identification
        + rules identify known penetrations / weaknesses
        + often by analyzing attack scripts from the Internet
        + combine with rules from security experts
### anomaly Detection
+ threshold detection
    + checks excessive event occurrences over time
    + It is a crude and ineffective intruder detecto
    + must determine both thresholds and time intervals
+ Profiled based
    +  characterize the past behavior of users / groups and detect significant deviations
    + based on the analysis of audit records
        + __gather metrics:__ counter, gauge, interval timer, resource utilization
        + __analyze:__ mean and standard deviation, multivariate, Markov process, time series, operational model

![architecture](architecture.jpg)
#### IDS Types
![type](ids_type.jpg)
### SNORT / Suricata IDS
+ Snort has been the defacto IDS engine for years
+ It has an huge community of users
+ real-time packet capture and rule analysis
+ __passive (IDS) or inline (IPS)__
![snort](snort.jpg)
#### Rules
+ In a single line
+ ___Rules are created by known intrusion signatures.___
+ Usually place in ___snort.conf___ configuration file.
![snort](snort_rule.jpg)
##### Example
![snort](snort_example.jpg)

---
## Intrusion Prevention Systems  (IPS)
+ __inline IDS__ that can block traffic like a firewall
+ firewall can have inline IDS capabilities
+ using IDS algorithms
+ may be network or host based
### Host-Based
+ identifies attacks using both
    + __signature detection:__  malicious application packets
    + __anomaly detection:__ behavior patterns that indicate malware
+ can be tailored(improved) to the specific platform such as for web or database servers
+ can sandbox applets to monitor behavior
+ may give desktop file, registry, I/O protection
### Network-Based
+ __inline NIDS__ that can discard (drop) packets or terminate TCP connections
+ Use signature and anomaly detection
+ may provide flow data protection
    + monitoring full application flow content
+ can identify malicious packets using:
    + pattern matching
    + stateful matching
    + protocol anomaly
    + traffic anomaly
    + Statistical anomaly
### SNORT Inline
+ Snort Inline mode is a modified version of Snort
+ Snort Inline adds 3 more functions to enable Snort to function as __IPS__
    + Drop – to reject and log the results
    + Reject – to reject and log + return error messages
    + Sdrop – to reject but not log 
+ Include a __replace__ option to allow Snort user to _modify packet_ rather than drop which is useful for _honey pot_