# What is a JWT?

JWT stands for JSON Web Token and is an open standard; meaning that _"it defines a compact and self-contained way for securely transmitting information between parties as a JSON object"_, according to jwt.io.  What makes this information verifiable and trustable is it's digital signature.  JWTs are either signed via a secret (using HMAC algorithm) or a public/private key pair (using ESA or ECDSA).

## When to use

* Authorization - most common.
* Information Exchange

## Structure
**Compact form:**  
* Header:  consists of two parts (typically):  type of token (JWT) and the signing algorithm used.  Ex:  `{
  "alg": "HS256",
  "typ": "JWT"
}` . This JSON is Base64Url encoded to form the first part of the JWT.
* Payload:  contains claims; meaning, statements about an entity (usually a user) and additional data.  Types of claims:  registered, public, private.  Ex:  `{
  "sub": "1234567890",
  "name": "John Doe",
  "admin": true
}` . Payload is then Base64Url encoded to form the second part of the JWT.
* Signature:  Signature is formed by taking the encoded header, encoded payload, secret, and algorithm from header to sign.  Ex:  `HMACSHA256(
  base64UrlEncode(header) + "." +
  base64UrlEncode(payload),
  secret)` . The signature verifies that the message was not changed in route and when  a token is signed with a private key, this signature also verifies that the sender of the JWT is who they say they are.
(these 3 parts are separated by dots)

Example:  `xxxxx.yyyyy.zzzzz`

## How do they work?
Upon successful authentication, JWTs are returned.  From jwt.io: _"Whenever the user wants to access a protected route or resource, the user agent should send the JWT, typically in the Authorization header using the Bearer schema. The content of the header should look like the following:"_

`Authorization: Bearer <token>`

_"This can be, in certain cases, a stateless authorization mechanism. The server's protected routes will check for a valid JWT in the Authorization header, and if it's present, the user will be allowed to access protected resources. If the JWT contains the necessary data, the need to query the database for certain operations may be reduced, though this may not always be the case._

_If the token is sent in the Authorization header, Cross-Origin Resource Sharing (CORS) won't be an issue as it doesn't use cookies."_

Steps on how a JWT is obtained and used to access API or other resources (from jwt.io):

_1.  The application or client requests authorization to the authorization server. This is performed through one of the different authorization flows. For example, a typical OpenID Connect compliant web application will go through the /oauth/authorize endpoint using the authorization code flow._
_2.  When the authorization is granted, the authorization server returns an access token to the application._
_3.  The application uses the access token to access a protected resource (like an API)._