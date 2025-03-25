## Title: Enhancing User Experience in First Party Native Applications

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Godwin Amila](https://www.linkedin.com/in/godwin-amila/), Associate Director / Solutions Architect, [WSO2](https://wso2.com/)
* Co-Host: [Rifaat Shekh-Yusef](https://www.linkedin.com/in/rifaat-shekh-yusef-438905/), Director of Engineering - Identity & Cybersecurity Consulting, [EY](https://www.ey.com/)

### Channels

* [Linkedin Event](https://www.linkedin.com/events/enhancinguserexperienceinfirstp7204933521268785153/theater/)
* [Youtube Video](https://www.youtube.com/live/lPZB4qIDIRk?si=pa3cKVlI8Sv4LW1h)

## Description

In native mobile applications, authentication often involves redirecting users to an external browser to complete the login process. This approach disrupts the seamless user experience that mobile app users expect. It is essential to have a standardized approach to authentication in first-party mobile applications to ensure both security and user experience are optimized

## Homework 

* [Enhancing User Experience in First Party Native Applications](https://medium.com/@godwinamila/enhancing-user-experience-in-first-party-native-applications-7aa6b724da40)
* [Janssen Project "Mobile DPoP / FIDO" wiki page](https://github.com/JanssenProject/jans/wiki/Mobile-DPoP-FIDO-Authn) and [Jans Chip Android Project](https://github.com/JanssenProject/jans/tree/main/demos/jans-chip/android)
* [Draft OAuth 2.0 for First-Party Native Applications](https://www.ietf.org/archive/id/draft-parecki-oauth-first-party-native-apps-00.html) 

#### See Also

* [Episode 15: New in OAuth: First Party Native Authn and Global Token Revocation](https://gluu.co/ioh-wiki-15)
* [The Use of Attestation in OAuth 2.0 Dynamic Client Registration](https://www.ietf.org/archive/id/draft-tschofenig-oauth-attested-dclient-reg-00.html)

## Diagrams from the Episode

![first-party-authn](https://github.com/GluuFederation/identerati-office-hours/assets/3717101/5de428ef-f620-42cf-8314-2d5de1b63fea)

![topology-first-party-native-auth](https://github.com/GluuFederation/identerati-office-hours/assets/3717101/0f0ce064-50c6-4380-821c-9cb076768fa2)


## Takeaways 

* The First Party Native Authn draft is the answer to mobile app developers' request for "backchannel" authentication that doesn't risk popping the end user into a browser flow.

* Reasons to use First Party Native Authn: (1) peer-reviewed protocol developed by security experts; (2) ability to centralize some business logic without impacting app interface; (3) availability of standard libraries in various programming languages; (4) developer productivity; 

* OAuth Authorization Sever ("AS") may want to prevent open dynamic registration for clients that have access to this first party native authn flow, or restrict access for DCR without a valid [software statement JWT](https://datatracker.ietf.org/doc/html/rfc7591#section-2.3). As there is no new grant type (the `code` grant type is used at the token endpoint), to restrict access to the `authz_challenge` endpoint it may need to be OAuth protected, requiring an access token with a certain scope.

* If you like this spec, make sure to make your support known by posting on the OAuth email list when a call for adoption happens, which might be sometime soon after the July IETF meeting in Vancouver. Also, callout to implementors to share their experience with the spec. 

## Livestream Audio Archive

[Here](https://drive.google.com/file/d/1_SLyXIBlM3vlqdtdqw9NV9nenY2dG9hm/view?usp=sharing)
