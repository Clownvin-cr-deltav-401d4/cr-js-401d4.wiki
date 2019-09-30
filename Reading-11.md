Securing passwords link didn't work, but essentially, NEVER store passwords as plain text. Store them as results of a hash, with some added salt ;) You want to make sure to use a strong hashing algorithm(not md5, or sha), and hash it more than once.

JWT stands for Json Web Token, and defines a method for securely transmitting JSON information. "This information can be verified and trusted because it is digitally signed. JWTs can be signed using a secret (with the HMAC algorithm) or a public/private key pair using RSA or ECDSA."
Instead of focusing on encryption, signed tokens can be used to verify the integrity of the data, not hide the data. Signed tokens are good for Authorization and transmitting secure information.  
A JWT has a header, which contains the token type and the signing algorithm. A JWT also has a payload, which contains the "claims", or information that has been sent to the server by the client.There are three types of claims, registered, public, private.
* Registered claims are predefined claims which are not mandatory but recommended, to provide a set of useful, interoperable claims.
* Public claims are claims that can be defined at will by those using JWTs.
* Private claims are the custom claims created to share information between parties that agree on using them and are neither registered or public claims.

Finally, a JWT has a signature, which is used to verify that the message has remained unchanged from it's journey to it's destination.
