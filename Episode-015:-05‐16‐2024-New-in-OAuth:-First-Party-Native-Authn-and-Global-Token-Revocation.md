
* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Aaron Parecki](https://www.linkedin.com/in/aaronparecki/), Identity Standards Architect at Okta [Okta](https://okta.com)

[Linkedin Event](https://www.linkedin.com/events/episode015-oauthfirstpartynativ7190822302723235840/theater/)

## Description

Discussion of two emerging OAuth Specs: First Party Native Authentication and Global Token Revocation.


## Homework 

* [OAuth 2.0 for First-Party Native Applications](https://www.ietf.org/archive/id/draft-parecki-oauth-first-party-native-apps-00.html)
* [Global Token Revocation](https://www.ietf.org/archive/id/draft-parecki-oauth-global-token-revocation-03.html)
* [Security Event Tokens](https://www.rfc-editor.org/rfc/rfc8417.html)
* [Subject Identifiers for Security Event Tokens](https://www.rfc-editor.org/rfc/rfc9493.html) 
* [OAuth 2 Client ID Scheme](https://www.ietf.org/archive/id/draft-looker-oauth-client-id-scheme-00.html)
* [OpenID Continuous Access Evaluation Profile](https://openid.net/specs/openid-caep-specification-1_0.html)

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

[Will Be Here](.)