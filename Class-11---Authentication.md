### Basic Auth  
* HTTP Header field: `Authorization: Basic id:password`  
* Does not require cookies, session identifiers, or login pages.  
* No confidentiality of credentials, base64 encrypted, but not hashed or anything else.  
  
### JSON Web Tokens  
* JSON object  
* Digitally signed  
* can use the public/private key pair  
* Good for authorization and information exchange  
* `xxxxx.yyyyy.zzzzz` (Header, payload, signature)

