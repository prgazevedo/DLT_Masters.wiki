# OpenSSL commands to setup public/private key pairs

-  Generate public/private key pairs
``` 
openssl genrsa -out key.pem 1024
```
The generated file key.pem has the key pair encoded in base64 to cope with email limitations with sending binary data.
The file is written as follows.
``` 
-----BEGIN RSA PRIVATE KEY-----
MIICXAIBAAKBgQDEKj/eymZNW0qbgmpipBxv9twdB4NtviAPQBxA/sG2JcZY74bG
OC/d6+Uk5zegmt77H59XXCyWF9jShtn53Zu57ATTL0JWar3Kb6b16p2JhuqbkZmz
w17lNz517pRK+wxX3cdqviSSCGO9pYlyFhxaQd7A53YwwHhpcCioPD3uWwIDAQAB
AoGAHNblSvjQr4DDaDd1MolUEPXnCHGJVgIErplLThbmHcRR89NLKisqhmLe7lz7
5aW/MIZGo85OU8avvsvKkhyNfzb+fZTYSHkpV68aBu/uGGgCK1oTz1fhyoaDN7bt
gYQ0nwlZfN6/o9Jd8cPE3deaRYV0mdpCekBbcZvPrdlQfrECQQDtXU80gPUU2N2o
+NcBU+/GGzJKX0WT6MbaTkMl0BJFsX+NieyXlHT/9XxvjfTthZRxV0sDToar0sGD
CiB5e6QDAkEA05DjrM2e1THtpB7a+TOyudw1U+XSLPyhc0pRLR1gwbuURNq6HMWO
gymssX0Ug6QATUwzoT5QmRQ9iLRQNBi4yQJBAIx68/yL8gDDlPSDSaSEi90AjZQM
rL4sPzxGo2EGsznCIk6feYIAn/o4zMutBW9p5n/p/QBZAkVA97xZSvz7GwcCQC6f
8L0Fd6qOXUvdDO78iLfTIuGBdYc6ia4pw6gIoGkxmKRv+7IZi6W2Snu3EA1O2E4w
q/QuEn8Z6dG1wzMn+5kCQCkks6XHVl3/kTUtcZ8b2pIZuWyPEMS22MlWl4XPrKqC
/lF2zgpkTGMrb7hRrhpmcKwcMKQejaMeh7QDTT4Sh0M=
-----END RSA PRIVATE KEY-----
```
-  It is possible to use openssl to view the data inside **key.pem**:

``` 
openssl rsa -in key.pem -text -noout
``` 
``` 
Private-Key: (1024 bit)
modulus:
    00:c4:2a:3f:de:ca:66:4d:5b:4a:9b:82:6a:62:a4:
    1c:6f:f6:dc:1d:07:83:6d:be:20:0f:40:1c:40:fe:
    c1:b6:25:c6:58:ef:86:c6:38:2f:dd:eb:e5:24:e7:
    37:a0:9a:de:fb:1f:9f:57:5c:2c:96:17:d8:d2:86:
    d9:f9:dd:9b:b9:ec:04:d3:2f:42:56:6a:bd:ca:6f:
    a6:f5:ea:9d:89:86:ea:9b:91:99:b3:c3:5e:e5:37:
    3e:75:ee:94:4a:fb:0c:57:dd:c7:6a:be:24:92:08:
    63:bd:a5:89:72:16:1c:5a:41:de:c0:e7:76:30:c0:
    78:69:70:28:a8:3c:3d:ee:5b
publicExponent: 65537 (0x10001)
privateExponent:
    1c:d6:e5:4a:f8:d0:af:80:c3:68:37:75:32:89:54:
    10:f5:e7:08:71:89:56:02:04:ae:99:4b:4e:16:e6:
    1d:c4:51:f3:d3:4b:2a:2b:2a:86:62:de:ee:5c:fb:
    e5:a5:bf:30:86:46:a3:ce:4e:53:c6:af:be:cb:ca:
    92:1c:8d:7f:36:fe:7d:94:d8:48:79:29:57:af:1a:
    06:ef:ee:18:68:02:2b:5a:13:cf:57:e1:ca:86:83:
    37:b6:ed:81:84:34:9f:09:59:7c:de:bf:a3:d2:5d:
    f1:c3:c4:dd:d7:9a:45:85:74:99:da:42:7a:40:5b:
    71:9b:cf:ad:d9:50:7e:b1
prime1:
    00:ed:5d:4f:34:80:f5:14:d8:dd:a8:f8:d7:01:53:
    ef:c6:1b:32:4a:5f:45:93:e8:c6:da:4e:43:25:d0:
    12:45:b1:7f:8d:89:ec:97:94:74:ff:f5:7c:6f:8d:
    f4:ed:85:94:71:57:4b:03:4e:86:ab:d2:c1:83:0a:
    20:79:7b:a4:03
prime2:
    00:d3:90:e3:ac:cd:9e:d5:31:ed:a4:1e:da:f9:33:
    b2:b9:dc:35:53:e5:d2:2c:fc:a1:73:4a:51:2d:1d:
    60:c1:bb:94:44:da:ba:1c:c5:8e:83:29:ac:b1:7d:
    14:83:a4:00:4d:4c:33:a1:3e:50:99:14:3d:88:b4:
    50:34:18:b8:c9
exponent1:
    00:8c:7a:f3:fc:8b:f2:00:c3:94:f4:83:49:a4:84:
    8b:dd:00:8d:94:0c:ac:be:2c:3f:3c:46:a3:61:06:
    b3:39:c2:22:4e:9f:79:82:00:9f:fa:38:cc:cb:ad:
    05:6f:69:e6:7f:e9:fd:00:59:02:45:40:f7:bc:59:
    4a:fc:fb:1b:07
exponent2:
    2e:9f:f0:bd:05:77:aa:8e:5d:4b:dd:0c:ee:fc:88:
    b7:d3:22:e1:81:75:87:3a:89:ae:29:c3:a8:08:a0:
    69:31:98:a4:6f:fb:b2:19:8b:a5:b6:4a:7b:b7:10:
    0d:4e:d8:4e:30:ab:f4:2e:12:7f:19:e9:d1:b5:c3:
    33:27:fb:99
coefficient:
    29:24:b3:a5:c7:56:5d:ff:91:35:2d:71:9f:1b:da:
    92:19:b9:6c:8f:10:c4:b6:d8:c9:56:97:85:cf:ac:
    aa:82:fe:51:76:ce:0a:64:4c:63:2b:6f:b8:51:ae:
    1a:66:70:ac:1c:30:a4:1e:8d:a3:1e:87:b4:03:4d:
    3e:12:87:43
```
- It is also possible to view a .pem file in ASN.1:
```
openssl asn1parse -in key.pem
```
- It is possible to generate the public key from the private key:

```
openssl rsa -in key.pem -pubout -out pub-key.pem
```
Which returns pub-key.pem:
```
-----BEGIN PUBLIC KEY-----
MIGfMA0GCSqGSIb3DQEBAQUAA4GNADCBiQKBgQDEKj/eymZNW0qbgmpipBxv9twd
B4NtviAPQBxA/sG2JcZY74bGOC/d6+Uk5zegmt77H59XXCyWF9jShtn53Zu57ATT
L0JWar3Kb6b16p2JhuqbkZmzw17lNz517pRK+wxX3cdqviSSCGO9pYlyFhxaQd7A
53YwwHhpcCioPD3uWwIDAQAB
-----END PUBLIC KEY-----
```

-  We now need to encode the private key 
```
openssl rsa -in key.pem -des3 -out enc-key.pem
```
- This will encrypt the private key with Triple DES (runs DES 3 times since DES can be easily broken): https://en.wikipedia.org/wiki/Triple_DES
An alternative is to use AES128:
```
openssl rsa -in key.pem -aes128 -out enc-key_aes128.pem
```
Which will give the following:
```
-----BEGIN RSA PRIVATE KEY-----
Proc-Type: 4,ENCRYPTED
DEK-Info: AES-128-CBC,48FD4407D6C52257472D17F6DBFCACA4

bQfYLgnla19Lq2moNKvamg68K3g9u1n6PPZAOJkMaT2apQku6KlHwOOlgN26v9NI
PFOY2dptDhBnTFZ6lNIGtwXDbjIIiuyV8fYPk7O3SS5m0eEhG//6pxV7Lcjq8ggn
6bccAEh22uCqxIzzOPytT4aOSZ9CGttbFL/nZWqHjpr8c6IJc1V3YxclWzMiURHh
5lTEC/Us7rsrZSA93NBKONa1SU6aOALp6CZENuIMJfoB3VhTizd+qoX/Ku8uXOLm
5x/EsduRG8hAJjooL+xoBnbUfw92qDuFXqwKdgzqw1NK4D9t+sCLfL7Pl3XSSnWU
kIdk9DzxZBpwTxpsIu4iAmCN6vRkAch4+m9xzdPzIEyNb2OEh5KbnHCKYdtyJvch
mDUmBjfwAf7UZN/HDc2wQA/rvLM1G36xPwvpkbQrPyC6rgkeLpsmbjIwqS6c1J9d
mFfrAkAexKvCtJuXTTKlUu1xbi6D0CbB8s8eufTratk/vMVDRwgGo+0szGn3gT6m
uwdZ0Wrab2wkqR6kmJGmatkiKURRQhPVJ0FPvCOt7zxMqqtVX2SMpRpe8JvaOe/R
XVg110spxsMORBToDa5/SpcSpTn2NboNTYRALJ58UZBF7HHJGgfitJWYPkdIiF5h
50bAK8eTNt/1OzM3L111LfJRLBMtwqhMXzZ9wnyOZxEn/9lXt7wAUaNLhsStrxWq
f0IOxSskq3nW6EZAu7uOYqdnSGG32HngfHo5+YitKzeN0cgNhRi88ohh91/MQOvy
yBKx3bIk58a8vYB9j6zzPAVDLYMBaAutG8KxYWRFJ4xlkG/ecXCf0gggf9jr0yP1
-----END RSA PRIVATE KEY-----
```
-  Now we are ready to encrypt the text file *plain.txt*
```
openssl pkeyutl -encrypt -in plain.txt -inkey key.pem -out encrypted_plain.txt
```
- which is a binary file. To make the hex dump of the first 128 bytes is:
```
hexdump -C -n128 encrypted_plain.txt
```
- Which outputs:
```
00000000  97 84 19 99 7e 72 b5 a4  1b a8 8f 6a 3c e9 c4 92  |....~r.....j<...|
00000010  98 e2 ba e5 0f b5 c0 b6  53 ec 9c 6c 68 35 03 57  |........S..lh5.W|
00000020  9b 0f 1c 02 94 d7 2c 37  90 3f 68 be 94 f8 1f 01  |......,7.?h.....|
00000030  93 34 61 88 42 98 ca 72  02 c0 ff 70 2a 12 18 3b  |.4a.B..r...p*..;|
00000040  1e 8c 5a 60 a4 a8 d2 f9  da d0 b1 71 49 c6 c5 a6  |..Z`.......qI...|
00000050  fd e2 22 67 5c 85 92 fd  43 10 21 58 77 94 17 b1  |.."g\...C.!Xw...|
00000060  a9 4c a9 1c bb db 59 cb  67 bc 9f d2 a6 84 b0 dc  |.L....Y.g.......|
00000070  63 fa 64 51 ca 25 be 56  de 12 f3 66 ae 97 64 80  |c.dQ.%.V...f..d.|
00000080
```
- To decrypt we use the mirror command with: *-decrypt* and change the -in <file_name> -out <file_name>
```
openssl pkeyutl -decrypt -in encrypted_plain.txt -inkey key.pem -out decrypted_plain.txt
```
- Which outputs:
```
00000000  48 65 6c 6c 6f 20 57 6f  72 6c 64 21 0a           |Hello World!.|
0000000d
```
---
## Result Files
-  [plain.text] https://raw.githubusercontent.com/wiki/prgazevedo/DLT_Masters/OpenSSL/plain.txt
-  [enc-key.pem] https://raw.githubusercontent.com/wiki/prgazevedo/DLT_Masters/OpenSSL/enc-key.pem
-  [enc-key_AES128.pem] https://raw.githubusercontent.com/wiki/prgazevedo/DLT_Masters/OpenSSL/enc-key_AES128.pem
-  [key.pem] https://raw.githubusercontent.com/wiki/prgazevedo/DLT_Masters/OpenSSL/key.pem
-  [pub-key.pem] https://raw.githubusercontent.com/wiki/prgazevedo/DLT_Masters/OpenSSL/pub-key.pem
-  [encrypted_plain.txt] https://raw.githubusercontent.com/wiki/prgazevedo/DLT_Masters/OpenSSL/encrypted_plain.txt
-  [decrypted_plain.txt] https://raw.githubusercontent.com/wiki/prgazevedo/DLT_Masters/OpenSSL/decrypted_plain.txt
---
## Sources
-  [openssl-tutorial] (https://www.keycdn.com/blog/openssl-tutorial)
-  [pem file] (https://serverfault.com/questions/9708/what-is-a-pem-file-and-how-does-it-differ-from-other-openssl-generated-key-file)
-  [encryption of private key] (https://security.stackexchange.com/questions/92593/why-is-there-a-des-ede3-cbc-in-my-rsa-private-key)
