A Certificate Authority must have a key so we generate it:
```
openssl genrsa -out ca.key 2048
```
And we create a self signed certificate for the CA:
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
