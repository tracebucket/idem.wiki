Welcome to the idem wiki!

OAuth 2.0 is an open authorization protocol which enables applications(or services) to access each other's data. OAuth 2.0 can be used either to create an application that can read user data from another application, or an application that enables other applications to access its user data. Oauth2 consists of the following components
 - User / Resource Owner – an entity capable of granting access to a protected resource.
 - Resource Server – server hosting the protected resources, capable of accepting and responding to protected resource requests using access token. 
 - Client – An application making requests to protected resources on behalf of the owner. It can be a web app server, a mobile app, or a client side (e.g. javascript) application.
 - Authorization Server – Server issuing access tokens to client after successfully authentication the resource owner and obtaining authorization.

[[images/oauth2.png]]

The sequence of interactions are like

1. Client redirects user to the authorization server. User login and approve client access to the resource. 
2. Authorization server redirects back to client with the access code. 
3. Client exchange the access code with an access token from the authorization server. 
4. Client uses the access token to invoke API’s on a micro service. 
5. Each micro service is free to interpret the scopes in the token. 


