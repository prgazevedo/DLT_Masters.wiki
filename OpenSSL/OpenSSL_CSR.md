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
openssl genrsa -out key_rsa_2048.pem 2048
``` 
with result:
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
openssl rsa -in key_rsa_2048.pem -pubout > key_rsa_2048.pub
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
openssl req -new -key key_rsa_2048.pem -out csr_rsa_2048.pem
``` 
Alternatively we can use a single line command
** note: ** if we use -nodes option indicates that the key shouldn’t be password protected.
``` 
openssl req -newkey rsa:2048 -keyout key_rsa_2048.pem -out csr_rsa_2048.pem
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
openssl req -in csr_rsa_2048.pem -text -noout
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
Introduced in version 3. A CA can use extensions to issue a certificate only for a specific purpose ( e.g only for http servers). Extensions can be critical or non-critical. Non-critical can be ignored, but critical must be enforced or the whole certificate must be rejected if the system does not implement a critical extension.

In order to generate extended attributes for CSR using openssl we must use a config file iseg.conf as follows:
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
C = CH
O = $ORGNAME
CN = $FQDN

[ my_subject_alt_names  ]
DNS.1 = *.iseg.ulisboa.pt
DNS.2 = *.iseg.utl.ulisboa.pt
```
We can now use the following command to generate the CSR with the defined extensions
```
openssl req -new -out iseg_csr_rsa_2048.csr -config iseg.conf
```
The result is:
```
Generating a 2048 bit RSA private key
................+++
....+++
writing new private key to stdout
-----BEGIN PRIVATE KEY-----
MIIEvAIBADANBgkqhkiG9w0BAQEFAASCBKYwggSiAgEAAoIBAQDAZJFtFDny0/z9
mLcLLKGRHu4GGC4CiQ51afqSMXUwey6YvY7fc8uBN1/ubn7yCUd2P8reOwpdQovg
AKdU5Ok+u2XIq7vIsZSpDF1jsYCU2eUYAfs3J1Pr4GNR+wAF0UwdI8vtMD1M4c4y
S8nhVrJW0Aq/50/B/DQCX308YOnAahGJjEhkP8UQmZJkO3VGJvkQKUCRFOrFUp8v
+ZHZez5rAlGMh4aTrZagW9KOKXhgjRxeUOtcmsxDZZ3gSN5UcJUcFCLxnCVUbRzV
VtqEB0Ve9gieiF0haxkz7A0jbJKPSQzBBMbJ8z21/3pLBx5Jjhnv8wKbXbBOGWhc
+9enyXD7AgMBAAECggEAdmQsnYwp0MUk1MWKNkUjs1LuNC/i+Epw7E3oFNh8ffX/
iZx0dAskuwJhdS7nzXdqU1kUNMbuLM+Lla+xSOuIoMLe8qrDZs/oZFKokXWkY3Tm
pmxps9nuqaMuWz9zFyFhjjj9/5qEzm/R3F+I/rLEEen6A3eLPBs/wgoS3fnhPja0
XQbdF+ZG7DvopO4erF9uyhXyaqhcsfQW9Rq1ohU93MTHbkXkIwlC7OGbYXYMlWw7
3r12tEHUhzakeQxR4ngjbam9juV/I+yMWJAJ6Wd2I9mNuDvEa8HQYoolcwMYKtdK
P40k6brgGZnAMcVdhjST8/bNjLHcIP7YmkgzLeQ1CQKBgQD48LkIdtiGyNbEGIRw
742wjHtyJBpukxRDPxtGyxnPpLwRQEAH/rC/Ky2SRR7BAoGBVSdBsmB/Tz0qEMX2
CtcQl24erxRLttuSvpiIM2kqaHbuv46kSJzPteIECvJQ5IjiCU1UmFH5WnXcDZ3l
CNih7qEpig5VF9ywZwYVxLn3pwKBgQDF2VE6KKHVoj5QyC1xnmKfFQ0j/xShI23h
F0SqaFrek/uwUsvhoINBngTbAyMkbP07e5EcH6vQKYq2OR7vvBt4YefuQSCg4FSH
coyQhttqSGqp9fht5s0bAVcApuzDXY1iTMXb5EbyBhJmzsP4Qq6wNh2nM9vAYKP8
qx7tG8TmjQKBgA9qCGsHwNyHrxSxV/IOQz29VR96MNDL9qM7UxsNFGoRDzwaOFzG
XndX2xiFgyP8Xbx+Y1HkE6mOZIEoTLmxbiOu3Li1qpINnob1mkhEtqxTj5m07sYp
YNxTrM0HSH3NyNQGM22biOfhvA6GIVK/O3q7ZetGiyClu5qIpo3Ogp1dAoGAfA1a
xOCdOFpWQEiDVe49YAnPB3b09GRGjRAN2ds8vrqC4XfIplwCcK4n1TsOWdSMozND
NSMWk5q4grEmGKMVhlG9HsJvNu/xkEvenvAvu2BUoOS9NAu3JuucJaiEY6rQ74W7
ubhUU4RDHXsfnRYSeiI0TZZSfzkZGWAiMAFtYDECgYAERS09jyT7rrIgdlHgl23V
8nMClhH1h2yvg5xciFdKU2nFYB3dPdpRXTS2Ytv/0YJa52VBR4hcokmWJy1DMmBy
48Y285GVyIIEHekJh+42FC6GV42nfCLCgSMDamVnNPCIx5XwB0d7R4S62eR8lv5Y
/myO/V/wuixEs+9ObdwP+g==
-----END PRIVATE KEY-----
-----
```
We can check the contents using:
``` 
openssl req -in iseg_csr_rsa_2048.csr -noout -text
```
Which will give out the output now with the extensions:
```
Certificate Request:
    Data:
        Version: 0 (0x0)
        Subject: C=CH, O=ISEG, CN=iseg.ulisboa.pt
        Subject Public Key Info:
            Public Key Algorithm: rsaEncryption
                Public-Key: (2048 bit)
                Modulus:
                    00:eb:90:21:2b:ee:9c:b1:48:d1:10:76:cb:22:c9:
                    6b:c7:fa:17:e6:02:8d:49:5a:80:4d:8a:c3:b7:e4:
                    0b:a0:73:83:81:7b:0b:40:7d:7b:b9:7f:56:9a:65:
                    4d:8e:a2:99:18:31:07:ad:29:b9:fc:41:03:19:a9:
                    d0:ce:c4:1a:0e:24:f0:21:59:22:9f:52:c5:aa:ef:
                    aa:ee:4c:7c:23:e1:eb:9f:f5:42:74:a2:a0:b3:8b:
                    11:9f:7f:68:ea:52:64:55:18:b8:ae:a5:f9:dc:8f:
                    59:ac:f3:77:97:4d:45:87:c2:ba:11:ff:cd:5b:92:
                    29:f1:5a:ea:79:50:e8:c5:57:a4:96:12:2b:a2:64:
                    45:f6:83:d5:81:07:c3:f4:45:5e:a2:71:d9:ce:ab:
                    c2:7f:39:67:28:58:07:df:9f:d4:36:ec:91:cd:a5:
                    b3:51:1b:ce:e0:bd:75:5b:ab:03:18:69:65:e2:8c:
                    bc:ef:c4:3c:a4:cc:30:40:b8:3a:b0:07:21:63:b3:
                    e7:99:b3:da:30:2f:2b:2b:00:55:50:45:0d:9f:e6:
                    8f:8d:2c:d2:f8:6d:e3:4b:41:3e:8d:b6:c9:b5:51:
                    59:79:ef:bb:b8:2b:dc:66:58:b0:4c:c5:75:3d:00:
                    fd:ca:b0:a7:0b:ed:57:e4:6d:c5:ba:23:8a:a1:13:
                    ed:9f
                Exponent: 65537 (0x10001)
        Attributes:
        Requested Extensions:
            X509v3 Basic Constraints:
                CA:FALSE
            X509v3 Subject Alternative Name:
                DNS:*.iseg.ulisboa.pt, DNS:*.iseg.utl.ulisboa.pt
            X509v3 Subject Key Identifier:
                A4:D7:1C:EB:AC:F1:C0:3B:2D:24:21:42:26:0D:0D:0E:3F:AD:0D:78
    Signature Algorithm: sha256WithRSAEncryption
         4c:4a:10:f6:51:8d:87:c9:6f:da:99:20:ab:13:e1:df:f6:8e:
         4e:38:fa:c3:95:5e:42:06:89:f9:96:04:7d:e2:3a:71:e9:bd:
         8e:bf:4d:18:06:db:9e:4c:e4:46:cc:b0:27:fe:3a:e1:2c:24:
         63:e6:41:44:c7:c6:38:ef:67:eb:ee:65:5d:21:51:fb:66:09:
         b5:ae:b0:47:cb:a6:79:7b:e6:b5:6f:53:3c:0f:0a:bf:22:b1:
         2c:70:db:f6:db:d1:15:c2:6b:63:6e:1a:59:eb:49:18:ce:3e:
         6f:5f:ba:43:35:5d:70:04:32:61:f3:12:69:d9:6f:27:91:13:
         f0:a3:34:7f:46:61:3a:5e:82:9e:5e:08:05:e5:ae:20:1c:80:
         f7:06:73:a4:34:30:19:d2:43:61:0d:99:b6:d4:29:52:50:4e:
         57:62:a9:83:fe:65:2c:aa:92:bb:56:a5:e8:f2:49:1e:e9:e1:
         be:d0:27:7e:64:e5:95:44:43:a4:77:9b:c3:2a:0f:22:95:c2:
         10:39:3f:1f:12:64:51:17:4d:40:a1:cb:e0:48:1f:48:c8:de:
         a4:04:c3:fe:63:9b:4c:9e:67:d0:a5:36:a5:45:98:34:f0:f9:
         a6:4e:e7:b5:14:2d:02:c2:6e:b9:40:4b:70:ed:a2:25:02:bd:
         90:b1:b4:ef
```
---
## Sources
- [Tutorial on OpenSSL certificates](https://gist.github.com/Soarez/9688998)