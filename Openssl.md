# Create Key Pairs
## RSA
To create a RSA key with at least 2048 bits long
```openssl genrsa -out key.pem 2048```

Then we extract the public key
```openssl rsa -pubout -in key.pem -out pub.pem```

## Elliptic Curves
`openssl ecparam -list_curves` will display all the curve names available. Nevertheless, the standard makes use only of three of them wich are
* **prime256v1** for P-256,
* **secp384r1** for P-384 and
* **secp521r1** for P-512.

```bash
#Create a private key for the desired elliptic curve.
openssl ecparam -name <curve name> -noout -genkey -out key.der -outform DER
#to extract the public key.
openssl ec -pubout -in key.der -out pub.der -inform DER -outform DER
```

## PEM to DER
The library uses DER encoded keys only, so if you have a key in PEM format, do this to parse it to DER:

```openssl asn1parse -in key.pem -out key.der -inform PEM```
