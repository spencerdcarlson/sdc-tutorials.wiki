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

Key generation may take some time. After your keys are generated, you can see that the newly created keys are stored in your keyrings
#### List GnuPG keys in keyrings
    bob@host ~ $ gpg --list-keys # list keys in keyrings
    # /home/bob/.gnupg/pubring.gpg
    # ----------------------------
    # pub   2048R/D89AD723 2016-09-17 [expires: 2017-09-17]
    # uid                  "Bob Marley" <bob@gmail.com>
    # sub   2048R/C60639C2 2016-09-17 [expires: 2017-09-17]

#### list-keys' output
The first line is the path an encrypted file that holds the basic keyring information. Let's decrypt it and look inside

    bob@host ~ $ cp /home/bob/.gnupg/pubring.gpg ~/Desktop/pubring.gpg    # make a copy and move it to the Bob's Desktop
    bob@host ~/Desktop $ gpg pubring.gpg > pubring                        # decrypt pubring.gpg and save the output to a new file (pubring)
    bob@host ~/Desktop $ cat pubring                                      # print out the contents of the file
    # pub  2048R/D89AD723 2016-09-17 "Bob Marley" <bob@gmail.com>
    # sub  2048R/C60639C2 2016-09-17 [expires: 2017-09-17]

The files are basically the same `--list-keys` output is just in a more _reader friendly_ version. Lets look at the other contents of the `--list-keys` output. 

##### pub (master key pair)
`pub` is short hand for public, meaning that the information on this line is related to a public public/private key pair (only the public key in the pair is actually public, private keys are never shared). This _public_ key pair is also known as the _master key_. 

##### 2048R (bits & encryption)
`2048R` `2048` is the length of the key in bits (1s and 0s). This was the first question asked answered when generating keys. The `R` is the type of encryption algorithm which is short for `RSA`or Rivest Shamir and Adleman (The surnames of the men who created the algorithm). The encryption type was also part of the first question answered. 

##### keyid
`D89AD723` is the _keyid_. The keyid is a hexadecimal number that uniquely identifies a public/private key set. The true keyid is known as the key _fingerprint_ which is 160 bits (40 Hex values). The last 8 hex values of the fingerprint are shown as an alias to the _fingerprint_. The last 16 hex values is the keyid in "LONG" version. The fingerprint, keyid, and keyid LONG are all alias. 

##### create & expire dates
Lastly is the day the key was created followed by the key expiration date. 

##### uids
`uid` means that this line of the file describes a user associated to the public key on the line above it. `"Bob Marley"` is the user's name and `<bob@gmail.com>` is the users email. A _master key_ can have multiple users associated to it, this would result in multiple `uid` rows. 

##### sub (subkey pair)
`sub` is short for subkey and indicates that the contents on this line are related to a public/private subkey pair which is associated to the _master key_ above it. A _master key_ pair can also have multiple `sub` key pairs. The file format for a subkey row is the same as that for a public key:
    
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
 
#### Keyid details
    bob@host ~ $ gpg --list-keys --keyid-format LONG # lists the keys in LONG format
    bob@host ~ $ gpg --fingerprint bob               # Lists a user's 160 bit key fingerprint 

#### Create new user _alice_ 
    bob@host ~ $ sudo adduser alice
    # Adding user `alice' ...
    # Adding new group `alice' (1001) ...
    # Adding new user `alice' (1001) with group `alice' ...
    # Creating home directory `/home/alice' ...
    # Copying files from `/etc/skel' ...
    # Enter new UNIX password: mrsalice
    # Retype new UNIX password: mrsalice
    # passwd: password updated successfully
    # Changing the user information for alice
    # Enter the new value, or press ENTER for the default
    #	Full Name []: Alice
    #	Room Number []: 
    #	Work Phone []: 
    #	Home Phone []: 
    #	Other []: 
    # Is the information correct? [Y/n] y

#### Add alice to sudo group
    bob@host ~ $ sudo adduser alice sudo
    # [sudo] password for bob: mrbobman
    # Adding user `alice' to group `sudo' ...
    # Adding user alice to group sudo
    # Done.

#### Switch users to alice
    bob@host ~ $ su alice
    # Password: mrsalice

#### Navigate to alice's home directory
    alice@host /home/bob $ cd ~/

#### Verify that alice does not have any keys
    alice@host ~ $ gpg --list-keys
    # gpg: directory `/home/alice/.gnupg' created
    # gpg: new configuration file `/home/alice/.gnupg/gpg.conf' created
    # gpg: WARNING: options in `/home/alice/.gnupg/gpg.conf' are not yet active during this run
    # gpg: keyring `/home/alice/.gnupg/pubring.gpg' created
    # gpg: /home/alice/.gnupg/trustdb.gpg: trusted created

You can see that alice has no keys, when we try and list them, the keyring database gets created

### Generate keys for alice 
Flow the same steps we did for bob, but make up information for Alice

    alice@host ~ $ gpg --gen-key
    # ... see bob's questions and answers
    # Real name: "Alice Liddell"
    # Email address: alice@gmail.com

#### list Alie's keys
    alice@host ~ $ gpg --list-keys
    # /home/alice/.gnupg/pubring.gpg
    # ------------------------------
    # pub   2048R/268E5500 2016-09-17 [expires: 2017-09-17]
    # uid                  "Alice Liddell" <alice@gmail.com>
    # sub   2048R/9C1C4C83 2016-09-17 [expires: 2017-09-17]

#### Make bob & alice friends by sharing and trusting each other's _public_ keys
    alice@host ~ $ exit                                              # switch back to bob
    bob@host ~ $ gpg --export -a "Bob Marley" > bob-marley.key       # export your key in ASCII format to a file
    # Note: you can use bob's first name, email, 8 Hex keyid, or 16 Hex keyid to specify a user 
    # bob@host ~ $ gpg --export -a bob > bob-marley.key              # first name example
    # bob@host ~ $ gpg --export -a bob@gmail.com > bob-marley.key    # email example   
    # bob@host ~ $ gpg --export -a D89AD723 > bob-marley.key         # 8 Hex example
    # bob@host ~ $ gpg --export -a C7D8DB93D89AD723 > bob-marley.key # 16 Hex example
    bob@host ~ $ sudo cp bob-marley.key /home/alice/                 # copy Bob's public key to Alice's home directory
    bob@host ~ $ su alice                                            # switch users to alice
    # Password: mrsalice
    alice@host /home/bob $ cd ~/                                     # navigate to alice's home directory
    alice@host ~ $ gpg --import bob-marley.key                       # import Bob's public key into Alice's keyring
    # gpg: key D89AD723: public key ""Bob Marley" <bob@gmail.com>" imported
    # gpg: Total number processed: 1
    # gpg:               imported: 1  (RSA: 1)

#### Bob's key is in Alice's keyring
    alice@host ~ $ gpg --list-keys
    # /home/alice/.gnupg/pubring.gpg
    # ------------------------------
    # pub   2048R/268E5500 2016-09-17 [expires: 2017-09-17]
    # uid                  "Alice Liddell" <alice@gmail.com>
    # sub   2048R/9C1C4C83 2016-09-17 [expires: 2017-09-17]
    
    # pub   2048R/D89AD723 2016-09-17 [expires: 2017-09-17]
    # uid                  "Bob Marley" <bob@gmail.com>
    # sub   2048R/C60639C2 2016-09-17 [expires: 2017-09-17]

#### Tell Alice to trust Bob's key
    alice@host ~ $ gpg --edit-key "Bob Marley"
    gpg> trust
    # Please decide how far you trust this user to correctly verify other users' keys
    # (by looking at passports, checking fingerprints from different sources, etc.)
    
    #  1 = I don't know or won't say
    #  2 = I do NOT trust
    #  3 = I trust marginally
    #  4 = I trust fully
    #  5 = I trust ultimately
    #  m = back to the main menu

    Your decision? 5
    ## verify that the trust level is edited
    gpg> quit

#### Export Alice's public key (ASCII) and share it with Bob
    alice@host ~ $ gpg --export -a alice > alice-liddell.key  # export Alice's public key to a file
    alice@host ~ $ sudo cp alice-liddell.key /home/bob/       # copy Alice's public key to Bob's home directory
    # [sudo] password for alice: mrsalice

#### Switch to Bob and import Alice's public key
    alice@host ~ $ exit
    bob@host ~ $ gpg --import alice-liddell.key 
    # gpg: key 268E5500: public key ""Alice Liddell" <alice@gmail.com>" imported
    # gpg: Total number processed: 1
    # gpg:               imported: 1  (RSA: 1)

#### Tell Bob to turst Alice
    bob@host ~ $ gpg --edit-key alice
    gpg> trust
    # ...
    Your decision? 5 
    gpg> quit

#### Bob & Alice can now recieve encrypted messages from one another
let's send Alice a message from bob that is encrypted and signed by Bob

    bob@host ~ $ echo "Hello Alice. Have you ever been down a rabbit hole?" > msg.txt # create text file
    bob@host ~ $ gpg -esr alice msg.txt                                               # encrypt, sign, designate a recipient
    # You need a passphrase to unlock the secret key for
    # user: ""Bob Marley" <bob@gmail.com>"
    # 2048-bit RSA key, ID D89AD723, created 2016-09-17

If you didn't edit the trust attribute of Alice's key, then you would get a warning.

You are prompted for Bob's password becuase the msg.txt file is going to be encrypted with Bob's priavte key. Priavte keys must be protected, thefore a password is required even to use them for encryption. Never share your private key with anyone. -- Ever

msg.txt.gpg has a different size than the msg.txt file. msg.txt.gpg is encrypted and signed by Bob. 
    
    bob@host ~ $ ls -ltr
    # total 48
    # drwxr-xr-x 2 bob  bob  4096 Sep 16 19:00 Videos
    # ...
    # -rw-r--r-- 1 bob  bob  1710 Sep 16 23:47 bob-marley.key
    # -rw-r--r-- 1 root root 1718 Sep 17 00:42 alice-liddell.key
    # -rw-r--r-- 1 bob  bob    52 Sep 17 01:10 msg.txt
    # -rw-r--r-- 1 bob  bob   697 Sep 17 01:11 msg.txt.gpg

#### Send the message to alice
    bob@host ~ $ sudo cp msg.txt.gpg /home/alice    # copy msg.txt.gpg file to alice's home directory
    # [sudo] password for bob: mrbobman
    bob@host ~ $ su alice                           # Switch to Alice and decrypt the message
    # Password: mrsalice
    alice@host /home/bob $ cd ~/                    # switch to Alice's home directory

#### Read the encrypted message
    alice@host ~ $ less msg.txt.gpg 
    # "msg.txt.gpg" may be a binary file.  See it anyway? y
    # ... garbage
    alice@host ~ $ gpg msg.txt.gpg # decrypt the message, verify that it came form bob, and prove that I am Alice, which allows me to decrypt it.
    # You need a passphrase to unlock the secret key for
    # user: ""Alice Liddell" <alice@gmail.com>"
    # 2048-bit RSA key, ID 9C1C4C83, created 2016-09-17 (main key ID 268E5500)
    # Enter passphrase: mrsalice
    # msg.txt file is created
    alice@host ~ $ cat msg.txt    # Read the file
    # Hello Alice. Have you ever been down a rabbit hole?

#### Signing checksum files to verify untampered software
Another useful tool is to sign an unencrypted file to verify authorship. This is a common practice used when distributing software. 
1. create a checksum file
2. sign the checksum file
3. distribute both the software and the checksum file

If the checksum verification passes, then recipients know that your software has not been modified. If the checksum file is singed by you, then recipients know that it is the correct checksum file for the distributed software.

    alice@host ~ $ echo "This file was created by Alice Liddell" > alice-author.txt # create some software (a txt file) as Alice
    alice@host ~ $ tar -czvf alice-author.txt.tar.gz alice-author.txt               # pacakge your appliction into a compressed file 
    alice@host ~ $ shasum -a 256 alice-author.txt.tar.gz > SHA256SUM                # create a checksum digest of the previous file.
    alice@host ~ $ gpg --clearsign -a SHA256SUM                                     # sign, but do not encrypt the checksum file 
    # SHA256SUM.asc file is created. .asc is append for ASCII file
    alice@host ~ $ sudo cp ~/{alice-author.txt.tar.gz,SHA256SUM.asc} /home/bob/     # Send the software and checksum files to Bob
    # [sudo] password for alice: mrsalice
    alice@host ~ $ exit                                                             # switch back to Bob

#### Verify that the checksum is from Alice
    bob@host ~ $ gpg --verify SHA256SUM.asc 
    # gpg: Signature made Sat 17 Sep 2016 01:51:00 AM HST using RSA key ID 268E5500
    # gpg: Good signature from ""Alice Liddell" <alice@gmail.com>"

#### Verify the tar.gz file against the checksum file
    bob@host ~ $ shasum -c SHA256SUM.asc # Note, SHA256SUM.asc file and alice-author.txt.tar.gz files must be in the same directory to perform a checksum check
    # alice-author.txt.tar.gz: OK

You can safely ignore the waring

    # shasum: WARNING: 14 lines are improperly formatted 

This warning is because the signature that was added to the file.

We now know that alice created the checksum file and that and that lice-author.txt.tar.gz has not been altered by anyone after alice created the checksum digest file. it is safe to un zip the file and install

    bob@host ~ $ tar -xzvf alice-author.txt.tar.gz
    # alice-author.txt
    # read the file
    bob@host ~ $ cat alice-author.txt

## Glossary
* **GPG**
  * **keyrings:** a local database which stores GnuPG keys
  * **subkey:**   a public/private key associated to the master key pair. GnuPG uses the master for signing and the subkey for encryption. 
* Other

// TODO separate the content of this page into two pages. 1 - explaining GPG , 2 - pure tutorial of sending messages

*Extra Links*
* [Encryption and public keys](https://www.khanacademy.org/computing/computer-science/internet-intro/internet-works-intro/v/the-internet-encryption-and-public-keys) - Khan Academy video is a basic overview of how computers use encryption.
* [Anatomy of a GPG Key](https://davesteele.github.io/gpg/2014/09/20/anatomy-of-a-gpg-key/) by Dave Steele
* [OpenPGP Best Practices](https://riseup.net/en/security/message-security/openpgp/best-practices#openpgp-key-checks)
* [Creating the Perfect GPG Keypair](https://alexcabal.com/creating-the-perfect-gpg-keypair/)