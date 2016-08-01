# RETINUES – Really Tiny Udp Encryption Standard

A Proposal

By Frank Gerlach, EPAM Low Level Programming Department, Minsk High Tech Park.

mailto:Frank_Gerlach@epam.com

Version 1.1

****This document reflects the opinion of the author and not necessarily the official opinion of EPAM Systems. ****



# 1.	Problem Statement
Very Small Internet Of Things Devices cannot cope with encryption libraries such as tinydtls, which has already about 20000 lines of C code. There simply is not enough space in memory for this library.

OpenSSL has about 400 000 Lines of Code and riddled with security problems.

Still, confidentiality, integrity, authenticity and defence against replay attacks must be ensured for all communications between the IoT device and its communication partners.

The Objective for RETINUES is to consume about 2000 C Lines of Code, including AES.

The KISS (Keep It Simple And Stupid) Principle will also facilitate effective security audits and enable implementors to achieve "total correctness".

# 2.	General Solution
RETINUES will deliver the same security assurances as SSL/TLS and DTLS, but it will not have any support for asymmetric (RSA, DH, ECC..) cryptography. The problem of symmetric key exchange is left to the end user. The author of this standard considers this not being a major issue, as the concept of symmetric keys is well understood by the general population. IT Administrators can use techniques such as Traditional Paper Letters, Secure Manual Courier or GNUpg asymmetric cipher systems to facilitate symmetric key exchange.

2.1 Confidentiality is achieved using the CT=AES(key, plaintext) cipher, which needs about 1300 Lines Of Code. The key PSK will be pre-shared “out of band”.

2.2 Integrity is achieved using Secure CBC MAC (https://en.wikipedia.org/wiki/CBC-MAC).

This is done by the following scheme:

`AES_Mask(Key, Plaintext) ::= AES(Key,RandomCtr) AES(Key,XOR(Plaintext[0],Masking(0)) AES(Key,XOR(Plaintext[1],Masking(1)) … AES(Key,XOR(Plaintext[i],Masking(i))`

Masking is a defensive measure against the recognition of repetitive plaintext by an adversary.

Masking(i) ::= AES(Key,RandomCtr+i)

RandomCtr is a Cryptographically Secure Pseudo-Random Number

`Cryptogram ::= AES_Mask(PSK,authenticatedMessage)`

`authenticatedMessage ::= InitVector messageAndCTR AES-CBC-Checksum`

`AES-CBC-Checksum(i)::= AES(InitVector,XOR(messageAndCTR[i],AES-CBC-Checksum(i-1)))`

InitVector is a cryptographically strong pseudo-random number.

`AES-CBC-Checksum(-1)) ::= 0`

messageAndCTR[i] is the i-th AES-sized block of message and replay-defence counter.

`messageAndCTR ::= CTR Length MessagePayload`

CTR is a 40 bit counter, which is maintained in the persistent memory of the communications partner. The purpose is to defend against replay attacks. CTR must be increased by one on each successfully received message.
Length is a 16 bit counter, describing the number of valid octets in MessagePayload
MessagePayload is a sequence of Octets, to be used by higher level protocols. It is expanded by cryptographically strong random octets in order to pad messageAndCTR to the AES block length.

2.3 Replay Attacks are defeated by the receiver using the CTR. It must match the value of CTR in the persistent memory of the receiving computer. 

Exhaustion of CTR or failure to update CTR must result in the deletion of the Pre Shared Key. The user must then re-key both communication partners, which also results in a CTR-reset to 0.

Upon each successful reception of a message, CTR must be increased by 1.

2.4 Authentication of Messages is provided by recomputing and checking the AES-CBC-Checksum by the receiver.
 
# 3. Communications Protocol

The Protocol must achieve several purposes:

A)	Communicate CTR to the message sender

B)	Re-synchronize CTR in case of a lost packet

C)	Communicate wrong CTR value to message sender

RETINUES will not perform re-sending in case of lost packets. This function will be left to higher level protocols such as lwm2m.

Protocol Data Unit types:

3.1) `ReadCTR ::= 0x1` // the sender requests the receiver to send the current value of CTR

3.2) `CTRValue ::= 0x2 AES(PSK,CTR)` //response datagram with the encrypted 40 bit CTR, right-aligned in the AES ciphertext block.

This message must be automatically sent in case of the reception of a datagram with a wrong CTR value.

3.3) `Message ::= 0x3 Cryptogram //send a message`

# 4.	Example Conversations

In the following examples, we assume that both communications partners run the liblwm2m library as the higher level communications system.

4.1 Successful Message transmission of two messages from A to B

| Communications Partner A  | Direction           | Communications Partner B|
| --------------------------|--------------------:|------------------------:|
| ReadCTR	            | >>>>                |                         |
|                           | <<<<                |                CTRValue |
| Message-1                 | >>>>                |                         |
| Message-2                 | >>>>                |                         |

4.2 Loss of a Packet from A to B

| Communications Partner A  | Direction           | Communications Partner B|
| --------------------------|--------------------:|------------------------:|
| Message-1                 | >>>>                |                         |
| Message-1 is lost, liblwm2m initiates a retransmission|  |                |
| Message-1-2	            | >>>>                |                         |
|                           | <<<<                | Message-R (containing successful response from target liblwm2m)|
 

4.3 Loss of a Higher Level Response Packet


| Communications Partner A  | Direction           | Communications Partner B              |
| --------------------------|--------------------:|------------------------:|
| Message-1                 | >>>>                |                         |
|                           | <<<<                |Message-R1 (containing successful response for liblwm2m) |
|Message-R1 is lost, liblwm2m initiates a retransmission  |   |             |
| Message-1-2               | >>>>                |                         |
| Message-1-2               | <<<<                | CTRValue (because CTR was wrong)   |
| Message still looks lost to liblwm2m, another retransmission |>>>> | 
| Message-1-3               | >>>>                |                         |
|                           | <<<<                |Message-R2 from liblwm2m indicating that message has already been received.|
|liblwm2m realizes Message1 has been received |   |                         | 

# 5. About Lawful Intercept

There is an ongoing discussion about the need to provide Lawful Intercept capabilities to networked communication systems. In Amateur Radio, encrypted transmissions are completely outlawed.

This discussion has been led by politicians such as Clinton, Cameron and Putin, which implies that it is a worldwide concern. The Indian and other governments have demanded and received decryption of Blackberry messages.

In the opinion of the author it is completely wrong to covertly weaken cryptographic standards as the U.S. government has been doing repeatedly in the past (Crypto AG, Dual_EC_DRBG). Weakening of cryptography threatens economies in almost all developed nations, because they depend on confidential and secure electronic business transactions in most economic sectors. Many sectors, not just finance, require confidential communications and secure computer systems.

Rather, non-covert ways of disclosing keys to the governments with legitimate interest should be established. In the following some solutions to the problem are discussed:

## 5.1 Out Of Band Key Disclosure

In many cases it would be appropriate for private users to simply send their cipher keys to the national police agency in a postal letter. 

## 5.2 Key Disclosure By Public Key

In this case the national police agency would create a public key NP_PubKey and publish this key widely. Developers of encrypted communication software and devices will encipher the secret keys with NP_PubKey 

`SK_E = RSA( NP_PubKey, SymmetricSessionKey)`

and include SK_E into the data stream. This allows the national police agency to look into the data stream and detect any illegal activity. The data stream will still be protected against other governments and criminal actors.

In case source and destination of a communications link are in country A and B, the following would be added to data stream:

`SK_E_A = RSA( NP_PubKey[A], SymmetricSessionKey)`

`SK_E_B = RSA( NP_PubKey[B], SymmetricSessionKey)`

This allows the security forces of countries A and B to decrypt the communications and thwart potentially illegal and/or terrorist activity. Commercial secrets are still protected against more than 100 other governments and criminal actors who perform electronic reconnaissance.





