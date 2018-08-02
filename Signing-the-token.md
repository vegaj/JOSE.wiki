### Token Signing

When you want to transfer information between two endpoints, exits the danger that the information inside the token could be modified unintentionally. 

For this purpose, a digital signature or MAC is required.

There are three different ways you can perform this within this library: 
* **HMAC using SHA-256/384/512:** This is a very basic way of assuring the data integrity of a JWT but also a very extended one. You will require a secret key that should only be known by you and the people you want to verify this token. Keep in mind that, as this is uses one key, those who knows the key will be able not only to verify this token, but also to modify it. **It's encouraged that the key were at least 128bits (16B) long**.
* **RSA using SHA-256/384/512:** This is a more secure way to perform a digital signature. The signer will create a key pair (with a minimum length of 2048 bits) The private key and the public key. As their names indicates, the private key must be kept secret and be used to sign the token. The public key can be known by anyone and is used to verify that the token has been signed with the private key. **The keys must be stored in ASN.1 PKCS#1 DER format**.
* **Elliptic Curves P256, P384 and P521 with SHA-256/384/512:** This is also an asymmetric digital signature algorithm. The signer will choose a curve and generate a key pair. The procedure is similar to RSA: Sign with the private key and Verify with the public key. **The keys must be stored in ASN.1 DER format**.