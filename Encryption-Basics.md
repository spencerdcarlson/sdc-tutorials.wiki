## Encryption
_"**Encryption** is the process of encoding messages or information in such a way that only authorized parties can read it"_ [[1](https://en.wikipedia.org/wiki/Encryption)]. A basic example of encryption is the *[Cesar Cipher](https://en.wikipedia.org/wiki/Caesar_cipher)* which uses an agreed upon number as a _key_ to lock and unlock a message. In the Cesar Cipher, each letter is encrypted by advancing _x_ positions along the alphabet while decryption can be performed by moving _x_ positions in reverse. 
Here is a simple example of the Cesar Cipher:
* Agreed upon numeric key: **5**
* Message: **Hello Love**
* Encryption: **Mjqqt Qtaj** ( H + 5 = M, e + 5 = t, etc )
* Decryption: **Hello Love** ( M - 5 = H, j - 5 = e, etc )

If both the sender and receiver know the _key_ each can encrypt and decrypt messages. The Ceaser Cipher is considered an unsafe encryption because of how easy it is to guess the _private key_. An intruder simply needs to try 26 variations and they could decipher the encrypted message. The Ceaser Cipher is also unsafe because the same _key_ is used for both encryption and decryption. If the _private key_ were exposed, the comunicating parties have to start over and agree upon a new _key_. This is not an efficient way to encrypt when you have to meet in person to agree on a _key_.

An **encryption algorithm** is the process used to encrypt a message. There are two main types of _encryption algorithms_ symmetric and  asymmetric. **Symmetric encryption** is one that uses the same _key_ for encryption and decryption. **Asymmetric encryption** is one that uses a set mathematically linked of keys commonly known as a _private key_ and a _public key_.

### Symmetric Encryption
//TODO show common types of symmetric encryption
### Asymmetric Encryption
//TODO show common types of asymmetric encryption

## Code
### GnuPG
The most famous tool for asymmetric encryption is **The GNU Privacy Guard (GPG)** which can be downloaded from [GnuPG's website](https://www.gnupg.org/download/index.html). Follow along as I demonstrate how `gpg` can be used for asymmetric encryption.

I am using [Linux Mint 18 "Sarah" 32-bit Cinnamon](https://www.linuxmint.com/download.php) which comes with `gpg` version 1.4.20 installed. To follow along in Mac OS X you need to download `gnupg`

#### Install GnuPG on Mac OS X with [Homebrew Package Manager](http://brew.sh)
    $ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)" # install home brew 
    $ brew install gnupg # install GnuPG
    $ gpg --version # check your gpg version
    # gpg (GnuPG) 1.4.20

I will users *Bob* and *Alice* for this demonstration.
#### Generate private and public keys
    bob@host ~ $ gpg --gen-key
    # Please select what kind of key you want:
    #   (1) RSA and RSA (default)
    #   (2) DSA and Elgamal
    #   (3) DSA (sign only)
    #   (4) RSA (sign only)
    # Your selection? 1

    # enter for default size (2048)
    # Key is valid for? (0) 1y
    # y to confirm
    # Real name: "Bob Marley"
    # Email address: bob@gmail.com
    # Comment: 
    # Change (N)ame, (C)omment, (E)mail or (O)kay/(Q)uit? o
    # Enter passphrase: mrbobman
    # Repeat passphrase: mrbobman
    # ...

Key generation may take some time. After your keys are generated, you can see that the newly created keys are stored in your **keyrings**
#### List GnuPG keys in keyrings
    bob@host ~ $ gpg --list-keys # list keys in keyrings
    # /home/bob/.gnupg/pubring.gpg
    # ----------------------------
    # pub   2048R/D89AD723 2016-09-17 [expires: 2017-09-17]
    # uid                  "Bob Marley" <bob@gmail.com>
    # sub   2048R/C60639C2 2016-09-17 [expires: 2017-09-17]

You can also display the full user id which is helpful when possible id collisions
    
    bob@host ~ $ gpg --list-keys --keyid-format LONG


## Glossary
* **GPG**
  * **keyrings:** a local database which stores GnuPG keys
* Other

*Extra Links*
* [Encryption and public keys](https://www.khanacademy.org/computing/computer-science/internet-intro/internet-works-intro/v/the-internet-encryption-and-public-keys) - Khan Academy video is a basic overview of how computers use encryption.