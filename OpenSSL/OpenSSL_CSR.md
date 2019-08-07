# CSR - Certificate Signing Requests

In order for a subscriber to get an SSL certificate from a certificate authority it must request one via CSR (certificate signing request). A CSR includes a public key as well as some extra information that goes into the certificate when signed.
## CSR creation
- We can use **openssl req** to generate PKCS#10 certificate request. It can additionally create self signed certificates for use as root CAs.
Let's start by creating a new private key:
``` 
openssl genrsa -out key.pem 2048
``` 


