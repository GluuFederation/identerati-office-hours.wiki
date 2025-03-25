## Title: Shared Signals / CAEP

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Shayne Miel](https://www.linkedin.com/in/shaynemiel/), Principal Engineer, [Cisco](https://cisco.com)
* Co-Host: [Mike Kiser](https://www.linkedin.com/in/mike-kiser/), Director of Strategy and Standards, [Sailpoint](https://sailpoint.com)

### Channels

* [Linkedin Event](https://www.linkedin.com/events/sharedsignals-caep7200901969790574592/theater/)
* [Youtube Video](https://www.youtube.com/live/e64YiAmGmf4?si=d5v-4CZnnFojHKqc)

## Description

Shared Signals wants to limit the damage of compromised accounts used from one website to gain access to accounts on another website. CAEP uses the Shared Signals event framework to defines some typical events: Session Revoked, Credential Change, Assurance Level Change, Device Compliance Change, Session Established. What's the current state of Shared Singals and CAEP? What are the enterprise use cases? What are the lessons learned from the "big IDP" space implementing this standard? 

## Homework 

* [OIDF WG Share Signals Home Page](https://openid.net/wg/sharedsignals/)
* [CAEP 1.0 - Implementer's Draft](https://openid.net/specs/openid-sharedsignals-framework-1_0.html)
* [OpenID RISC Profile Specification 1.0 - draft 02](https://openid.net/specs/openid-risc-profile-specification-1_0.html)
* [SCIM Profile for Security Event Tokens](https://datatracker.ietf.org/doc/html/draft-ietf-scim-events-06)

## Takeaways 

* No question--improved communication about security events, whether its inter-domain or within the enterpise, can only help improve security. Profiling events using the Shared Signals Framework (**SSF**) can quick-start a solution. 

* The Continuous Access Evaluation Profile (**CAEP**) is an SSF profile that is specific to User authentication. It defines events for: Session Revoked, Token Claims Change, Credential Change, Assurance Level Change, and Device Compliance Change. 

* CAEP is not a panacea. Even if domains start transmitting events, and domains start receiving events, challenges still remain. How will enterprises make sense of this data? How will systems then act on information derived from CAEP events?  How will enterprises govern policies based on new SSF event info? 

* Standardization at the OIDF lowers the bars for applications developer to build SSF/CAEP/RISK features into their software. Sending and receiving events, and agreeing on the schema of those events can perhaps catalyze a new set of tools. But is SSF and CAEP a "build it and they will come" standard? Only time will tell. 

## Livestream Audio Archive

[here](https://drive.google.com/file/d/13Jw5NjsWhf2lNxrmfnrNb0PqQmfTmE1v/view?usp=sharing)
