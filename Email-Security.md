# Email Security
## Characteristics
+ E-mail is one of the most widely used and regarded network services 
+ A singl emessage can be sent to many parties
+ A single message can be sent to one o rmore distribution lists
+ There can be message forwarding loops due to distribution lists orevensomeone's.forward file
+ Duplicated copies can be sent to the same individual
+ Recipient or intermediate node may not be ready to receiv email
### Email Local and Remote Explosion
![email](email.jpg)
---
## Email protocols
+ Simple Mail Transfer Protocol (SMTP)
    + Text based commands for forwarding email between UA-MSA (mail submissiona gent) MSA-MTA, MTA-MTA, MTA-MDA (mail delivery agent)
+ Internet Message Access Protocol (IMAP)
    + Allows UA to access mail stored by MDA. 
    + Several clients can be connected to the same mailbox. 
    + Separate retrieval of MIME parts of a message (e.g. attachment) 
    + IMAP over SSL (IMAPS) 
+ Post Office Protocol (POP)
    + Another popular  mail retrieve protocol
    + Client connects, get email, deletes message on server
    + One client can connect at a time
    + POP3 over SSL(POP 3S)
---
## Email mechanisms
Stop and Firward: users are not always ready to recieve email
+ Message Transfer Agent (MTA): Node whereby mail is forward to another node
+ User Agent (UA- the email client)
: Node where mail is processed
---
## Email Security
+ Currently message contents are not secure, and may be inspected
    + in transit
    + by some privileged users on the destination system
+ Solution 
    + Can use secure communication: SSL/TLS between MTAs
    + IETF standard: RFC 8461 SMTP MTA Strict Transport Security (MTA-STS)
    + But does not provide end-to-end encryption like __PGP, S/MIME__
---
## Email Security Services
+ __Privacy__: No one should read message except recipient
+ __Authenication__: Recipient should know exactly who the sender is
+ __Integrity__: Recipient should be able to tell whether message was altered in transit 
+ __Nonrepudiation__: Recipient can prove that the sender really sent it 
+ __Proof of submission__: Verification to the sender that the mailer got it
+ __Proof of delivery__: Verification to sender that the recipient got it
+ __Message flow confidentiality__: Eavesdropper cannot determine the sender's ID 
+ __Anonimity__: Ability to send no recipient does not know sender 
+ __Containment__: Ability to keep secure messages from "leaking'. out of a region 
+ __Audit__: Logging of events having relevance to security 
+ __Accounting__: Maintain usage statistics (might charge for service) 
+ __Self destruct__: Message is destroyed on delivery 
+ __Message sequence integrity__: Sequence of messages have arrived in order, without loss 
### Email Security features
+ __Confidentiality__ : Protection from disclosure
+ __Authentication__ : Who is the sender of message
+ __Message integrity__ : Protection from modification 
+ __Non-repudiation of origin__ : Protection from denial by sende
---
## Pretty Good Privacy (PGP)
+ Widely used defactor secure email
+ Developed by Phil Zimmermann
    + Selected best available crypto algorithm as the building block
    + Integrated into a single program that is independent of operating platforms : Unix, Mac, Windows
    + Based on a small set of easy-to-use commands
    + Originally free (including source code), now have commercial versions available (done by agreement with a company such as Network Associates)
    + OpenPGP available supported by IETF
### Pretty Good Privacy (PGP) Operations
+ 5 services
    + Authentication
    + Confidentiality
    + Compression
    + E-mail compatibility
    + Segmentation

![pgp](pgp.jpg)
![pgp](pgp2.jpg)
![pgp](pgp3.jpg)

### PGP Operation –Authentication

1. A sender creates a message
2. SHA-1 used to generate 160-bit hash code of message
3. The hash code is encrypted with RSA using the sender's private key, and the result is attached to message
4. The receiver uses RSA with sender's public key to decrypt and recover hash code
5. The receiver generates a new hash code for message and compares with decrypted hash code, if matched, the message is accepted as authentic

![pgp](pgp4.jpg)

### PGP Operation – Confidentiality

1. A sender generates message and a random 128-bitnumber to be used as a session key for this message only
2. The message is encrypted, using 3DES/AES with the session key
3. Session key is encrypted using RSA with recipient's public key, and then attached to the message
4. Receiver uses RSA with its private key to decrypt and recover the session key
5. Session key is used to decrypt the message

### PGP Operation – Compression
By default, PGP compresses a message after signing but before encrypting
    
    Can store uncompressed message & signature for later verification because compression is non-deterministic
Use ZIP compression algorithm (another name is Lempel–Ziv–Markov algorithm)

### PGP Operation – Email Compatibility
+ When using PGP, we will have binary data to send (encrypted message)
+ However, email was designed only for text
+ Hence PGP must encode the raw binary data into printable ASCII characters
+ Idea: Use radix-64 algorithm
    + Map 3 bytes to 4 printable characters
    + Also append a CRC
+ PGP also segments a message if it is too big

![radix](radix.jpg)

![radix](radix2.jpg)

---
## Key Management
+ PGP makes use of 4 types of keys
    + One-time session symmetric keys
    + Public keys
    + Private keys
    + Passphrase-based symmetric keys( for private key ring)
+ Due to 3 requirements
    + Need a way to generate unpredictable session keys 
    + Allow a user to have multiple public key/private key pairs to change key pairs from time to time
    + Each PGP user must maintain a file of its own key pairs as well as a file of public keys of correspondents

### PGP One-time Session Keys
+ Need a session key for each message
    + for varying sizes: 56-bit DES, 168-bit Triple-DES
+ The key is generated using a pseudorandom number generator
+ Use random inputs taken from previous uses and from keystroke timing of user

### PGP Public & Private Key Pairs
+ Since many public/private keys may be in use, need to  identify which is actually used to encrypt session key in a message
    + We could send a full public-key with every message but it is inefficient
+ Rather use a __key identifier based on key__
    + it is the least significant 64-bits of the key
    + very likely to be unique
    + Assign key ID to each public key of a user
+ Also __require key ID in signatures__ because a sender may use one of his private keys and the recipient must know which public key to use to decrypt

### PGP Key Rings
+ Each PGP user has a pair of key rings
    + __A public-key ring contains__ all the public-keys of other PGP users known to this user, indexed by key ID or user ID
    + __A private-key ring__ contains the public/private key pairs for this user 
        + Indexed by key ID & encrypted keyed from a hashed pass phrase (selected by a user to encrypt private keys)

![ring](ring.jpg)
![encrypt](key_gen.jpg)
![recieve](mss_recep.jpg)

---
## PGP Key Management
+ No rigid key management scheme is set up
+ Rather than relying on certificate authorities
+ In PGP, every user is his/her own CA
    + can sign keys for users they know directly
+ Form  a “web of trust”
    + Trust keys have signed
    + can trust keys that others have signed if we have a chain of signatures to them
+ Provide a convenient means of
    + Using trust
    + Associating trust with public keys
    + Exploiting trust information
+ Key ring includes trust indicators
+ Users can revoke their keys

![trust](trust.jpg)

---
## RFC 822 for Internet Mail (SMTP)
+ It defines a format for text messages sent using e-mai
    + Message = Header + Body
    + Header
        + Date:
        + From:
        + Subject:
        + To:
        + Cc:
        + Message-ID: (unique id associated with each message)
    + Body separated from header by __a blank line__
+ Most messages are sent using SMTP which can’t transmit text data

![header](header.jpg)

---

## MIME (Multipurpose Internet Mail Extensions)
+ Extension of RFC822
+ SMTP for text, MIME for arbitrary data
+ MIME allows sending of non-ASCII data
+ MIME provided support for varying contents
    + text in character sets other than ASCII
    + non-text attachments
    + multi-part message bodies
    + header information in non-ASCII character sets
### Elements
+ Five new message header fields
    + MIME-version 
    + Content-Type
    + Content-Transfer-Encoding 
    + Content-ID 
    + Content-Description
+ Seven different types of content data
    + Text
    + multipart
    + message
    + image
    + video
    + audio
    + application
    + PDF
+ Define transfer encoding

![mime](mime.jpg)
![mime](mime_transfering.jpg)

---
## S/MIME (Secure MIME)

+ RSA Data SecuritydevelopedS/MIME
+ __Similar to PGP (can sign and encrypt messages)__
+ S/MIME adds new content types to include security services to MIME:
    + "application/pkcs7-mime” (pkcs= public key cryptography specification)
+ MIME entity plus some security-related data are processed by S/MIME to produce PKCS object
+ __PKCS object is treated as message content and wrapped in MIME__
    + __Signed data__: encoded message + signed digest
    + __Enveloped data__: encrypted content and associated keys
    + __Digested data__: clear text message + encoded signed digest
    + __Authenticated data__ : nesting of signed & encrypted entities
### Copntent types
![mime](mime_content.jpg)
### Cryptographic Algorithms
+ __hash functions__: SHA-1 & MD5
+ __digital signatures__: DSS & RSA
+ __session key encryption__: ElGamal& RSA
+ __message encryption__: Triple-DES, RC2/40 and others
+ message encryption: Triple-DES, RC2/40 and others

#### S/MIME Content Types: Signed Data
![mime](mime_sign.jpg)

+ Provide data integrity
+ Contain any type and zero or more signature values
    + can be used with __one or more signers__
+ Steps
    + For each signer, an MD is created from the content using a hash algorithm selected by the signer
    + Each MD is signed with the private key of the signer
    + ___Signed data = content, signature values, certificates, and algorithms___
#### S/MIME Content Types: Enveloped Data
![enveloped](enveloped.jpg)

+ Provide privacy for the message
+ Contain any type and zero or more encrypted keys and certificates
+ Steps
    + A pseudorandom session key is created for symmetric key algorithm
    + For each recipient, a copy of the session key is encrypted with the public key of each recipient
    + The content is encrypted using the defined algorithm and created session key
    + ___Enveloped data = encrypted contents, encrypted session keys, algorithm used, certificates___
        + All encoded using Radix-64
#### S/MIME Content Types: Digested data

![design](design_data.jpg)

+ Provide only integrity of the message
+ Normally used as the content for the enveloped-data
+ Steps
    + An MD is calculated from the content
    + __Digested data = MD, algorithm, and the content__

#### S/MIME Content Types: Authenticated Data

![auth](auth.jpg)

+ Provide authentication of data
+ Steps
    + Using a pseudorandom generator to generate a MAC key for each recipient
    + The MAC key is encrypted with the public key of the recipient
    + A MAC is created for the content
    + __Authenticated data object = content, MAC, algorithms, and other information__

___Example of S/MIME___

![mime](ex_mime.jpg)

---

## S/MIME Certificate Processing

+ S/MIME uses X.509 v3 certificates
+ Key management using a hybrid of a strict X.509 CA hierarchy & PGP’s web of trust
+ Each client has a list of trusted keys and with certificate revocation list
+ Must maintain cert needed to verify incoming signatures and to encrypt outgoing messages
+ Certificates must be signed by trusted CA’s (Verisign, US Post Offices)
+ User role
    + Key generation : for RSA key pair
    + Registration with a CA to receive X.509 certificates
    + Certificate Storage and Retrieval