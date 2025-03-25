## Title: Empowering Authorization Through Data

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Eric Anderson](https://www.linkedin.com/in/identityalchemist/), Identity Alchemist
* Co-Host: [Dr. Rogério Rondini](https://www.linkedin.com/in/rrondini/), Senior Manager Digital Identity at [PwC](https://www.pwc.com/) Cybersecurity Forensics & Privacy

### Channels

* [Linkedin Event](https://www.linkedin.com/events/episode25-empoweringauthorizati7204942811723476994/theater/)
* [Youtube Video](https://www.youtube.com/live/5rq_2XHxLJU?si=TuVBUYh3REdNnSFc)

[Linkedin Event](https://www.linkedin.com/events/episode025-empoweringauthorizat7204947965499568128/)

## Description

Authorization decisions are only as good as the data used to make them. An identity data fabric, identity data lake, or master user record pulls data from many sources, which it prioritizes by authoritative ranking by data element. It means that the enterprise has a single, intuitive location to go for data associated with any enterprise "belly button". 

## Homework 

* [Ross Foard](https://www.linkedin.com/in/ross-foard/)'s [DHS Credential Management Overview](https://www.cisa.gov/sites/default/files/cdm_files/FNR_CGB_TRNG_JunWebinarSlides.pdf)
* [ILM Playbook](https://www.idmanagement.gov/playbooks/ilm/)

## Takeaways 

* Enterprises have many data silos that contain information about a person. Each data sources may be authoratative for certain user claims. It's desirable for enterprises to create a "master data record" for a person joins data from these disparate silos, prioritizing data from authoritative sources, eliminating duplicate accounts, and "cleaning" (or transforming) data as necessary. 

* [Radiant Logic](https://www.radiantlogic.com/) is an enterprise tool that accomplishes this using very productive tools to create a common schema defining the authorative sources, and to implement synchronization rules to keep the data current. The result is a virtualized view of identity data across the enterprise that can provide accurate information about users to IDM, IAM and IGA infrastructure. How to do this without Radiant Logic is unclear... probably involves writing a custom purpose-built solution. 

* Even with new modes of authn and authz--for example sending user claims in a JWT v. publishing user claims in LDAP--having a master user record can improve the quality of authoritzation decisions by providing the right information at the right time. 

* It may be easier to create a virtualized view of identity data, cleaned and de-duplicated, then it is to convince data owners to fix their data. Or it may not be possible for the stream of data to normalize their data. Many enterprises can benefit from this approach, and having a single view of a user entity can drive down costs for IDM, IAM and IGA infrastructure deployments. 

![iam-building-blocks ](https://github.com/GluuFederation/identerati-office-hours/assets/3717101/46a0f69b-4168-4dc1-a88d-8fc115c79912)
_(Diagram Mike showed in the episode)_

## Livestream Audio Archive

[here](https://drive.google.com/file/d/15EKfkMwD5LRclZqBDLg2bL6Gn3xECy_s/view?usp=sharing)
