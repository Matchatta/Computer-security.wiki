# Identification and Authentication
## Physical Identity
+ People are unique, non-duplicable individuals
+ How well can we identify someone in real life
+ Identification is never perfect
## Digital Identity
+ __A digital identity__ is information on an entity used by computer systems to represent an external agent
+ An agent
    + Person
    + Organization
    + Computer
    + Application
    + Device
+ ISO/IEC 24760-1 defines identity as __“a set of attributes related to an entity”__
+ We use the term "digital identity" to describe the personal/individual presents across all the digital spaces that he/she is represented in
### One person can has many digital identities
![di](di1.jpg)
![di](di2.jpg)
![di](di3.jpg)
### Limitation 
+ In the real world
    + Identity need not be human
    + Limited by authentication factors
+ Authentication inherently more difficult on the Internet
+ Digital identity management is a big issue
#### Digital Identity Authentication
![di](di4.jpg)
### Risk of Using Digital Identity
#### Risk
+ Identity theft
+ Impersonation
+ Bank fraud (i.e. unauthorized transfers of money, through mobile banking, ATM and POS)
+ Credit card fraud (i.e. unauthorized withdrawals on Internet, from ATM and POS)
+ Mail identity theft
+ Fraud to the State (i.e. to take advantage of special benefits even if you don’t have the rights)
#### Consequence
+ Unauthorized withdrawal of money
+ Reputation damage for misappropriation of identity
+ Economic and reputation damage for the organization that manages the identity
+ Defamation
+ Attribution of responsibility
+ Loss of confidential information
+ Violation of electronic correspondence
+ Computer intrusion
+ Violation of privacy
---
## Identification, Authentication, Authorization
+ Simple summary of these three important concepts
    + Identification provides uniqueness
    + Authentication provides validity 
    + Authorization provides control
+ Identification is a point of assignment and association to a user entity within a system
+ Digital identification, such as a certificate or one-time session identifier is to identify system, network or application
### Identification
+ Is when someone identifies himself
    + Identification badge (Staff card, Student card) 
    + User ID/ Password
    + Account Number/PIN
    + MAC Address
    + IP Address
    + Email Address
    + Radio Frequency Identification (RFID)
+ Three essential security characteristics regarding identities:
    + uniqueness
    + uniqueness
    + secure issuance
### User Authentication
+ Fundamental security building block
    + Basis of access control
    + User accountability
+ The process of __verifying an identity__ claimed by or for a system entity
+ Authentication has two steps
    + __identification__-specify a claimed identifier (username)
    + __verification__ –validate bind entity (person) and the claimed identifier (password)
#### Means of User Authentication
+ They are based on something that a user :
    + _knows_-e.g. password, PIN
    + _possesses_-e.g. key, token, smartcard
    + _is(static biometrics)_ -e.g. fingerprint, retina
    + _does(dynamic biometrics)_ -e.g. voice, handwriting
+ They can be used alone or combined with others
+  Each way has its own strength and weakness
+ __Have a variety of problems__
    + false positive
    + false negative
    + cost
    + acceptance
    + convenience
#### Multi-factor Authentication
+ Two-factor authenication provide by Google
    + when user login to the google acount in the new device they might need to verify by password in sms that send to the mobile phonr
+ Two-factor authenication in gitnub
---
## Password-Based  Authentication
+ Based on what user know and remember
+ It is widely used
    + A user provides name/login and password
    + The system compares password with the saved one for specified login
+ Authenticate the ID of user logging
    + user is __authorized__ to access system
    + determines the user’s __privileges__
        +  For example: ICT’s mycourse website
### password Attacks
+ Online: guess password
    1. specific account attack 
        + Guess pwd targeting at some specific accounts
        + __Counter measure__: account lockout mechanism
    2. popular password attack
        + Guess popular pwd against wide range of ID’s
        + __Counter measure :__ policy not allow to use simple pwd, scanning IP address of authentication request
    3. password guessing against a single user
        + Try to gain knowledge about a user, system pwd-policy and guess the pwd
        + __Counter measure :__ training, pwd-policy, difficult to guess pwd
+ Offline
    1. gain access to pwd-file, compare pwd-hashes with commonly used pwd-hashes
        + Bruteforce attack
        + dictionary attack
        + __Counter measure:__ 
            + prevent unauthorized access to pwd-file
            +  intrusion detection
            + rapid re-issuance of pwds
### Techniques to gain password
1. Shoulder surfing 
    + Observe others when they type password
    + __Counter measure:__ training, combine with other authentication mechanism
2. exploiting user mistakes
    + Writing pwd, share pwd, social engineering
    + __Counter measure:__ training, intrusion detection, combine with other authentication mechanism
3. exploiting usage of shared passwords
    + Share pwd among different network devices
    + __Counter measure:__ policy not allow share pwds
4. electronic monitoring
    + Eavesdropping for pwds communicated across network, e.g., in remote login
    + __Counter measure :__ secure pwd communication, secure protocol
### UNIX Password Scheme
#### Purpose of salt
1. Prevent __duplicated password__ having the same hash code
2.  Increase difficulty of offline dictionary attack
3. Nearly impossible to find out whether a person use the same password on systems
![salt](salt.jpg)
#### UNIX Implementation
+ Original scheme
    + An 8-character password is converted into a 56-bit key using 7-bit ASCII
    + 12-bit salt used to modify DES encryption into a one-way hash function
    + 64-bit of 0 is repeatedly encrypted 25 times
    + 64-bit output translated to 11 character sequences
+ __Now, this method is regarded as woefully insecure__
    + Example:  a supercomputer can guess 50 million passwords in 80 minutes
    + Sometimes it is still used for compatibility
##### Improved Implementation
+ have other, stronger, hash/salt variants
+ many systems now use __MD5__
    + with 48-bit salt
    + password length is unlimited
    + is hashed with 1000 times inner loop
    + produces 128-bit hash value
+ penBSD uses __Blowfish__ block cipher based hash algorithm called __Bcrypt__
    + uses 128-bit salt to create 192-bithash value
##### Password Cracking of User-Chosen  Passwords 
+ Traditional approach
    + Rainbow table attacks
        + Pre-compute tables of hash values for all salts
        + A very big table of hash values
            + Example: Using 1.4 GB table, 99.9% of alphanumeric Windows passwords can be cracked in 13.8 sec
        + not feasible if larger salt values are used
+ Modern Approaches
    + Password-cracking techniques have improved
        + Processing capacity has increased dramatically
        + Use of sophisticated algorithms to generate potential pwds
    + Best way achieved by studying examples of real pwds
        + __Study the structure of leaked pwds__ using large datasets for training
        + E.g. guesses are ordered according to their likelihood based on frequency of characters, digits and symbols, substrings
##### Password File Access Control
+ Block offline guessing attacks by denying access to encrypted passwords
    + make available only to privileged users
    + often using a separate shadow password file (/etc/shadow)
+ Still have vulnerabilities
    + exploit OS bug
    + accident with permissions making password file readable
    + users use the same password on other systems
    + access from unprotected backup media
    + sniff passwords in unprotected network traffic
#### Password Selection Strategies
+ Trade-off between guessable and random passwords
+ The goal is to eliminate guessable passwords
+ But,it is still easy for users to remember
+ Approaches
    + user education –be told the importance + guideline
    + computer-generated passwords–generate pronounceable syllable password
    + reactive password checking–system periodically runs to check for guessable passwords
    + proactive password checking–allow users to select password, but the system will check and reject if it is not allowable
![google](google.jpg)
__How fast we can crack password__
![time](time.jpg)
#### Good password
+ Rule enforcement + user advice, e.g.
    + 10+ chars, one each of upper/lower/numeric/punctuation
    + But it may not suffice
+ password checker
    + run to create large dictionary of possible bad passwords
    + when a user selects pwd, the system check against this
    + problem with __time__ and __space__ issues
+ Bloom Filter
    + use to build a table based on dictionary using hashes
    + check desired password against this table
---
## Token-Based Authentication
Based on __what a user owns__
+ __Embossed Card__ : raised char. only on front, old credit card
+ __Magnetic Stripe Card__ : magnetic bar on back, bank card
+ __Smart Card__ : electronic memory and processor inside
+ __USB Token__ : similar ship as smart card inside
### Magnetic card
+ only stor data
+ magnetic stripe card, e.g. bank card
+ electronic memory card
+ used alone for physical access e.g. hotel room
+ with password/PIN for computer use: ATM
+ drawbacks of memory cards include:
    + need special reader
    + loss of token issues
    + user dissatisfaction–__inconvenient for computer access__
### Smart Cards
+ credit-card like 
+ has own processor, memory, I/O ports
    + wired or wireless access by reader
    + may have crypto co-processor
    + ROM, EEPROM, RAM memory
        + ROM (Read-Only Memory) stores permanent data e.g. card number, cardholder’s name
        + EEPROM (Electrically erasable programmable ROM) holds application data and programs, and some data that may vary
        + RAM (Random Access Memory) holds temporary data generated when executing application
+ execute protocol to authenticate with reader/computer
![credit](credit.jpg)
![credit](credit2.jpg)
---
## Biometric Authentication 
+ Based on one unique physical characteristic
+ Static characteristics
    + Facial characteristics
    + Fingerprints
    + Hand geometry
    + Retina pattern
        + image of an individual’s retinal blood vessel pattern as a unique identifying
    + Iris structure
    ![iris](iris.jpg)
+ Dynamic characteristics
    + Signature
    + Voice
### Biometric Accuracy
![bio](bio.jpg)
+ never get identical templates
+ problems of false match / false non-match
![](bio_acc.jpg)
+ can plot characteristic curves
+ pick threshold balancing error rates
![acc](acc2.jpg)
---
## remote User Authenication
+ authentication over network is more complex
    + Due to eavesdropping and replay
+ generally use challenge-response
    + user sends identity
    + host responds with a random number, r
    + user computes _f(r,h(P))_ and sends back
    + host compares a value from the user with its own computed value, if it is matched, the user is authenticated
![crp](crp1.jpg)
![crp](crp2.jpg)
---
## Security Issues for User Authenication
+ Remote user authentication is subject to a variety of attacks
+ Principal attacks consist of:
    + client attacks
    + host attacks
    + eavesdropping
    + replay
    + Trojan horse
    + denial-of-service

| Attack | Authenticators | Example |Typical defenses |
|---|---|---|---|
|Client attack(masquerade asuser)| Password | Guessing, exhaustive search | Large entropy; limited attempts |
||Token|Exhaustive search|Large entropy; limited attempts, theft of object requires presence|
||Biometric|False match|Large entropy; limited attempts|
|Host attack|Password|Plaintext theft, dictionary/exhaustive search|Hashing; large entropy; protection of password database|
||Token|Passcode theft|Same as password; 1-time passcode|
||Biometric|Template theft|Capture device authentication; challenge response|
|Eavesdropping, theft, and copying(physical)|Password|"Shoulder surfing"|User diligence to keep secret; administrator diligence to quickly revoke compromised passwords; multifactor authentication|
||Token|Theft, counterfeiting hardware|Multifactor authentication; tamper resistant/evident token|
||Biometric|Copying (spoofing) biometric|Copy detection at capture device and capture device authentication|
|Replay|Password|Replay stolen password response|Challenge-response protocol|
||Token|Replay stolen passcode response|Challenge-response protocol; 1-time passcode|
||Biometric|Replay stolen biometric template response|Copy detection at capture device and capture device authentication via challenge-response protocol|
|Trojan Hourse|Password, Token, Biomatric|Installation of rogue client or capture device(to capture password, passcode, biometric)|Authentication of client or capture device within trusted security perimeter|
|Denial of Services (DoS) attack|Password, Token, Biomatric|Try to disableuser authentication by flooding authentication attemptsLockout by multiple failed authentications|Multifactor with token||
