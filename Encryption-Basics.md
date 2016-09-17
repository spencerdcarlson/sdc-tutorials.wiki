_"**Encryption** is the process of encoding messages or information in such a way that only authorized parties can read it"_ [[1](https://en.wikipedia.org/wiki/Encryption)]. A basic example of encryption is the *[Cesar Cipher](https://en.wikipedia.org/wiki/Caesar_cipher)* which uses an agreed upon number as a _key_ to lock and unlock a message. In the Cesar Cipher, each letter is encrypted by advancing _x_ positions along the alphabet while decryption can be performed by moving _x_ positions in reverse. 
Here is a simple example of the Cesar Cipher:
* Agreed upon numeric key: 5
* Message: Hello Love
* Encryption: Mjqqt Qtaj ( H + 5 = M, e + 5 = t, etc)
* Decryption: Hello Love ( M - 5 = H, j - 5 = e, etc)

If both the sender and receiver know the _key_ they are able to encrypt and decrypt the message. The Ceaser Cipher is considered an unsafe encryption because of how easy it is to guess the _private key_. One simply needs to try 26 variations and they could decipher the encrypted message, even if they were not the intended recipient. The Ceaser Cipher is also unsafe because the same _key_ is used to encrypt as well as decrypt, this means that if the _private key_ were exposed, the parties have to start over and agree upon a new _key_. This is not an efficient way to encrypt when you have to meet in person to agree on a _key_

Computers use encryption to perform daily tasks such as sending credit card information across the web. An *encryption algorithm* is the process used to encrypt a message. There are two main types of _encryption algorithms_ symmetric  asymmetric. *Symmetric encryption* is one that uses the same _key_ for encryption and decryption. *Asymmetric encryption* is one that uses a linked set of keys commonly known as a _private key_ and a _public key_.

## Asymmetric encryption

*Extra Links*
* [Encryption and public keys](https://www.khanacademy.org/computing/computer-science/internet-intro/internet-works-intro/v/the-internet-encryption-and-public-keys) - Khan Academy video is a basic overview of how computers use encryption.