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
- Now we can create a signature from the hash file using the private key and the command:
```
openssl pkeyutl -sign -in pangram_digest.hash -out pangram.sig -inkey key.pem
```
The result is a binary file so we use hexdump: 
```
hexdump -C -n128 pangram.sig
```
And the output is:
```
00000000  85 3e c2 fe 4a 4c b4 80  28 12 f2 8c b4 60 f4 26  |.>..JL..(....`.&|
00000010  5f 5b 8f 17 21 08 e3 ec  f6 12 d4 56 3d 96 c2 18  |_[..!......V=...|
00000020  f8 69 f7 6c f0 37 6d 61  1c 4d 21 f4 74 37 33 e6  |.i.l.7ma.M!.t73.|
00000030  f9 9e 42 57 c8 ed 66 fe  a3 79 ea 83 94 6e 21 b1  |..BW..f..y...n!.|
00000040  a7 9a f3 e9 f4 b8 76 83  83 ff 86 e2 98 7e 03 3c  |......v......~.<|
00000050  66 13 be 57 4d e0 70 23  b9 85 38 83 47 16 eb c9  |f..WM.p#..8.G...|
00000060  3e 0e b1 04 ca 6d fc fe  b5 ca e2 c2 23 1e 10 8f  |>....m......#...|
00000070  da b6 22 75 a7 e6 e8 2f  9a c9 a3 9b ab 4c 86 23  |.."u.../.....L.#|
00000080
```
-  We can now check the sig file using the reverse command:
```
openssl pkeyutl -verify -sigfile pangram.sig -in pangram_digest.hash -inkey key.pem -pubin
```
Which if the signature checks OK outputs:
```
Signature Verified Successfully
```
---
## Result files
-  [pangram.txt] (https://raw.githubusercontent.com/wiki/prgazevedo/DLT_Masters/OpenSSL/pangram.txt)
-  [pangram_digest.hash]  (https://raw.githubusercontent.com/wiki/prgazevedo/DLT_Masters/OpenSSL/pangram_digest.hash)
-  [pangram.sig]  (https://raw.githubusercontent.com/wiki/prgazevedo/DLT_Masters/OpenSSL/pangram.sig)