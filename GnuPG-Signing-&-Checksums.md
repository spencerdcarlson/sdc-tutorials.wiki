# Signing checksum files
GnuPG can be used to _sign_ files. Signing a file with GnuPG serves the same purpose of signing a legal document -- attaching your identity to a file. The definition or structure of digital signatures is defined and maintained by OpenPGP in [RFC4880 5.2.3](https://tools.ietf.org/html/rfc4880#page-24). Digital signatures use your private key to asymmetrically encrypt a hash which can then be decrypted by someone who has access to your public key. To sign a file, GnuPG generates a hash of the file's bites and the sender's private key. The recipient attempts to create the same hash using the sender's public key, if the two hashes are the same then the signature is accurate. 

 This is a common practice used when distributing software. 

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