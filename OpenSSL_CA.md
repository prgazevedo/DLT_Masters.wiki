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