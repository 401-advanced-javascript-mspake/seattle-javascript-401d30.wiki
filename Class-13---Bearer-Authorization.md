### Json Web Tokens  
Three components: header.payload.signature  
It can be encrypted, signed, or both.  
Useful for authorization and information exchange  
* **Header** - Typically consists of two components, the type (jwt) and the signing algorithm  
    i.e: `{
       "alg": "HS256",
       "typ": "JWT"
     }`
* **Payload** - The claims. Claims can be registered, public, or private  
* **Signature** - `signingAlgorithm(
  encodedHeader + "." +
  encodedPayload,
  secret)`
