## Title: Apache Fortress ANSI RBAC with OpenLDAP

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest:  [Shawn McKinney](https://www.linkedin.com/in/shawn-mckinney-5238672), Software Architect at [Symas Corporation](https://symas.com)
* Co-Host: [Nate Klingenstein](https://www.linkedin.com/in/nklingenstein/), Sr. Systems Engineer at The Johns Hopkins University

### Channels

* [Linkedin Event](https://www.linkedin.com/events/episode48-apachefortress-ansirb7234777975236263937/theater/)
* [Youtube Video](https://www.youtube.com/live/6r2zvN7BTlQ?si=5rZhZKrT6QGcMDPB)

## Description 

RBAC is battle tested. Its properties and limitations are well understood. It aligns perfectly with existing enterprise security governance tools. Join us for a deep dive into Apache Fortress, a Java framework which implements ANSI RBAC and leverages OpenLDAP for persistence. In this livestream, we'll explore the architecture of Apache Fortress and discuss how enterprises can use it develop applications that align with centralized access management controls. And we'll consider RBAC's history: what have we learned?

## Homework 

* [Fortress Home](https://directory.apache.org/fortress/)

* [Role-based access control Wikipedia](https://en.wikipedia.org/wiki/Role-based_access_control)

## Takeaways 

* RBAC provides a base level of authorization utility for organizations. Yes, enterprises also need non-role policies! But RBAC is a foundational part of enterprise access control.

* "Was this person authorized at this time?"  More contextual access control mechanisms cannot definitively answer this question.  RBAC systems that tightly implement the ANSI spec reliably produce evidence that a person had the right roles at the time of access.

* An "BAC" that doesn't have a specification is an aspiration. Where is the ABAC spec? So is ABAC really a spec at all. Cedar is well specified. Does that mean that Cedar-based access control should be called Ce-BAC? 

* You still need enterprice IAG tools to manage enterprise roles (i.e. to avoid role explostion) and for certification--make sure the right people are in those roles, or RBAC is useless!

## Livestream Audio Archive

[here](https://drive.google.com/file/d/1grhj1dfAng2bYclcwVLG-0anHSOjAQ85/view?usp=drive_link)
