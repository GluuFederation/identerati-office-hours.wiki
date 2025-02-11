## Title: OpenID for Verifiable Credentials Update 

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Kristina Yasuda](https://www.linkedin.com/in/kristinayasuda/), Identity Architect at [SPRIND - Bundesagentur für Sprunginnovationen](https://www.sprind.org/de/)
* Co-Host: [Torsten Lodderstedt](https://www.linkedin.com/in/dr-torsten-lodderstedt/), Digital Identity Architect at [SPRIND - Bundesagentur für Sprunginnovationen](https://www.sprind.org/de/)

[Linkedin Event](https://www.linkedin.com/events/episode86-openidforverifiablecr7280711347556753411/theater/)
[Youtube Video](https://www.youtube.com/live/swhhz-YP-XI?si=dso08heqWS319zHo)

## Description 

OpenID for Verifiable Presentations (OpenID4VP) is an implementers draft specification that defines a mechanism on top of OAuth that enables presentation of Verifiable Credentials (in any format) as Verifiable Presentations. Kristina, Torsten and others have been presenting OpenID4VP at conferences and IIWs for years. Where is it now? What can we expect in 2025? What is the feedback from early adopters? Join us for this discussion, and bring your own questions for two of the spec authors. 

## Homework 

* [OpenID for Verifiable Presentations - draft 23](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html)

## Takeaways 

* Draft 24 is upon us, and the plan is for a stable 1.0 OpenID4VP release in June 2025! After that, no breaking changes -- just enhancements. 

* Hopefully there will be a myriad of RPs, many issuers and a few wallets. People having many wallets on their device is not ideal--they will need to select a wallet, and then select a credential to present. 

* All sorts of credentials will be presented from wallets--not just identity credentials. For example, no identity data is needed to make a payment or access a kiosk.  

* Once a person authenticates, the IDP may have certain requirements around the security of the wallet's private key. If some wallets don't meet these security requirements, the IDP may not want to issue the credential. You could say that the IDP needs to trust the wallet not to lose this credential. To address this, the IDP may require the wallet to produce an "attestation" about the security of the platform. 

* OpenID4VP is only a small portion of the total wallet ecosystem needed for success. The tools and rules we still need as a society to move from federation to a Holder, Verifier, Issuer identity ecosystem are significant. OpenID4VP may be final in June, but this wallet ecosystem is going to take more work.  

## Livestream Audio Archive

[here](https://drive.google.com/file/d/194CEvmiKgA_MTDLykMoixTYAM-XP_5mC/view?usp=drive_link)
