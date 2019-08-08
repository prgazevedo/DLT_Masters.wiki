# CSR - Certificate Signing Requests
X.509 is the most used standard that defines the format of public key certificates. 
X.509 certificates are used both for TLS/SSL (https), but also for electronic signatures. A X.509 certificate contains a public key and an identity (a hostname, an organization or an individual). The certificate can be either signed by a CA or self-signed. The latest version of X.509 digital certificate is v3 with this structure:

*  Certificate
*  Version
*  Serial Number
*  Algorithm ID
*  Issuer
*  Validity
*  Not Before
*  Not After
*  Subject
*  Subject public key info
*  Issuer Unique Identifier (optional)
*  Subject Unique Identifier (optional)
*  Extensions (optional)
*  ...
*  Certificate Signature Algorithm
*  Certificate Signature
*  Extensions

In order for a subscriber to get an SSL certificate from a certificate authority it must request one via CSR (certificate signing request). A CSR includes a public key as well as some extra information that goes into the certificate when signed.
## CSR creation
- We can use **openssl req** to generate PKCS#10 certificate request. It can additionally create self signed certificates for use as root CAs.
Let's start by creating a new private key with modulus 2048 in order to fulfill the NIST recommendations (see : [Encoding Recommendations](https://github.com/prgazevedo/DLT_Masters/wiki/Enc_Sec_Rec))
``` 
openssl genrsa -out key_rsa_2048.key 2048
``` 
with a example result:
``` 
-----BEGIN RSA PRIVATE KEY-----
MIIEowIBAAKCAQEAvO8pUTljzYb9BE09qzbv9jcQxuq5t3RusvYNAu0AHuI8/BT3
5KhZ7ByBgUGX7ATQK2Rz16JXR4hcY8ZeOCrNL47EGPQOoWZm5ct+3ED38RDBCHMW
DD4jbBSJgngxy5SxIJGAqe3c5hXEyhDZGsyjSj9dQRyofsiV0Lz8b4B6+Poe+ur6
iHx8sehYqCTvEVWcpOoh2kHhaRGTna8yhPCuNxNCffxSj65p0Oqv6fCDy8tNzv+M
Y+8skzB6ntZJyyJ1B3qj0sg+eERYEL6CHQYZdCMuDeK/NRTQwb9kUJpHgVFDj3nE
94GAQE8XlT/0VN5o4p8gSfcVcDSxHNnsegVKRQIDAQABAoIBAQCEkwGYGEA7AQTc
FuM2GDerupoQKrckzxO6ikM5EVrrUO9gJ8qG7ccjkiEhtQhIulvkhvluj2DVNg82
iASnPwl53KEnrWHyyWtcxj1/iisxQgNhzXfkIVozxflzzqmKZA0igFcbZmiCHzZW
YBon3v6Z4/qo7NYjGNdfgK1WBH7F428ISCt9vaG/ztWyenA/te7Wg9gInmADL2Y5
01/6+AwS7vMnHq4oh1g+Cdt/72GSWe8LhLaEmKONcNcKn9PEqILpJ2qouyVtDjSM
S2OjGgSgnzfiyVkJC0p99cXhdMuCBfhQynHIQGxfRZs97Q3Mcyr3vKJ+aeFKF72h
2pe+bEclAoGBAPF/EKHwKj+wndCMVIjqnamNP4hSMYSLfz8e3+lJhcs8dmIxcYzi
XXfSOxgDfip04D6idogkbt5oOYVr1PhYEgWdp8j/qXuEcze18vuT2mFylKm/ytVI
+aTmBHBRDZwYUZgVgQ98eSuBr3Yd6bC9U6EWky8pDs0p6xnOMatXtB07AoGBAMhH
+CQLhQya2+OO4mook6xek/Tf2CgsN4iOAl+i8tPSGPnlC5Sh5sbYM774FTr/Fo/A
0EhOUETIIqBoq3QsItutnTyLFkQHSTiRQscXVl9/AVQ8XKRw5QDjCbrK6WbAGBQM
ySu/rln9gCXNcUO2LSUMAXbDwCcp10uUMkNSW75/AoGAUWF1dGzff+j/tZikoCMY
EFwWDdVM9JKhxd6crBvnp25vonVxA34A63EAEv6SVLJgIxtSgFxutCpBQBHvieT7
5cKUGSr2rTYcMajyAg94JyCasn18V9WoswYEdukJghG75VlRzasvlha0z0QTTUjv
1rgpz1mxsDexD1gp6si6XKMCgYAInjArPOOouzEjBY7winZwQFGVg9xFPkHVembX
vqc8PhodBqIM7zqC6+KuIPao5zkNTnqn4dbKXuI+jMJz6UJGuZ2+cS2wF7Aq4vVA
o9xvl4NzIHXMDZ+M/jf49ao9ZZ6jnjk5zLGv5ZySA9kP1NL0eSPG/H1UMhS1h9bx
1qVj+QKBgD7SVXIZGG425POHSj0alD1OBfKXDoM0xfsXaqteU+9Wyj0FXMmTr9Oa
gPU05zKpFQCOB/HImrRg20tYnvSqemqSNzaOUGFYKRLXdUFKHU+1+0C9w6cY8uvC
p09pfFHdrDyOiv1TdbLKrMhahhT5fQILYN93PxLcHV0Psa3mlRBf
-----END RSA PRIVATE KEY-----
``` 
- As always we can get the public key from the private key data with:
``` 
openssl rsa -in key_rsa_2048.key -pubout > key_rsa_2048.pub
writing RSA key
-----BEGIN PUBLIC KEY-----
MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAvO8pUTljzYb9BE09qzbv
9jcQxuq5t3RusvYNAu0AHuI8/BT35KhZ7ByBgUGX7ATQK2Rz16JXR4hcY8ZeOCrN
L47EGPQOoWZm5ct+3ED38RDBCHMWDD4jbBSJgngxy5SxIJGAqe3c5hXEyhDZGsyj
Sj9dQRyofsiV0Lz8b4B6+Poe+ur6iHx8sehYqCTvEVWcpOoh2kHhaRGTna8yhPCu
NxNCffxSj65p0Oqv6fCDy8tNzv+MY+8skzB6ntZJyyJ1B3qj0sg+eERYEL6CHQYZ
dCMuDeK/NRTQwb9kUJpHgVFDj3nE94GAQE8XlT/0VN5o4p8gSfcVcDSxHNnsegVK
RQIDAQAB
-----END PUBLIC KEY-----
``` 
- It is also possible to view the pubkey details:
``` 
openssl rsa -noout -text -inform PEM -in key_rsa_2048.pub -pubin
Public-Key: (2048 bit)
Modulus:
    00:bc:ef:29:51:39:63:cd:86:fd:04:4d:3d:ab:36:
    ef:f6:37:10:c6:ea:b9:b7:74:6e:b2:f6:0d:02:ed:
    00:1e:e2:3c:fc:14:f7:e4:a8:59:ec:1c:81:81:41:
    97:ec:04:d0:2b:64:73:d7:a2:57:47:88:5c:63:c6:
    5e:38:2a:cd:2f:8e:c4:18:f4:0e:a1:66:66:e5:cb:
    7e:dc:40:f7:f1:10:c1:08:73:16:0c:3e:23:6c:14:
    89:82:78:31:cb:94:b1:20:91:80:a9:ed:dc:e6:15:
    c4:ca:10:d9:1a:cc:a3:4a:3f:5d:41:1c:a8:7e:c8:
    95:d0:bc:fc:6f:80:7a:f8:fa:1e:fa:ea:fa:88:7c:
    7c:b1:e8:58:a8:24:ef:11:55:9c:a4:ea:21:da:41:
    e1:69:11:93:9d:af:32:84:f0:ae:37:13:42:7d:fc:
    52:8f:ae:69:d0:ea:af:e9:f0:83:cb:cb:4d:ce:ff:
    8c:63:ef:2c:93:30:7a:9e:d6:49:cb:22:75:07:7a:
    a3:d2:c8:3e:78:44:58:10:be:82:1d:06:19:74:23:
    2e:0d:e2:bf:35:14:d0:c1:bf:64:50:9a:47:81:51:
    43:8f:79:c4:f7:81:80:40:4f:17:95:3f:f4:54:de:
    68:e2:9f:20:49:f7:15:70:34:b1:1c:d9:ec:7a:05:
    4a:45
Exponent: 65537 (0x10001)
``` 
- The next step is to create the request CSR:
``` 
openssl req -new -key key_rsa_2048.key -out basic_csr_rsa_2048.csr
``` 
Alternatively we can use a single line command
** note: ** if we use -nodes option indicates that the key shouldn’t be password protected.
``` 
openssl req -newkey rsa:2048 -keyout key_rsa_2048.key -out basic_csr_rsa_2048.csr
``` 
For the CSR creation step we have to answer some identity questions:
```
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
Organization Name (eg, company) []:ISEG
Organizational Unit Name (eg, section) []:Management Masters
Common Name (eg, fully qualified host name) []:iseg.ulisboa.pt
Email Address []:l52655@aln.iseg.ulisboa.pt

Please enter the following 'extra' attributes
to be sent with your certificate request
A challenge password []:
``` 
The output is a CSR:
``` 
-----BEGIN CERTIFICATE REQUEST-----
MIIC/DCCAeQCAQAwgaAxCzAJBgNVBAYTAlBUMQ8wDQYDVQQIDAZMaXNib24xDzAN
BgNVBAcMBkxpc2JvbjENMAsGA1UECgwESVNFRzEbMBkGA1UECwwSTWFuYWdlbWVu
dCBNYXN0ZXJzMRgwFgYDVQQDDA9pc2VnLnVsaXNib2EucHQxKTAnBgkqhkiG9w0B
CQEWGmw1MjY1NUBhbG4uaXNlZy51bGlzYm9hLnB0MIIBIjANBgkqhkiG9w0BAQEF
AAOCAQ8AMIIBCgKCAQEAvO8pUTljzYb9BE09qzbv9jcQxuq5t3RusvYNAu0AHuI8
/BT35KhZ7ByBgUGX7ATQK2Rz16JXR4hcY8ZeOCrNL47EGPQOoWZm5ct+3ED38RDB
CHMWDD4jbBSJgngxy5SxIJGAqe3c5hXEyhDZGsyjSj9dQRyofsiV0Lz8b4B6+Poe
+ur6iHx8sehYqCTvEVWcpOoh2kHhaRGTna8yhPCuNxNCffxSj65p0Oqv6fCDy8tN
zv+MY+8skzB6ntZJyyJ1B3qj0sg+eERYEL6CHQYZdCMuDeK/NRTQwb9kUJpHgVFD
j3nE94GAQE8XlT/0VN5o4p8gSfcVcDSxHNnsegVKRQIDAQABoBYwFAYJKoZIhvcN
AQkHMQcMBWhlbGxvMA0GCSqGSIb3DQEBCwUAA4IBAQBputPw5Yu5c2EGLrLMeSfC
gFp4D/6t/7jTDee0EKQ3w0/eYf8Qingp75ORrgO64fs90jAl0tpyQZWv3XdnThlW
K6ACP9bsalKzoKNz7uFz1o4VLdwb8jHsda1zDvZmjMAxgOi9Fu0x44f0R7x61Jot
EkGbtle50DyaQ3DIKT5BULgs3wt7nO1DrEHKUAMtGcMshMGQ1zXhNchoH/jVUE2d
tsyn4Yyupgy7vBMtM7I6J2DuM/tKTDbnxQm5KGY1HOpMw7Tw6fOo2G60hFsRpqHm
znAEHC8GKAlbJrJdzcnPnb8b9sB47Zs/dLMhysb1wXI8iQpIo3iHPn68PDczUYgL
-----END CERTIFICATE REQUEST-----
``` 
- If we run the following command we can view the details of the CSR:
``` 
openssl req -in basic_csr_rsa_2048.csr -text -noout
Certificate Request:
    Data:
        Version: 0 (0x0)
        Subject: C=PT, ST=Lisbon, L=Lisbon, O=ISEG, OU=Management Masters, CN=iseg.ulisboa.pt/emailAddress=l52655@aln.iseg.ulisboa.pt
        Subject Public Key Info:
            Public Key Algorithm: rsaEncryption
                Public-Key: (2048 bit)
                Modulus:
                    00:bc:ef:29:51:39:63:cd:86:fd:04:4d:3d:ab:36:
                    ef:f6:37:10:c6:ea:b9:b7:74:6e:b2:f6:0d:02:ed:
                    00:1e:e2:3c:fc:14:f7:e4:a8:59:ec:1c:81:81:41:
                    97:ec:04:d0:2b:64:73:d7:a2:57:47:88:5c:63:c6:
                    5e:38:2a:cd:2f:8e:c4:18:f4:0e:a1:66:66:e5:cb:
                    7e:dc:40:f7:f1:10:c1:08:73:16:0c:3e:23:6c:14:
                    89:82:78:31:cb:94:b1:20:91:80:a9:ed:dc:e6:15:
                    c4:ca:10:d9:1a:cc:a3:4a:3f:5d:41:1c:a8:7e:c8:
                    95:d0:bc:fc:6f:80:7a:f8:fa:1e:fa:ea:fa:88:7c:
                    7c:b1:e8:58:a8:24:ef:11:55:9c:a4:ea:21:da:41:
                    e1:69:11:93:9d:af:32:84:f0:ae:37:13:42:7d:fc:
                    52:8f:ae:69:d0:ea:af:e9:f0:83:cb:cb:4d:ce:ff:
                    8c:63:ef:2c:93:30:7a:9e:d6:49:cb:22:75:07:7a:
                    a3:d2:c8:3e:78:44:58:10:be:82:1d:06:19:74:23:
                    2e:0d:e2:bf:35:14:d0:c1:bf:64:50:9a:47:81:51:
                    43:8f:79:c4:f7:81:80:40:4f:17:95:3f:f4:54:de:
                    68:e2:9f:20:49:f7:15:70:34:b1:1c:d9:ec:7a:05:
                    4a:45
                Exponent: 65537 (0x10001)
        Attributes:
            challengePassword        :unable to print attribute
    Signature Algorithm: sha256WithRSAEncryption
         69:ba:d3:f0:e5:8b:b9:73:61:06:2e:b2:cc:79:27:c2:80:5a:
         78:0f:fe:ad:ff:b8:d3:0d:e7:b4:10:a4:37:c3:4f:de:61:ff:
         10:8a:78:29:ef:93:91:ae:03:ba:e1:fb:3d:d2:30:25:d2:da:
         72:41:95:af:dd:77:67:4e:19:56:2b:a0:02:3f:d6:ec:6a:52:
         b3:a0:a3:73:ee:e1:73:d6:8e:15:2d:dc:1b:f2:31:ec:75:ad:
         73:0e:f6:66:8c:c0:31:80:e8:bd:16:ed:31:e3:87:f4:47:bc:
         7a:d4:9a:2d:12:41:9b:b6:57:b9:d0:3c:9a:43:70:c8:29:3e:
         41:50:b8:2c:df:0b:7b:9c:ed:43:ac:41:ca:50:03:2d:19:c3:
         2c:84:c1:90:d7:35:e1:35:c8:68:1f:f8:d5:50:4d:9d:b6:cc:
         a7:e1:8c:ae:a6:0c:bb:bc:13:2d:33:b2:3a:27:60:ee:33:fb:
         4a:4c:36:e7:c5:09:b9:28:66:35:1c:ea:4c:c3:b4:f0:e9:f3:
         a8:d8:6e:b4:84:5b:11:a6:a1:e6:ce:70:04:1c:2f:06:28:09:
         5b:26:b2:5d:cd:c9:cf:9d:bf:1b:f6:c0:78:ed:9b:3f:74:b3:
         21:ca:c6:f5:c1:72:3c:89:0a:48:a3:78:87:3e:7e:bc:3c:37:
         33:51:88:0b
``` 
## Use of extended attributes.
Introduced in version 3 of the X.509 specification in this a CA can use extensions to issue a certificate only for a specific purpose ( e.g only for http servers). Extensions can be critical or non-critical. Non-critical can be ignored, but critical must be enforced or the whole certificate must be rejected if the system does not implement the critical extension.

In order to generate extended attributes for CSR using openssl we must use a config file (e.g. iseg.conf) as follows:
```
# OpenSSL configuration file for creating a CSR for a server certificate
# Adapt at least the FQDN and ORGNAME lines, and then run
# openssl req -new -config myserver.cnf -keyout myserver.key -out myserver.csr
# on the command line.

# the fully qualified server (or service) name
FQDN = iseg.ulisboa.pt

# the name of your organization
# (see also https://www.switch.ch/pki/participants/)
ORGNAME = ISEG

# subjectAltName entries: to add DNS aliases to the CSR, delete
# the '#' character in the ALTNAMES line, and change the subsequent
# 'DNS:' entries accordingly. Please note: all DNS names must
# resolve to the same IP address as the FQDN. DNS:$FQDN
ALTNAMES =  DNS:$FQDN, DNS:www.iseg.ulisboa.pt

# --- no modifications required below ---
[ req ]
default_bits = 2048
default_md = sha256
prompt = no
encrypt_key = no
distinguished_name = dn
req_extensions = req_ext

[ req_ext ]
basicConstraints=CA:FALSE
subjectAltName=@my_subject_alt_names
subjectKeyIdentifier = hash

[ dn ]
C = PT

O = $ORGNAME
CN = $FQDN
ST = Lisboa
L = Lisboa
[ my_subject_alt_names  ]
DNS.1 = *.iseg.ulisboa.pt
DNS.2 = *.iseg.utl.ulisboa.pt
```
We can now use the following command to generate the CSR with the defined extensions
```
openssl req -new -key key_rsa_2048.key  -out extended_iseg_csr_rsa_2048.csr -config iseg.conf
```
We can check the contents using:
``` 
openssl req -in extended_iseg_csr_rsa_2048.csr -noout -text
```
Which will give out the output now with the extensions:
```
Certificate Request:
    Data:
        Version: 0 (0x0)
        Subject: C=PT, ST=Lisboa, L=Lisboa, O=ISEG, CN=iseg.ulisboa.pt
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
        Attributes:
        Requested Extensions:
            X509v3 Basic Constraints:
                CA:FALSE
            X509v3 Subject Alternative Name:
                DNS:*.iseg.ulisboa.pt, DNS:*.iseg.utl.ulisboa.pt
            X509v3 Subject Key Identifier:
                68:8F:D0:0D:1A:BF:17:12:3F:10:8A:F0:EE:FD:47:84:E2:BF:68:A8
    Signature Algorithm: sha256WithRSAEncryption
         52:77:f4:86:06:40:c5:14:fe:f4:bc:95:33:53:03:36:c6:57:
         bf:b0:9f:65:51:af:0b:48:f4:93:29:60:04:a8:b8:59:6a:ed:
         39:5b:f2:07:df:d1:99:09:9a:dd:3d:71:0c:fa:5f:af:d0:6f:
         43:eb:10:5f:d5:eb:0d:dc:9a:68:76:e6:09:c1:7c:63:a2:83:
         39:2b:a9:3e:fb:af:a7:43:1e:99:c1:09:8a:d0:52:26:a3:49:
         a9:15:93:c0:07:bd:1a:74:27:51:61:52:6d:bf:fe:d5:f5:f5:
         43:02:0c:f0:ac:9f:f8:bc:d9:04:f6:67:e8:9c:6f:e9:36:4c:
         7c:3e:98:a3:4d:9d:4b:36:96:46:f7:d0:32:6d:f1:40:49:50:
         d2:ca:fc:68:43:41:a4:2f:a2:e2:3d:5e:d4:54:17:8e:b8:21:
         76:67:71:92:17:42:ae:09:33:3e:71:ba:d1:59:58:8d:cf:54:
         6a:4e:9f:dc:5d:77:65:5f:46:b5:81:de:16:3e:88:93:6a:1a:
         90:6c:3c:bd:af:8f:f5:89:a5:3d:a1:3d:9c:8b:19:36:73:37:
         15:0d:ff:10:5f:dd:56:c4:a4:15:42:14:27:be:0e:2b:1f:d2:
         14:71:b6:36:9d:1b:db:7c:12:54:e4:10:48:93:e0:b0:8e:dd:
         5a:bf:06:0d
```
---
## Files
- [basic_csr_rsa_2048.csr](https://raw.githubusercontent.com/wiki/prgazevedo/DLT_Masters/OpenSSL/CSR_files/basic_csr_rsa_2048.csr)
- [extended_iseg_csr_rsa_2048.csr](https://raw.githubusercontent.com/wiki/prgazevedo/DLT_Masters/OpenSSL/CSR_files/extended_iseg_csr_rsa_2048.csr)
- [iseg.conf](https://raw.githubusercontent.com/wiki/prgazevedo/DLT_Masters/OpenSSL/CSR_files/iseg.conf)
- [key_rsa_2048.key](https://raw.githubusercontent.com/wiki/prgazevedo/DLT_Masters/OpenSSL/CSR_files/key_rsa_2048.key)
- [key_rsa_2048.pub](https://raw.githubusercontent.com/wiki/prgazevedo/DLT_Masters/OpenSSL/CSR_files/key_rsa_2048.pub)

## Sources
- [Tutorial on OpenSSL certificates](https://gist.github.com/Soarez/9688998)
- [OpenSSL man pages](https://linux.die.net/man/1/req)