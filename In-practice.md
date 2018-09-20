## Working alongside openssl
You may have experienced some issues working with your keys that were generated using openssl.
The most common scenario is to load PEM encoded keys instead of in DER format. This is not actually a big deal.
# Parsing PEM to DER 
Let's assume that you have your private key encoded in PEM inside of `pk.pem` and let's create the file `pk.der` instead.
for that we'll make use of openssl as follows:
```bash
openssl (ec/rsa) -in pk.pem -outform DER -out pk.der
```
_Note that we will be using ec or rsa depending of the algorithm this key is intended for._

Nevertheless, this command will conver a PEM key to its DER equivalent:
```bash 
opennssl asn1parse -in <file in pem format> -inform PEM -out <output file>.der