# Elliptic Digital Signature

In order to perform a digital signature using elliptic curves we must first choose one from the [catalog](https://github.com/vegaj/JOSE/wiki/Signing-the-token---Overview.#algorithms).

## Generate key pairs
The keys we will use can be generated using ecdsa library and stored in a safe location:
```go
pk, _ := ecdsa.GenerateKey(elliptic.P256(), rand.Reader)
testP256Key, _ = x509.MarshalECPrivateKey(pk)
testP256PubKey, _ = x509.MarshalPKIXPublicKey(&pk.PublicKey)

ioutil.WriteFile("p256PriKey.der", testP256Key, DESIRED_PERM)
ioutil.WriteFile("p256PubKey.der", testP256PubKey, DESIRED_PERM)

// MarshalECPrivateKey marshals an EC private key into ASN.1, DER format.
// MarshalPKIXPublicKey serialises a public key to DER-encoded PKIX format.
```
## Setup the signature options
