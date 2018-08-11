# Token Signing

When you want to transfer information between two endpoints, exits the danger that the information inside the token could be modified unintentionally. 

For this purpose, a digital signature or MAC is required.

## Algorithms

There are three different ways you can perform this within this library: 
* **HMAC using SHA-256/384/512:** This is a very basic way of assuring the data integrity of a JWT but also a very extended one. You will require a secret key that should only be known by you and the people you want to verify this token. Keep in mind that, as this is uses one key, those who knows the key will be able not only to verify this token, but also to modify it. **It's encouraged that the key were at least 128bits (16B) long**.
* **RSA using SHA-256/384/512:** This is a more secure way to perform a digital signature. The signer will create a key pair (with a minimum length of 2048 bits) The private key and the public key. As their names indicates, the private key must be kept secret and be used to sign the token. The public key can be known by anyone and is used to verify that the token has been signed with the private key. **The keys must be stored in ASN.1 PKCS#1 DER format**.
* **Elliptic Curves P256, P384 and P521 with SHA-256/384/512:** This is also an asymmetric digital signature algorithm. The signer will choose a curve and generate a key pair. The procedure is similar to RSA: Sign with the private key and Verify with the public key. **The keys must be stored in ASN.1 DER format**.

## Workflow:
1. Choose the way you want your tokens signed by creating an jws.Options. Include here the algorithm to be used, the key used to sign and the key used to verify and include additional information, such as the 'kid' field, to give hints of who has performed that signature, on header.
2. Create a JWT and populate the payload.
3. Sign using the jws.Sign method parsing the JWT and the options you want to use.
4. If you want to perform multiple signatures, Sign the JWT again using different options.
6. Choose a serialization for your token. If there is only one signature, you can choose between the compact serialization or the Flat JSON serialization. If there is one or more, you can always choose the General JSON serialization. If the information is not critical at all, you can send the token unsigned.
7. Transmit the serialization to the endpoint, store it as a cookie or in the file system.

## Examples:

### Signatures for a JWT.

This example has the only purpose to show what info is inside each field inside the signature in General JSON serialization.
```go
j.Signatures = []jwt.Signature{
		jwt.Signature{
			Header: map[string]interface{}{
				"alg": "HS256",
				"kid": "expeditor.com",
			}, Protected: "this is the header below with a HS256 signature",
			Signature: "this is the payload with a HS256 signature",
		}, jwt.Signature{
			Header: map[string]interface{}{
				"alg": "EC521",
				"kid": "somebody-you-can-trust",
			},
			Protected: "this is the header below with a EC521 signature",
			Signature: "this is the payload with a EC521 signature",
		},
	}```