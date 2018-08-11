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

## Retrieve keys
The way you read the bytes from those files is up to you, but we are assuming that we've loaded it in
`testP256Key` and `testP256PubKey` variables. 

## Setup the signature options
We are now creating a Signature configuration with the `jws.Options` struct. 
1. Pick an algorithm between ES256, ES284 and ES512 and set the Algorithm field
2. Set the PublicKey and PrivateKey with the previous variables.
3. For later steps, each signature should have a hint for the entity who is going to verify the message to know whose Public Key should be using for that signature. That's why the SignID field is for.
Here is an example:
```go
var opt = &Options{
	Algorithm:  jwa.ES256,
	PrivateKey: testP256Key,
	PublicKey:  testP256PubKey,
	SignID:     "my-id",
}
```

## Sign 
Now we can sign JWT using `jws.Sign(token, opt)` that will modify the input token and append the signature to its list.
Keep in mind that for signing, the PublicKey is not  used at all so can be erased from the Options if desired.
```go
var token = jwt.NewToken()
//Set the payload
jws.Sign(token, opt)
//In case to perform multiple signatures
jws.Sign(token, opt2)
//...
```

##Verify
If you must verify an incoming JWT, The procedure is quite similar. Alike in the sign step you didn't need to provide the PublicKey, here, you don't have to give a private key (which is obvious if someone has issued this JWT to you).
The `jws.Verify(token, opt)` will look for the signature in the token which has the SignID that matches with opt. If there is only one signature, then the verification will be done using that one. In other situations the verification may fail.
```go
var token = jwt.NewToken()
token.Unmarshal(serializedToken)
if err := jws.Verify(token, opt); err != nil {
   //Discard token because it could had been altered or come from an untrusted origin.
}
```