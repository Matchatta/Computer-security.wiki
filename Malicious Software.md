# Malicious Software (Malware)

"a program that is inserted into a system, usually __covertly__, wiht the intent of __compromising the confidentiality, integrity, or availability__ of the victim's data, application or OS or otherwise annoying or disrupting the victim."
+ Malware is equipped with 
    + __propagation__ mechanism to spread itself to other systems
    + __payload__ sactions performed such as system corruptions, theft of services/info, etc.
+ __Early malware__: single means of propagation with single payload
+ __Later evolved__: blended malware with multiple propagation mechanisms and multiple payloads
+ __Sophisticated threat__ to computer systems

---

## How malware are developed ?
+ __Attack kits__: Tools to develop malware
    + e.g., L0rdix, Zeus, MPack, Neosploit, BlackHole, NukesploitP4ck, Phoenix, Weylan-Yutani, etc.
    + They include a variety of propagation mechanisms and payload modules
+ __Attack sources__: individual attacker forms a group/organization to sell their services, more dangerous
    + politically motivated attackers, criminals, organized crime 

---
## Type
![type](type.jpg)
|Name|description|
|---|---|
|Advanced Persistent Threat (APT)|Cybercrime directed at business and political targets, using a wide variety of intrusion technologies and malware, applied persistently and effectively  to specific targets over an extended period, often attributed to stated-sponsored organizations|
|Adware|Advertising that is integrated into software. It can result in pop-up ads or redirection of a browser to a commercial site. |
|Attack kit|Set of tools for generating new malware automatically using a variety of supplied propagation and payload mechanisms|
|Auto-rooter|Hacker tools used to break into new machines remotely.|
|Backdoor (trapdoor)|Any mechanisms that bypasses a normal security check; it may allow unauthorized access to functionality in a program, or onto a compromised system.|
|Downloaders|Code that installs other items on a machine that is under attack. It is normally included in the malware code first inserted on to a compromised system to then import a larger malware package.|
|Drive-by-Download|An attack using code in a compromised web site that exploits a browser vulnerability to attack a client system when the site is viewed.|
|Exploits|Code specific to some vulnerabilities.|
|Flooders (DoS client)|Generate a large volume of data to attack comp. network, by carrying out some form of denial-of-service (DoS) attack.|
|Keyloggers|Captures keystrokes on a compromised system.|
|Macro Virus|Virus that uses macro or scripting code, typically embedded in a document, and triggered when the document is viewed or edited, to run and replicate itself into other such documents.|
|Mobile code|Software (e.g., script, macro, or other portable instruction) that can be shipped unchanged to a heterogeneous collection of platforms and execute with identical semantics.|
|Rootkit|Set of hacker tools used after attacker has broken into a computer system and gained root-level access.|
|Spammer|Used to send large volumes of unwanted e-mail.|
|Spyware|Collect information from a computer and transmits it to another system by monitoring keystrokes, screen data, network traffic; or by scanning files on the system for sensitive information.|
|Trojan horse|A program that appears to have a useful function, but also has a hidden and potentially malicious function that evades security mechanisms, sometimes by exploiting legitimate authorizations of a system entity that invokes the Trojan horse program.|
|Virus|ries to replicate itself into other executable machine or script code; when it succeeds the code is said to be infected. When the infected code is executed, the virus also executes.|
|Worm|A program that can run independently and can propagate itself onto other hosts on a network, usually by exploiting software vulnerabilities in the target system.|
|Zombie, bot|Program activated on an infected machine that is activated to launch attacks on other machines.|
|Logic bomb|Code inserted into malware by an intruder. A logic bomb lies dormant until a predefined condition is met; the code then triggers an unauthorized act.|

### Classification

![classification](calssification.jpg)

### Malicious Software

![macilious](macilious.jpg)

---
## APTs 
+ Well-resourced, persistent application of a wide variety of intrusion technologies and malware to selected targets (usually business or political)
+ Typically attributed to __state-sponsored__ organizationsand __criminal enterprises__
+ Differ from other types of attacks by their __careful target selection__ and __stealthy intrusion efforts__ over extended periods
+ __High profile attacks:__ Aurora, RSA, APT1, Stuxnet
### Characteristics
+ Advance
    + Used by attackers of a wide variety of intrusion technologies and malware including the development of custom malware
    + Individual components may not be technically advanced but are carefully selected to suit the chosen target
+ Persistent
    + Determined application of the attacks __over an extended period__  in order to maximize the chance of success
    + __Variety of attacks__ may be applied until the target is compromised
    + Threats
        + Threats to __selected targets__ as a result of the organized, capable, and well-funded attackers intent to compromise the __specifically chosen targets__
        + Active involvement of people in the process greatly raises the threat level from that due to __automated attacks tools__, and also the __likelihood of successful attacks__
+ Goals: Vary from theft of intellectual property/ infrastructure related data -physical disruption of infra.
+ Techniques used
    + Social engineering
    + Spear-phishing email
    + Drive-by-downloads from compromised websites likely to be visited by personnel in target organization
+ Intent 
    + To infect the target with malware with multiple propagation mechanisms and payloads
    + Once they have gained initial access to systems in the target organization a further range of attack tools are used to maintain and extend their access
---

## Backdoor
+ Any mechanisms that bypasses a normal security check
+ A __secret entry point__ to the program without usual security check
+ Or created for test, maintenance or audit but when finish programmer forgot to remove it 
+ may be used by programmer as __covert means__ of access or found accidentally by users
+ programmer should remove it from program after finishing development process
---
## Logic Bomb
+ one of oldest types of malicious software
+ code embedded in legitimate program
+ activated when specified conditions met e.g.
    + presence/absence of some file
    + particular date/time
    + particular user
    + particular series of keystrokes
+ when triggered typically damage system by
    + modify file or disks
    + delete file
    + delete disks
---
## Rootkits
+ set of programs installed for admin (root) to maintain covert access
+ Stealthy changes host’s standard function
+ may hide its existence
    + subverting report mechanisms on processes, files, registry entries etc.
+ Installed by user via Trojan or intruder
---
## Trojan Horse
+ Programs that appear to have one function but actually perform another. 
+ Modern Trojan Horse: resemble a program that the user wishes to run - usually superficially attractive
    + e.g. game, s/w upgrade, screensaver etc 
+ When run performs some additional tasks
    + allows attacker to indirectly gain access they do not have directly
+ Often used to propagate a virus/worm or install a backdoor
+ Or simply to destroy data
---
## Zombie or Bot
+ Program which secretly takes over another networked computer and then uses it to indirectly launch attacks
+ Often used to launch distributed denial of service (DDoS) attacks
+ exploits known flaws in network systems
---
## Viruses
+ Definition from RFC 1135: 
    + A virus is a piece of code that inserts itself into a host, including operating systems, to propagate. It cannot run independently. It requires that its host program be run to activate it.
+ On execution
    + Search for valid target files
        + Usually executable files
        + Often only infect uninfected files
    + Insert a copy into targeted files
        + When the target is executed, the virus starts running
+ Only spread when contaminated files are moved from machine to machine
+ specific to operating system and hardware
    + taking advantage of their details and weaknesses
+ a typical virus goes through phases of:
    + __Dormant__ – idle, waiting for activation
    + __Propagation__ - place a copy of itself into a program
    + __Triggering__ - activate to perform the function
    + __Execution__ - function is performed
### Virus type
![virus](virusType.jpg)
### Virus Structure
+ components
    + infection mechanism -enables replication
    + trigger -event that makes payload activate
    + payload -what it does, malicious or benign
+ can be prepended / postpended/ embedded 
+ __when infected program invoked, executes virus code then original program code__
+ can block initial infection (difficult)
+ or propagation (with access controls)
![virus](virusStucture.jpg)
### Compression virus (CV)
![virus](cv.jpg)
![virus](cv2.jpg)
### Classification
+ By target
    + __boot sector__ –infect boot record, spreads when system is booted
    + __file infector__ –infect executable files
    + __macro virus__ –infect files with macro code
    + __multipartite virus__ -infect multiple types of files
+ By concealment
    + __encrypted virus__ –create random key stored with virus, encrypt remainder of virus, new random key is selected for each infection
    + __polymorphic virus__ -mutates with every infection, same function but different bit patterns, one part remains the same
    + __metamorphic virus__ –also mutates but rewrites itself completely at each iteration, may change behavior, appearance

### Virus Infectables
+ __Executable files:__ .com, .exe, .bat
+ __Macros__
    + With macro languages the line between pure data files and executable files is blurring
    + An infected file might be attached to an E-mail
    + E-mail programs may use other programs (e.g., word) with macros to display incoming mail
+ __System sector viruses__
    + Infect control sectors on a disk
        + DOS boot sectors
        + Partition (MBR) sectors
    + System sector viruses spread easily via floppy disk infections
+ Companion viruses
    + Create a .com files for each .exe files
    + DOS runs COM files before EXE files 
    + Relatively easy to find and eliminate 
+ Cluster viruses
    + Change the DOS directory info so that directory entries point to the virus code instead of the real program
    + it will appear as if every program on the computer is infected, there is only one copy of the virus on the disk
---
### Macro Virus
+ became very common in mid-1990s since
    + platform independent
    + infect documents not programs
    + easily spread
+ exploit macro capability, MSOffice apps/ Adobe PDF’s
    + executable program embedded in office doc/PDF doc
    + often a form of Basic/Javascript
+ more recent releases include protection
+ recognized by many anti-virus programs
---
### Email viruses
+ more recent development
+ Melisa
    + exploits MS Word macro in attached doc
    + if attachment opened, macro activates
    + sends email to all on users address list
    + and does local damage
+ then saw versions triggered reading email
+ hence much faster propagation
---
### Virus detection/ Evasion
#### Detection 
+ Look for changes in size
+ Check time stamp on file
+ Look for bad behavior
    + False alarm prone
+ Look for patterns (byte streams) in virus code that are unique
+ Look for changes in file checksum
#### Evasion
+ Compression of virus and target code
+ Modify time stamp to original
+ Do bad thing insidiously
+ Change patterns –polymorphism
+ Rearrange data in the file
+ Disable anti-virus programs
---
### More on Virus Detection
+ Scanning
    + Depend on prior knowledge of a virus  
    + Check programs before execution
    + Need to be regularly updated
+ Integrity Checking 
    + Read entire disk and record integrity data that acts as a signature for the files and system sectors 
    + Use cryptographic computation technique instead of simple checksum
+ Interception 
    + Monitoring for system-level routines that perform destructive acts
    + Good for detecting logic bomb and Trojan horse
    + Cannot depend entirely upon behavior monitors as they are easily bypassed. 
+ Combination of all three techniques can detect most viruses
---
### Virus recovery
+ Unreveal the virus from the infected file to leave the original behind
+ Remove the redirection to the virus code
+ Recover the file from backup
+ Delete the files and move on with life
---
### First Wild Viruses Apple I/II/III: 1981
+ Three viruses for the Apple machines emerged in 1981
    + Boot sector viruses
+ Floppies of that time had the disk operating system (DOS) on them by default
    + Wrote it without malice
### First PC Virus: Pakistani Brain Virus (1986)
+ Written by Pakistani brothers to protect their copyright
    + Claim: infect only machines that had an unlicensed copy of their software
    + Boot sector
    + Printed
        + “Welcome to the Dungeon (c) 1986 Basit* Amjad(pvt) Ltd. BRAIN COMPUTER SERVICES 730 NIZAB BLOCK ALLAMA IQBAL TOWN LAHORE-PAKISTAN PHONE :430791,443248,280530. Beware of this VIRUS.... Contact us for vaccination ............. !!" 
### Destructive Virus: Chernobyl (1998)
+ Designed to inflict harm
    + Flash BIOS: would cause permanent hardware damage to vulnerable motherboards
    + Also overwrote first 2K sectors of each disk
        + Typically resulted in a loss of data and made it unbootable
+ Previously believed that being benign was necessary for virus longevity
    + Chernobyl provided evidence to the contrary
---
## Worms
+ Autonomous, active code that can replicate to remote hosts without any triggering
    + Replicating but not infecting program
+ Because they propagate autonomously, they can __spread much more quickly than viruses!__
+ Speed and general lack of user interaction make them the most __significant threats__

![worm](worm.jpg)

+ __replicating program that propagates over net__
+ Means to access remote systems
    + using email or instant messenger
    + file sharing; e.g., on USB drive then executes using autorun
    + remote execution capability to execute
    + remote file access or transfer capability to propagate
    + remote login capability to propagate
+ Has phases like a virus
    + dormant
    + propagation
        + propagation phase: __searches for other systems, connects to it, copies self to it and runs__
    + triggering
    + execution
    + may disguise itself as a system process
    + The 1 st known worm implemented by Xerox Palo Alto labs in 1980’s
        + Create 5 worms to perform helpful tasks around the network
        + 1 malfunction and made system crashed
### Target discovery
+ Looking for targets of propagation is done by the process called __scanning__ or __fingerprinting__
    + __Random__ –select randomly
    + __Hit-list__ -select from list of vulnerable machines
    + __Topological__ –use info. contained on infected victim
    + __Local subnet__ –if infection _behind firewall_, worm will look for further infection in local subnet
#### Port Scanning
+ Sequential: working through an address block
+ Random
#### Target Lists
+ Externally generated through Meta servers
+ Internal target list
+ Passive worms
#### External Target Lists: MetaserverWorms
+ __Many systems use a "metaserver", a server for information about other servers__
    + Games:  Use as a matchmaker for local servers
    + Google: Query googleto find web 
    + Windows Active Directory: Maintains the "Network Neighborhood“
+ __Worm can leverage these services__
    + Construct a query to find new targets
    + Each new victim also constructs queries
        + Creates a divide-and-conquer infection strategy
    + Original strategy, not yet seen
#### Internal Target Lists:Topological Information
+ Look for local information to find new targets
    + URLs on disk and in caches
    + Mail addresses
    + .ssh/known_hosts
+ Ubiquitous in mail worms
    + More recent mail worms are more aggressive at finding new addresses
+ Basis of the Morris worm
    + Address space was too sparse for scanning to work
### How fast can it propagate
![fast](fast.jpg)
---
### Morris Worm
+ one of best known worms
+ released by Robert Morris in 1988
+ various attacks on UNIX systems
    + __cracking password file to use login/password to logon to other systems__
    + exploiting a bug in the __finger protocol__
    + exploiting a bug in sendmail
+ if succeeded, have remote shell access
    + sent bootstrap program to copy worm over
---
### Passive Worms 
+ Wait for information about other targets
    + CRclean, an anti-CodeRed II worm
        + Wait for Code Red, respond with counterattack
    + Nimda: Infect vulnerable IE versions with Trojan web-page
+ Speed is highly variable
    + Depends on normal communication traffic
+ Very high stealth
    + Have to detect the act of infection, not target selection
---
### Major Worm Attacks
+ Code Red
    + July 2001 exploiting MS IIS bug
    + probes random IP address, does DDoS attack
    + consumes significant net capacity when active
+ Code Red II variant includes backdoor
+ SQL Slammer
    + early 2003, attacks MS SQL Server
    + compact and very rapid spread
+ Mydoom
    + mass-mailing e-mail worm that appeared in 2004
    + installed remote access __backdoor__ in infected systems
---
### Major Worm
![worm](major_worm.jpg)
---
### Slammer SQL Worm
![slammer](slammer.jpg)
#### How fast is it?
+ Infected ~75,000 machines in 10 minutes
+ Full scanning rate in ~3 minutes
    + '>55 Million IPs/s
+ Initial doubling rate was about every 8.5 seconds

![slammer](slammerSpeed.jpg)
---
### Recent worm
+ WannaCry is a ransomware cryptoworm
    + Target Windows OS
    + Propagate through EternalBlue, an exploit developed by US National Security Agency (NSA)
    + encrypt data and demand ransom payments in the Bitcoin cryptocurrency
    + Later has variant of WannaCry
---
# Worm Technology
+ Multiplatform
+ multi-exploit: __penetrate in a variety of ways__
+ ultrafast spreading: __by scanning to get addresses of vulnerable machines__
+ Polymorphic
+ Metamorphic
+ transport vehicles: __exploit fast available communication as vehicles__
+ zero-day exploit: __attack before availability of control, unknown vulnerabilities__
---
### Mobile Worms
+ __Mobile code__ –programs that can be shipped to other systems and execute
+ __Mobile phone worms__ -worms that infect smart phone via wireless connections or MMS
+ __Client-side vulnerabilities__ and __driven by download__ -exploits vulnerabilities of user application, e.g., use browser bug to download and install malware without user‘s knowledge
---
## System Corruption
+ __Data destruction__ –delete, destroy, transform sometimes demand payment __(Ransomware)__
+ __Real-world damage__ –to cause damage to physical devices
+ __Logic bomb (Time bomb)__
    + built-in with timing
    + will activate when conditions satisfied eg.,
        + __Columbus Day__ will strike in October
        + __Jerusalem D, SYS-B__: will format HD on Fri 13 after 1990
        + __CIH__ will destroy FAT every year on 26 April
---
## Attack Agents: Bots, Zombies, Drone
+ program taking over other computers
+ Waiting for signal to launch hard to trace attacks
+ if coordinated form a __Botnet__
+ characteristics
    + remote control facility via IRC/HTTP etc
    + spreading mechanism
        + attack software, vulnerability, scanning strategy
---
## Information Theft
+ __Keyloggers__-capture keystrokes to retrieve sensitive info.
+ __Spyware__-monitor activity on a system
+ __Phishing__–malicious system impersonating
+ __Spear-phishing__–e-mail claiming to be from a trusted source
+ __Reconnaissance and espionage__–information gathering, preparation for later attack
---
# Countermeasures
+  __Prevention__ is
ideal solution but difficult
    + Ensure all systems are as __current__ as possible
    + Set appropriate __access control__ on the applications and data stored
    + User __awareness__ and __education__
+ realistically need
    + detection
    + idebtification
    + removal
+ if detect but can’t identify or remove, must discard and replace infected program

## Effective Malware Countermeasures
+ Generality-can handle wide variety of attacks
+ Timeliness -response quickly
+ Resiliency -should be resistant to many evasion techniques employed
+ Minimal DoScost –min. reduction of service
+ Transparency –not require modification of existing system
+ Global and local coverage-can handle both inside and outside attacks

## Anti-Virus Evolution
+ virus & antivirus technologies have both evolved
+ early viruses simple code, easily removed
+ as become more complex, so must the countermeasures
+ generations
    + first–signature/simple scanners
    + second–heuristics scanners, (encryption, checksum)
    + third -identify actions, malicious activity
    + fourth -combination packages
## Generic Decryption (GD)
+ A method dealing with encryption viruses
+ GD enable anti-virus program easily detect virus
+ runs executable files through GD scanner
    + CPU emulator __to interpret instructions__
    + virus scanner __to check known virus signatures__ 
    + emulation control module __to manage process__
+ lets virus decrypt itself in interpreter
+ periodically scan for virus signatures
+ issue is how long to interpret and scan
    + tradeoff chance of detection vs. time delay
## Digital Immune System
![dis](dis.jpg)
## Behavior-Blocking Software
![bbs](bbs.jpg)
## Perimeter Scanning
+ Anti-virus software typically included in  e-mail and Web proxy services running on an organization’s firewall and IDS
+ May also be included in the traffic analysis component of an IDS
+ May include intrusion prevention measures, blocking the flow of any suspicious traffic
+ Approach is limited to scanning malware
+ types of monitoring software
    + Ingress monitors
        + Located at the border between the enterprise network and the Internet 
        + One technique is to look for incoming traffic to unused local IP addresses
    + Egress monitors
        + Located at the egress point of individual LANs as well as at the border between the enterprise network and the Internet 
        + Monitors outgoing traffic for signs of scanning or other suspicious behavior
## Worm Countermeasures
+ overlaps with anti-virus techniques
+ once worm on system A/V can detect
+ worms also cause significant net activity
+ worm defense approaches include:
    + __threshold random walk (TRW) scan detection__
        + Random pick destinations to detect if a host is a scanner
    + __rate limiting and rate halting__
        + Limit sending rate of scan-like traffic at infected host
### Proactive Worm Containment
![pwc](pwc.jpg)
---
# Security Communities and Events in Thailand 
+ Communities
    + 2006 Thailand (facebook)
    + OWASP Thailand Chapter (facebook)
    + Sec-Girl (facebook)
+ Events
    + CDIC conference
    + 2006 Thailand
    + OWASP Thailand
    + Sec-Girl
    + MiSSConf
    + JCSec: Joint Conference on *Security
    + IoT Security Forum