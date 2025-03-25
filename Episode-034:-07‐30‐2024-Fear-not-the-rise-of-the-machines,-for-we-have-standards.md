## Title: Fear not the rise of the machines, for we have standards

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Pieter Kasselman](https://www.linkedin.com/in/pieter-kasselman-0259862), Principal Program Manager [Microsoft](https://microsoft.com)
* Co-Host: [Evan Gilman](https://www.linkedin.com/in/evan2645/), Co-founder of [SPIRL](https://spirl.com)

### Channels

* [Linkedin Event](https://www.linkedin.com/events/episode34-fearnottheriseofthema7211844959417556993/theater/)
* [Youtube Video](https://www.youtube.com/live/OwCilbqYJF4?si=Sy5pwYsLi_Ja4xgI)

## Description

Machine identities have been proliferating, outnumbering human identities by a considerable margin. Despite often having far more privilege than humans, they remain under governed relative to user identities. In this episode we will discuss the drivers behind this rise in  machine identities and the work happening in standards working groups like the Workload Identity in Multi-System Environments (WIMSE) and OAuth working groups that will help make these environments safer and more secure.

## Homework 

* [Identity Is Not Just For Humans](https://devblogs.microsoft.com/identity/identity-is-not-just-for-humans/)
* [Machine Identity Building Blocks](https://devblogs.microsoft.com/identity/machine_identity_building_bocks/)
* IETF Draft: [Workload Identity in a Multi System Environment (WIMSE)](https://datatracker.ietf.org/wg/wimse/about/)
    * The goal of the WIMSE working group is to identify, articulate, and bridge the gaps and ambiguities in workload identity problems and define solutions across a diverse set of platforms and deployments, building on various protocols used in workload environments.


## Takeaways 

* A SPIFFIE URI is a way to identify a workload, like `spiffe://example.org/serviceA`. It can be carried in different kinds of credentials, for example, "X509v3 Subject Alternative Name" or the `sub` claim of a JWT. Or maybe even the `entityID` of a SAML assertion. 

* SPIFFIE and the [OAuth 2.0 Attestation-Based Client Authentication IETF draft](https://datatracker.ietf.org/doc/draft-ietf-oauth-attestation-based-client-auth/) serve a similar purpose: to provide a stable self-asserted identify for the workload that is registering. Not mentioned in the episode, but FIDO "Make Credential" also does this with more default privacy. 

* Workloads can assert identity during OAuth dynamic client registration ("DCR"). For example see [The Use of Attestation in OAuth 2.0 Dynamic Client Registration IETF draft](https://datatracker.ietf.org/doc/draft-tschofenig-oauth-attested-dclient-reg/). 

* During DCR, a client may also present a software statement assertion ("SSA"), mentioned in [section 2.3](https://www.rfc-editor.org/rfc/rfc7591.html#section-2.3) of RFC 7591: OAuth 2.0 Dynamic Client Registration Protocol, to convey trust (i.e. authorization) and audit metadata to a workload.

## Livestream Audio Archive

[here](https://drive.google.com/file/d/1cfkVNkkWz-dUbDRijyI29PKT4Id7ea_s/view?usp=drive_link)