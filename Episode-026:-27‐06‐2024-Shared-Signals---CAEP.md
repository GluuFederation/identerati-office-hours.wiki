## Title: Shared Signals / CAEP

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Shayne Miel](https://www.linkedin.com/in/shaynemiel/), Principal Engineer, [Cisco](https://cisco.com)
* Co-Host: [Mike Kiser](https://www.linkedin.com/in/mike-kiser/), Director of Strategy and Standards, [Sailpoint](https://sailpoint.com)

[Linkedin Event](https://www.linkedin.com/events/sharedsignals-caep7200903786519814144/)

## Description

Shared Signals wants to limit the damage of compromised accounts used from one website to gain access to accounts on another website. CAEP uses the Shared Signals event framework to defines some typical events: Session Revoked, Credential Change, Assurance Level Change, Device Compliance Change, Session Established. What's the current state of Shared Singals and CAEP? What are the enterprise use cases? What are the lessons learned from the "big IDP" space implementing this standard? 

## Homework 

* [OIDF WG Share Signals](https://openid.net/wg/sharedsignals/)
* [CAEP 1.0 - Implementer's Draft](https://openid.net/specs/openid-sharedsignals-framework-1_0.html)

## Takeaways 

* Enterprises have many data silos that contain information about a person. Each data sources may be authoratative for certain user claims. It's desirable for enterprises to create a "master data record" for a person joins data from these disparate silos, prioritizing data from authoritative sources, eliminating duplicate accounts, and "cleaning" (or transforming) data as necessary. 

* [Radiant Logic](https://www.radiantlogic.com/) is an enterprise tool that accomplishes this using very productive tools to create a common schema defining the authorative sources, and to implement synchronization rules to keep the data current. The result is a virtualized view of identity data across the enterprise that can provide accurate information about users to IDM, IAM and IGA infrastructure. How to do this without Radiant Logic is unclear... probably involves writing a custom purpose-built solution. 

* Even with new modes of authn and authz--for example sending user claims in a JWT v. publishing user claims in LDAP--having a master user record can improve the quality of authoritzation decisions by providing the right information at the right time. 

* It may be easier to create a virtualized view of identity data, cleaned and de-duplicated, then it is to convince data owners to fix their data. Or it may not be possible for the stream of data to normalize their data. Many enterprises can benefit from this approach, and having a single view of a user entity can drive down costs for IDM, IAM and IGA infrastructure deployments. 

![iam-building-blocks ](https://github.com/GluuFederation/identerati-office-hours/assets/3717101/46a0f69b-4168-4dc1-a88d-8fc115c79912)
_(Diagram Mike showed in the episode)_

## Livestream Audio Archive

[Will be Here](.)
