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

### keyring list-keys output
The first line is the path an encrypted file that holds the basic keyring information. Let's decrypt it and look inside

    bob@host ~ $ cp /home/bob/.gnupg/pubring.gpg ~/Desktop/pubring.gpg    # make a copy and move it to the Bob's Desktop
    bob@host ~/Desktop $ gpg pubring.gpg > pubring                        # decrypt pubring.gpg and save the output to a new file (pubring)
    bob@host ~/Desktop $ cat purring                                      # print out the contents of the file
    # pub  2048R/D89AD723 2016-09-17 "Bob Marley" <bob@gmail.com>
    # sub  2048R/C60639C2 2016-09-17 [expires: 2017-09-17]

The files are basically the same `--list-keys` output is just in a more _reader friendly_ version. 

Lets look at the other contents of the `--list-keys` output. `pub` is short hand for public, meaning that the information on this line is related to a public public/private key pair (only the public key in the pair is actually public, private keys are never shared). This _public_ key pair is also known as the _master key_. `2048R` `2048` is the length of the key in bits (1s and 0s). Remember that was the first question answered when generating the keys. The `R` is the type of encryption algorithm which is short for `RSA`or Rivest Shamir and Adleman (The surnames of the men who created the algorithm). The encryption type was also part of the first question answered. `D89AD723` is the _keyid_. The keyid is a hexadecimal number that uniquely identifies a public/private key set. The true keyid is known as the key _fingerprint_ which is 160 bits (40 Hex values). The last 8 hex values of the fingerprint are shown as an alias to the _fingerprint_. The last 16 hex values is the keyid in "LONG" version. The fingerprint, keyid, and keyid LONG are all alias. Lastly is the day the key was created followed by the key expiration date. `uid` means that this line of the file describes a user associated to the public key on the line above it. `"Bob Marley"` is the user's name and `<bob@gmail.com>` is the users email. A _master key_ can have multiple users associated to it, this would result in multiple `uid` rows. `sub` is short for subkey and indicates that the contents on this line are related to a public/private subkey pair which is associated to the _master key_ above it. The file format for a subkey row is the same as that for a public key:
    
    [keytype]   [bits][encryption]/[keyid] [create date] [expiration date]
    uid                  [user name] [user email]
    # ... it is possible have multiple uid row entries associated to the same public key 
    [keytype]   [bits][encryption]/[keyid] [create date] [expiration date]
    # multiple public keys will be separated by a space

#### --list-keys output summary
* **/home/bob/.gnupg/pubring.gpg** - encrypted file with keyring information
* **pub**                          - public key
* **2048R**                        - key bit length (2048) and encryption type (RSA)
* **D89AD723**                     - public key keyid (8 Hex version)
* **2016-09-17**                   - key create date
* **[expires: 2017-09-17]**        - key expiration date
* **uid**                          - short for user id
* **"Bob Marley"**                 - userid 
* **\<bob@gmail.com\>**            - user email
* **sub**                          - subkey
* **C60639C2**                     - subkey keyid
 
### Keyid details
    bob@host ~ $ gpg --list-keys --keyid-format LONG # lists the keys in LONG format
    bob@host ~ $ gpg --fingerprint bob               # Lists a user's 160 bit key fingerprint 




## Glossary
* **GPG**
  * **keyrings:** a local database which stores GnuPG keys
  * **subkey:**   a public/private key associated to the master key pair. GnuPG uses the master for signing and the subkey for encryption. 
* Other

*Extra Links*
* [Encryption and public keys](https://www.khanacademy.org/computing/computer-science/internet-intro/internet-works-intro/v/the-internet-encryption-and-public-keys) - Khan Academy video is a basic overview of how computers use encryption.
* [Anatomy of a GPG Key](https://davesteele.github.io/gpg/2014/09/20/anatomy-of-a-gpg-key/) by Dave Steele
* [OpenPGP Best Practices](https://riseup.net/en/security/message-security/openpgp/best-practices#openpgp-key-checks)
* [Creating the Perfect GPG Keypair](https://alexcabal.com/creating-the-perfect-gpg-keypair/)