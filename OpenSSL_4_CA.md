A Certificate Authority must have a key to sign a Certificate so we need to generate it:
```
openssl genrsa -out ca.key 2048
```
 - CA signs a self signed certificate
Using OpenSSL a CA can create a self signed X.509 certificate using
the information prompted to the user, with the public key that is extracted from the
specified private key which is also used to generate the signature:
```
openssl req -new -x509 -key ca.key -out ca.crt

You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Country Name (2 letter code) []:PT
State or Province Name (full name) []:Lisbon
Locality Name (eg, city) []:Lisbon
Organization Name (eg, company) []:Iseg_CA
Organizational Unit Name (eg, section) []:Iseg_CA
Common Name (eg, fully qualified host name) []:Iseg_CA.com
Email Address []:info@Iseg_CA.com
```
We can view the certificate as follows
```
openssl x509 -in ca.crt -noout -text
Certificate:
    Data:
        Version: 1 (0x0)
        Serial Number: 13673067185945236455 (0xbdc07e29a050d3e7)
    Signature Algorithm: sha256WithRSAEncryption
        Issuer: C=PT, ST=Lisbon, L=Lisbon, O=Iseg_CA, OU=Iseg_CA, CN=Iseg_CA.com/emailAddress=info@Iseg_CA.com
        Validity
            Not Before: Aug  8 09:29:51 2019 GMT
            Not After : Sep  7 09:29:51 2019 GMT
        Subject: C=PT, ST=Lisbon, L=Lisbon, O=Iseg_CA, OU=Iseg_CA, CN=Iseg_CA.com/emailAddress=info@Iseg_CA.com
        Subject Public Key Info:
            Public Key Algorithm: rsaEncryption
                Public-Key: (2048 bit)
                Modulus:
                    00:f9:4c:88:bc:c0:da:22:d9:b2:43:61:2b:6b:46:
                    fb:96:4b:06:81:21:77:37:6d:80:87:39:54:9e:5d:
                    3c:55:72:09:51:e5:81:19:4f:8f:cd:f6:fc:d6:2f:
                    5d:d1:93:9c:3b:7f:e6:22:7e:ec:42:69:36:47:81:
                    fc:d4:38:cc:c9:95:85:74:38:78:10:50:77:e9:29:
                    28:e6:0a:bb:e2:df:ac:c7:8e:31:98:ba:05:23:7a:
                    a5:6f:10:88:9a:69:8b:2b:87:cb:f4:e8:a5:98:a2:
                    12:12:fc:87:43:d6:dc:2a:d1:69:9b:0c:3e:56:13:
                    b7:63:fc:5a:dd:31:27:76:03:a1:a3:9d:58:37:15:
                    c4:f9:d3:52:09:6b:8d:43:31:2c:7c:6b:d9:b5:a2:
                    ed:af:78:1d:3e:75:9e:4a:b7:7b:30:23:14:0b:c9:
                    04:5f:0d:40:82:ec:69:47:75:1b:c0:aa:83:31:39:
                    1b:ee:74:c3:26:59:ec:b8:e8:01:5a:9b:ab:fb:64:
                    6e:f3:46:b9:ae:09:5c:d3:52:7c:03:e2:d8:dd:03:
                    fd:70:45:7a:d5:04:ba:59:74:04:89:92:7e:1e:ad:
                    d9:1c:7f:dc:ae:d1:37:3a:36:4f:ed:2b:1d:a6:9a:
                    49:40:04:0a:c6:6f:35:64:20:60:2d:2c:c5:f2:76:
                    78:9b
                Exponent: 65537 (0x10001)
    Signature Algorithm: sha256WithRSAEncryption
         b3:f6:77:bd:36:10:b5:a9:3c:cb:42:da:39:2a:82:d2:da:36:
         b9:fc:9b:a7:89:da:0f:99:08:e9:ac:8a:91:d9:00:a5:e6:66:
         15:cb:f4:be:79:dc:09:7b:b0:43:cd:13:7e:0a:24:89:94:d1:
         72:39:08:6f:3e:7c:e6:54:ad:e0:39:98:c9:28:9e:96:b1:5d:
         06:22:76:13:b0:94:7a:97:5c:4c:cb:3d:ae:36:d5:63:c4:f4:
         7f:ab:88:17:f6:fb:15:cb:13:5e:0c:55:a0:9d:e7:68:2c:9a:
         84:e7:35:d0:f4:04:ff:38:92:4f:dc:a2:d3:fb:d1:54:14:ad:
         e8:f4:58:ad:81:c6:40:02:dd:77:73:c8:ca:c8:65:45:b5:83:
         17:2c:f0:dc:7c:55:06:93:ba:56:16:f3:27:8a:67:f5:ae:63:
         73:cd:a1:c9:3a:0f:98:7e:0d:6e:b0:5f:5d:01:95:d0:52:54:
         9c:c9:e3:85:95:4b:08:2c:36:80:2f:3e:16:e5:0d:15:a9:5c:
         39:73:d2:af:f0:7d:b9:4c:81:e8:02:af:a4:d1:4f:64:7d:52:
         38:c8:d9:07:30:bc:fa:00:1c:c0:bd:64:e3:ed:db:45:f3:f0:
         86:88:91:2c:c7:8e:cd:79:96:9e:b6:dc:bb:17:38:e8:79:18:
         41:df:70:89
```
## CA Signs a certificate after receiving a CSR
```
openssl x509 -req -in  extended_iseg_csr_rsa_2048.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out extended_iseg_csr_rsa_2048.crt
Signature ok
subject=/C=CH/O=ISEG/CN=iseg.ulisboa.pt
Getting CA Private Key
```
- This command has both created a certificate ( ca.srl ) and a unique serial number that is assigned by the CA. This is unique for each certificate given and is stored bu OpenSSL in file. To view the serial:
```
more ca.srl
87BC6F994A7FED54
```
It is possible to view the signed certificate as follows:
```
openssl x509 -in extended_iseg_csr_rsa_2048.crt -noout -text
Certificate:
    Data:
        Version: 1 (0x0)
        Serial Number: 9780815194912451924 (0x87bc6f994a7fed54)
    Signature Algorithm: sha1WithRSAEncryption
        Issuer: C=PT, ST=Lisbon, L=Lisbon, O=Iseg_CA, OU=Iseg_CA, CN=Iseg_CA.com/emailAddress=info@Iseg_CA.com
        Validity
            Not Before: Aug  8 10:06:43 2019 GMT
            Not After : Sep  7 10:06:43 2019 GMT
        Subject: C=CH, O=ISEG, CN=iseg.ulisboa.pt
        Subject Public Key Info:
            Public Key Algorithm: rsaEncryption
                Public-Key: (2048 bit)
                Modulus:
                    00:b6:e0:71:2d:31:50:cd:89:f8:2e:d6:b9:fc:9d:
                    42:25:22:d1:67:58:af:ff:c4:18:b5:f5:96:be:92:
                    eb:83:b4:6c:de:4e:90:83:a8:82:35:5c:de:47:14:
                    0d:de:a6:5a:a1:38:70:f8:d8:06:db:85:04:8d:cd:
                    52:03:ae:47:92:41:41:dd:8c:87:0f:f0:f7:92:02:
                    34:13:12:ed:6a:fb:a8:e0:e6:5e:c3:f4:f4:c4:75:
                    03:f1:9a:f9:6b:a6:ae:3a:54:67:d6:0b:c1:cc:f4:
                    24:5f:5b:b1:72:a4:e9:95:8f:ff:8e:a5:c3:ac:e7:
                    81:a0:b0:f3:ec:8b:3a:be:05:64:96:c9:6c:f0:c3:
                    da:d2:9a:cc:02:a5:61:d9:14:67:55:97:7c:74:0a:
                    5a:3e:06:6b:30:4d:ff:5a:c5:2a:58:c5:77:0f:78:
                    0b:8f:da:02:5e:6b:98:bb:44:de:3c:4c:1e:65:09:
                    76:fc:9d:93:c3:c2:f4:7a:45:5a:c5:1e:dd:4e:fb:
                    f9:60:91:e1:d5:bf:3f:9a:18:92:fd:b2:a0:ed:34:
                    da:27:d2:fd:10:fa:5a:be:59:4b:04:5b:51:eb:21:
                    60:22:13:ef:f9:86:36:5f:32:1c:19:a0:a1:fd:bf:
                    db:28:14:e9:24:e2:81:97:d9:bb:a2:76:71:d0:84:
                    90:4d
                Exponent: 65537 (0x10001)
    Signature Algorithm: sha1WithRSAEncryption
         cd:cf:01:e7:f9:cc:0a:05:47:49:76:ef:5a:ac:3d:a4:3d:d9:
         5d:24:13:87:84:70:eb:0a:2a:50:ba:dd:e2:b8:67:8d:76:e3:
         32:17:08:a0:23:34:47:b4:a0:69:ff:78:a9:d6:d2:a9:84:e3:
         27:39:ad:2d:5b:ea:9e:83:78:54:fb:76:35:37:f7:cc:04:c0:
         d4:27:e8:80:08:6a:f0:8c:11:e9:95:85:3f:32:0b:5f:2b:c4:
         86:05:1d:58:fb:b8:66:6b:8e:dc:f3:71:ba:34:f1:d9:b4:4c:
         af:46:98:15:b6:96:35:a5:27:2b:75:8e:44:3f:05:d0:db:81:
         6d:61:84:0f:07:a6:6c:1c:e5:41:c6:2b:3e:02:66:ef:43:95:
         99:76:8d:b2:81:ae:79:f8:fd:fb:29:d1:02:f9:e9:1b:ee:c9:
         64:19:47:98:02:8b:6c:ab:81:87:c1:41:23:1c:b8:26:03:c5:
         3f:d1:a9:04:13:72:38:91:9a:aa:75:1d:15:00:b4:67:ab:b4:
         20:d2:19:10:fd:a6:7a:96:82:29:4f:39:b3:ff:da:2b:cf:de:
         92:4f:f0:f2:45:32:9b:da:f1:5b:ea:2b:f2:e6:5e:58:f2:5a:
         2d:c0:2f:cd:83:5e:00:40:77:d9:4e:26:c7:5d:56:1f:8a:b6:
         45:95:bc:35
```
## CA signs using a configuration file 
In order to have a complete certificate it is better to use a configuration file and directory structure with openSSL.
- First we need to create a new dirrectory where the certificates are to be stored:
```
$ mkdir newcerts 
```
- Next create:
-- The configuration file (e.g. ca.conf) with the following content:
```
# we use 'ca' as the default section because we're usign the ca command
[ ca ]
default_ca = my_ca

[ my_ca ]
#  a text file containing the next serial number to use in hex. Mandatory.
#  This file must be present and contain a valid serial number.
serial = ./serial

# the text database file to use. Mandatory. This file must be present though
# initially it will be empty.
database = ./index.txt

# specifies the directory where new certificates will be placed. Mandatory.
new_certs_dir = ./newcerts

# the file containing the CA certificate. Mandatory
certificate = ./ca.crt

# the file contaning the CA private key. Mandatory
private_key = ./ca.key

# the message digest algorithm. Remember to not use MD5
default_md = sha1

# for how many days will the signed certificate be valid
default_days = 365

# a section with a set of variables corresponding to DN fields
policy = my_policy

[ my_policy ]
# if the value is "match" then the field value must match the same field in the
# CA certificate. If the value is "supplied" then it must be present.
# Optional means it may be present. Any fields not mentioned are silently
# deleted.
countryName = match
stateOrProvinceName = supplied
organizationName = supplied
commonName = supplied
```
-- Next we need to create a text database file for the certificates called index.txt:
```
touch index.txt
```
-- And a file to store a serial counter of the created certificates called serial:
```
echo '01' > serial
```
Now we are ready to use the "openssl ca" command as follows - takes input the CSR and outputs the CRT using the CNF (that refers to the ca.key and ca.crt)
```
openssl ca -config ca.cnf -out extended_iseg_csr_rsa_2048.crt -infiles extended_iseg_csr_rsa_2048.csr
Using configuration from ca.cnf
Check that the request matches the signature
Signature ok
The Subject's Distinguished Name is as follows
countryName           :PRINTABLE:'PT'
stateOrProvinceName   :ASN.1 12:'Lisboa'
localityName          :ASN.1 12:'Lisboa'
organizationName      :ASN.1 12:'ISEG'
commonName            :ASN.1 12:'iseg.ulisboa.pt'
Certificate is to be certified until Aug  7 21:52:37 2020 GMT (365 days)
Sign the certificate? [y/n]:y


1 out of 1 certificate requests certified, commit? [y/n]y
Write out database with 1 new entries
Data Base Updated
```
- The index.txt file now shows the new entry and the serial increases by 1:
```
more index.txt
V       200807215237Z           01      unknown /C=PT/ST=Lisboa/O=ISEG/CN=iseg.ulisboa.pt
```
- And a new certificate "01.pem" is stored in the folder we defined in the config file: /newcert. 
```
Certificate:
    Data:
        Version: 1 (0x0)
        Serial Number: 1 (0x1)
    Signature Algorithm: sha1WithRSAEncryption
        Issuer: C=PT, ST=Lisbon, L=Lisbon, O=Iseg_CA, OU=Iseg_CA, CN=Iseg_CA.com/emailAddress=info@Iseg_CA.com
        Validity
            Not Before: Aug  8 21:52:37 2019 GMT
            Not After : Aug  7 21:52:37 2020 GMT
        Subject: C=PT, ST=Lisboa, O=ISEG, CN=iseg.ulisboa.pt
        Subject Public Key Info:
            Public Key Algorithm: rsaEncryption
                Public-Key: (2048 bit)
                Modulus:
                    00:af:30:d5:53:c5:f5:09:4b:58:b9:04:6d:da:69:
                    4b:35:53:2a:45:62:18:06:29:f1:cc:70:2f:4b:17:
                    29:14:a9:f8:c8:95:58:02:84:9c:02:14:d0:3d:37:
                    f1:07:72:93:56:6f:6d:45:89:23:c0:62:32:48:87:
                    b1:86:cb:e1:7c:5e:cb:5e:81:13:dd:1d:7b:3b:88:
                    61:86:48:60:6d:ef:0b:6c:ba:03:58:18:28:b4:38:
                    e5:01:63:17:c8:75:6a:4b:c5:b6:b9:28:5b:5f:a5:
                    2b:23:c0:06:1e:87:e3:0d:aa:c7:67:15:51:1a:62:
                    e2:c7:e0:0f:b9:aa:5d:9f:95:30:4f:0c:b6:96:00:
                    4d:ae:8d:ff:69:33:04:88:c9:03:1d:4e:44:84:32:
                    83:be:e4:29:76:b4:71:ff:02:f8:e6:aa:5a:37:99:
                    64:13:96:db:47:33:e4:ac:62:b6:cd:0b:6f:65:6e:
                    bb:55:e1:33:6c:88:be:be:78:5f:d5:01:9c:00:bd:
                    09:87:5a:8c:01:f5:72:db:51:c3:06:42:90:7e:18:
                    03:f4:23:71:5d:28:b3:51:b7:44:9b:3c:ab:8b:1a:
                    5d:ca:72:a5:ad:8b:5f:70:94:11:67:c5:06:be:45:
                    fb:93:f5:a3:40:0f:7e:10:33:4b:b2:4d:00:e4:37:
                    81:4f
                Exponent: 65537 (0x10001)
    Signature Algorithm: sha1WithRSAEncryption
         a5:39:10:ea:38:51:1d:92:8c:93:21:6e:37:13:c1:b5:14:2c:
         1b:5e:ca:65:98:4b:70:4a:fe:fa:2e:1e:d1:cb:7d:c0:77:54:
         80:45:41:e7:db:d7:2f:bf:2a:37:81:d1:7a:da:59:13:34:f7:
         a4:f7:15:e5:46:b3:90:83:70:d6:65:07:ed:51:2e:fc:df:26:
         28:99:fd:1c:1d:33:ba:e5:0b:47:36:3d:c7:15:bb:5a:c6:02:
         7b:6e:b9:a5:66:f2:0e:e2:b1:50:e6:a5:1a:8c:01:65:16:6a:
         c4:ae:00:6e:87:c8:95:96:60:30:1a:0f:2b:fa:ae:da:84:09:
```
---
### Files
- [ca.cnf](https://raw.githubusercontent.com/wiki/prgazevedo/DLT_Masters/OpenSSL/CA_files/ca.cnf)
- [ca.crt](https://raw.githubusercontent.com/wiki/prgazevedo/DLT_Masters/OpenSSL/CA_files/ca.crt)
- [ca.key](https://raw.githubusercontent.com/wiki/prgazevedo/DLT_Masters/OpenSSL/CA_files/ca.key)
- [extended_iseg_csr_rsa_2048.crt](https://raw.githubusercontent.com/wiki/prgazevedo/DLT_Masters/OpenSSL/CA_files/extended_iseg_csr_rsa_2048.crt)
- [extended_iseg_csr_rsa_2048.csr](https://raw.githubusercontent.com/wiki/prgazevedo/DLT_Masters/OpenSSL/CA_files/extended_iseg_csr_rsa_2048.csr)
CA specific structure files:
- [index.txt](https://raw.githubusercontent.com/wiki/prgazevedo/DLT_Masters/OpenSSL/CA_files/index.txt)
- [serial](https://raw.githubusercontent.com/wiki/prgazevedo/DLT_Masters/OpenSSL/CA_files/serial)
- [/newcerts/01.pem](https://raw.githubusercontent.com/wiki/prgazevedo/DLT_Masters/OpenSSL/CA_files/newcerts/01.pem)



extended_iseg_csr_rsa_2048.crt
extended_iseg_csr_rsa_2048.csr
index.txt
index.txt.attr
index.txt.old
newcerts
serial
serial.old

### Sources
- [Setup our own CA](https://www.tech-jungle.com/setup-your-own-tls-certificate-authority-in-lieu-of-self-signed-certificates/)
- [OpenSSL tutorial](https://gist.github.com/Soarez/9688998)