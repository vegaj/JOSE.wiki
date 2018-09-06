# Serialize your token.

Once you have your jwt with the data you want to send and its signatures you can serialize it so you can transmit it to someone or store and be able to recover it back later. Since the JSON Web Encryption is not implemented at the moment, this section will be only applicable to JSON Web Signatures.

There are three different ways to serialize your token:

## JWS Compact serialization
If your token has only one signature or none, you can use this serialization which is the fastest and lighter. The token will be sliced in three parts: the header, the payload and the signature (optional). Each one is base64urlencoded and concatenated with a dot. These tokens shows this final form:

```<HEADER>.<PAYLOAD>.<SIGNATURE>```
such as

```  
     eyJ0eXAiOiJKV1QiLA0KICJhbGciOiJIUzI1NiJ9
     .
     eyJpc3MiOiJqb2UiLA0KICJleHAiOjEzMDA4MTkzODAsDQogImh0dHA6Ly9leGFt
     cGxlLmNvbS9pc19yb290Ijp0cnVlfQ
     .
     dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk
```

## General JWS JSON serialization.
If you have multiple signatures for a token, this serialization has the form of a regular JSON object. The object will contain these fields:
* payload: as a nested JSON object.
* signatures: is a list of Signature objects.

The signature objects are made by:
* header: a dictionary that might contains elements described [here.](https://tools.ietf.org/html/rfc7515#section-4)
* protected: using the same configuration described in header, this is the signature of it.
* signature: The signature of the JOSE header and the payload with the configuration inside of header.

So this could be an example of a JSON serialization:
```JS
{
"payload": "<url64-encoded-payload>",
"header": "<url64-encoded-header>",
"signatures": [
   {
   "header": {"alg": "ES256", "kid":"es-signature-id"},
   "protected" : "<url64-encoding-of-header>",
   "signature": "<signature-of-payload-and-headers>"
   },
   {
   "header": {"alg": "RS256", "kid":"rsa-signature-id"},
   "protected" : "<url64-encoding-of-header>",
   "signature": "<signature-of-payload-and-headers>"
   }
]
}
```

## Flattened Serialization
This follows the JSON version, but is optimized for a single signature.
See [this](https://tools.ietf.org/html/rfc7515#section-7.2.2) for more details.

Here is an example:
```
{
 "payload":"<payload contents>",
 "protected":"<integrity-protected header contents>",
 "header":<non-integrity-protected header contents>,
 "signature":"<signature contents>"
}
```