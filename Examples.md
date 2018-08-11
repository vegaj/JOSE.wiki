#Examples
These examples can be found inside the test files.

## Signatures for a JWT.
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