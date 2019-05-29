### OAuth 2   
#### Authorization  
Grant types:  
* Authorization Code  
* Password  
* Client credentials  
* Implicit  
  
End result of any approach is the gaining of an Access Token.  
  
Single page apps and mobile/native apps can't guarantee the confidentiality of a client secret, and so no secret is used in those instances.  
  
**Differences from OAuth 1**  
* Authentication and Signatures - Requires HTTPS   
* User Experience and Alternative Authorization Flows - Better for mobile and native.  
* Performance at Scale - Better separation of concerns, scales better.  