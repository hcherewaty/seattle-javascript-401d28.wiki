# Terminology

## Roles

**Third-Party Application: Client**
* Client is defined as the application attempting to access the user's account.  Permission must first be given by the user.
**API: Resource Server**
* Resource server = API server used to access the user's info.
**Authorization Server**
* The server which provides an interface where a user can approve or deny the request.  In the cast of small implementations, the API and authorization servers may be the same.  Larger implementations/large scale deployments often have separate components for each.
**User: Resource Owner**
* The person who is giving access to a part of their account.

## To create an app:
Before beginning the OAuth process, apps must be registered.  To do so, provide basic info such as app name, website, logo, etc.  Additionally, a redirect URI must also be registered.

**Redirect URIs**
HTTP redirect URIs must be protected with TLS security so that the service only redirects to an URI beginning with 'https'.  By doing so, tokens are not able to be intercepted during the authorization process.

## Client ID & Secret
These are provided upon registering an app.  Client ID is considered public and will be used to build login URLs/included in JS source code.  **Client secret must remain confidential**.

## Authorization
First step:  authorization from user.  There are several grant types for different cases:
* Authorization Code
* Password
* Client Credentials
* Implicit


