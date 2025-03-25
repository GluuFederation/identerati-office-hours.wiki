
* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Aaron Parecki](https://www.linkedin.com/in/aaronparecki/), Identity Standards Architect at Okta [Okta](https://okta.com)

### Channels

* [Linkedin Event](https://www.linkedin.com/events/episode015-oauthfirstpartynativ7190822302723235840/theater/)
* [Youtube Video](https://www.youtube.com/live/2snTFRFsAs8?si=Q56cD466vkYBmF4C)

## Description

Discussion of two emerging OAuth Specs: First Party Native Authentication and Global Token Revocation.

## Homework 

* [OAuth 2.0 for First-Party Native Applications](https://datatracker.ietf.org/doc/draft-parecki-oauth-first-party-apps/)
* [Global Token Revocation](https://datatracker.ietf.org/doc/draft-parecki-oauth-global-token-revocation/)
* [Security Event Tokens](https://www.rfc-editor.org/rfc/rfc8417.html)
* [Subject Identifiers for Security Event Tokens](https://www.rfc-editor.org/rfc/rfc9493.html) 
* Expired [OAuth 2 Client ID Scheme](https://datatracker.ietf.org/doc/draft-looker-oauth-client-id-scheme/)
* [OpenID Continuous Access Evaluation Profile Draft](https://openid.net/specs/openid-caep-specification-1_0.html)
* [Token Status List](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-status-list-02)

## Takeaways 

* Mobile developers need a way to implement multi-step authentication workflows without redirecting to a browser. Not because using the brower is bad--for example Google uses the browser for their Gmail mobile app. But many developers just don't want to do it--they really want a back-channel authn flow. First Party Native Authn uses a new endpoint--the Authz Challenge Endpoint--which offers a kind of backchannel code flow. The spec introduces a device_state, which is like a pre-authentication session id. If authn is successful, a code is returned. And then the code is presented at the token endpoint--the same as in a browser code flow. 

* The token endpoint could return an access token, id_token or both. The spec doesn't say of course. Also, there is special interest in passkey authn using first party mobile Auth. We should ask [Tim Capelli](https://www.linkedin.com/in/timcappalli/) of Okta about this on the IOH Livestream on Tue. June 11. 

* Global Token Revocation was something that companies were already doing to address account takeover. It differs from other specs because it's not a user initiated logout, it's an organization initiated logout. The OpenID CAEP protocol might inform about an account takeover event, and then someone invokes the Global Token Revocation endpoint at the AS to actually do something about it. 

* Requires refresh token revocation. Access token revocation is optional, and can be tricky if JWT tokens are used. There are a few ways to expire tokens.  The `jti` claim is a unique identifier for the JWT, so one could publish a list of all revoked `jti`'s. There is also a draft for Token Status List that defines a more concise solution.

## Screenshots

![first-party-request](https://github.com/GluuFederation/identerati-office-hours/assets/3717101/08104289-57cf-48c5-a35d-08835dda9a0a)
![revoke-request](https://github.com/GluuFederation/identerati-office-hours/assets/3717101/dfb63154-367f-4091-bbfa-34e68a5ad464)
![chain-trust-device](https://github.com/GluuFederation/identerati-office-hours/assets/3717101/a651bb83-854d-4e64-85e8-0659950b8494)

## Questions

### First Party Native Authn
* Why was a new code flow needed without the browser? 
* What is the current state? Any new drafts? Feedback from OAuth WG members? 

### Global Token Revocation

* What about revoking Client Credential Grant tokens? URI requires some way to reference a client by URI? 
* This spec adds OP metadata `global_token_revocation_endpoint`. Why not suggest a scope for protection like `global_token_revocation_allowed`?

## Livestream Audio Archive

[Here](https://drive.google.com/file/d/1RR8VyxbvP3AN16Ng1p29o5jtcVYWT_6T/view?usp=drive_link)