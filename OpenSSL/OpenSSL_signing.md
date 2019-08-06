# How to use OpenSSL to create Digital Signatures
**Note: ** this requires to first setup the basics - see: https://github.com/prgazevedo/DLT_Masters/wiki/OpenSSL_basics

## Creating a message digest (hash)
Since signing a complete file with a public key algorithm is inefficient, we usually just sign a digest. The command can use a variety of hashing algorithms: [-sha|-sha1|-mdc2|-ripemd160|-sha224|-sha256|-sha384|-sha512|-md2|-md4|-md5|-dss1] (from: http://openssl.cs.utah.edu/docs/apps/dgst.html)
-  Create a pangram for testing:
``` 
for i in `seq 1 100`; do echo 'The quick brown fox jumps over the lazy dog' >> pangram.txt ; done
``` 
-  Generate digest
``` 
openssl dgst -md5 -out plain_digest.hash pangram.txt
```
-  The output is:
```
MD5(pangram.txt)= 85699fa3e6598efbb202fedf27106a5c
```
---
## Result files
-  [pangram.txt] (https://raw.githubusercontent.com/wiki/prgazevedo/DLT_Masters/OpenSSL/pangram.txt)
-  [pangram_digest.hash]  (https://raw.githubusercontent.com/wiki/prgazevedo/DLT_Masters/OpenSSL/pangram_digest.hash)