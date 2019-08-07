# CSR - Certificate Signing Requests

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
- The next step is to create the request CSR:
``` 
openssl req -new -key key_rsa_2048.pem -out csr_rsa_2048.pem
``` 
Alternatively we can use a single line command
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