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
* Signatures: is a list of Signature objects.
