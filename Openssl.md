A very powerful tool in order to create the keys that you will be using for signing and verifying is [OpenSSL](https:\\www.openssl.org). In this section you will find some commands that may do your life easier when working with this library alongside with openssl. 

# Create Key Pairs
Both RSA and EC algorithms are asymmetric. That means that the key used to sign is different but related to the key used for the verification. Those keys are stored in different encodings: PEM and DER. But the one we will be using is the last one.

## Generate RSA keys.
The minimum length for RSA private keys is 2048 bits and are expected in [PKCS#1](https://tools.ietf.org/html/rfc3447) DER format.

```openssl genrsa -out key.pem 2048```

The problem is that the extracting the Public Key within this way generates a PKIX Public Key instead of a PKCS#1 that is required.

```openssl rsa -pubout -in key.pem -out pub.pem```

So in order to do so, we can use a script that takes the private key generated before and creates two DER files, that matches with the given key and its associated public key both in ASN.1 PKCS#1 DER format.

_Disclaimer: This makes use of openssl and openssh_

The script is called topkcs.sh and we will proceed like this:

```Bash
#Assumming that key.pem is a valid ANS.1 PKCS#1 DER format
./topkcs.sh key.pem
```
As a result, two new files will be created: key.der and keyPub.der

**Warning**: The script will override any already existing `key.der` or `keyPub.der` files.

## Generate EC keys.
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

## Parse PEM keys to DER.
The library uses DER encoded keys only, so if you have a key in PEM format, do this to parse it to DER:

```openssl asn1parse -in key.pem -out key.der -inform PEM```
