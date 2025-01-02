## Title: OAuth Status List and Attestation-Based Client Authentication

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Paul Bastian](https://www.linkedin.com/in/paul-bastian-1970b1195/), Senior Innovation Developer at [Bundesdruckerei-Gruppe](https://www.bundesdruckerei.de/de)
* Co-Host: [Christian Bormann](https://www.linkedin.com/in/christian-bormann/), Senior Expert Emerging Technologies at Bosch Digital

[Linkedin Event](.)

## Description 

In SAML, the `entityID` identifier is used for both IDPs and RPs. But in OpenID Connect, there is no stable identifier for the RP. This has become problematic for verifiable credential presentation. One solution is to enable the client to assert their identity, via an attestation. Oversight? Feature? Either way, it's going to be really helpful! We're going to save a few minutes at the end to talk about a new draft OAuth standard for Status Lists, which is like a more efficient "certificate revocation list" design to revoke JWT tokens. Clients should verify not only the signature, but also the status of the token--just like we check for revocation of X.509 certificates. 

## Homework 

* [Token Status List](https://datatracker.ietf.org/doc/draft-ietf-oauth-status-list/)
* [OAuth 2.0 Attestation-Based Client Authentication](https://datatracker.ietf.org/doc/draft-ietf-oauth-attestation-based-client-auth/)

## Takeaways 

TBD

## Livestream Audio Archive

[Will be Here](.)
