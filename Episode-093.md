## Title: Is TBAC the Future? Gluu, SGNL & Strata Weigh In

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Atul Tulshibagwale](https://www.linkedin.com/in/tulshi/), Co_Founder, CTO [SGNL](https://sgnl.ai)
* Guest: [Gerry Gebel](), VP Product & Standards at [Strata Identity](https://strata.io)

* [Linkedin Event](https://www.linkedin.com/events/episode93-istbacthefuture-gluu-7298771437576691712/theater/)
* [Youtube Video](https://www.youtube.com/live/b0wQn1A4ytU?feature=shared)

## Description 

TBAC is a new access control model that leverages the rich context encoded in tokens, such as JWTs, to make dynamic, fine-grained access decisions. Unlike existing models like RBAC, ABAC, or ReBAC, which rely on roles, attributes, or relationships, TBAC evaluates access based on the information embedded in a bundle of tokens, providing unparalleled flexibility and contextual awareness. 

But is a new access control model needed? Is TBAC a re-hashing of other access control models, like ABAC or PBAC? Can tokens contain the context necessary to make decisions without access to other data sources? Could enterprises implement "Zero Standing Priviledge" using a TBAC approach? 

In this episode of Identerati Office Hours, three of the leaders in modern enterprise identity will discuss the merits of TBAC and the arguments for and against the approach.

## Homework 

* [Introducing Token-Based Access Control (TBAC)](https://www.linkedin.com/pulse/introducing-token-based-access-control-tbac-mike-schwartz-c2h3c/?trackingId=W0YVwRqhT%2FOHmeiF7gE7cw%3D%3D)

* [Token Based Acces Control: Part II](https://www.linkedin.com/pulse/part-two-tbac-token-based-access-control-how-mike-schwartz-dkjec/?trackingId=nJfBRlO%2FRteJsImdU3VheQ%3D%3D)

### Past Episodes 

* Episode 4 with Gerry Gebel and David Brossard : [Authz Renaissance: Why now](https://github.com/GluuFederation/identerati-office-hours/wiki/Episode-004:-04%E2%80%9009%E2%80%902024-Authz-Renaissance:-Why-now)
* Episode 44 with Atul Tulshibagwale: [Securing identity and context in microservices](https://github.com/GluuFederation/identerati-office-hours/wiki/Episode-044:-09%E2%80%9003%E2%80%902024-Securing-identity-and-context-in-microservices)

## Takeaways 

* ⚡ TBAC is not new per se... we've been making policies based on the contents of tokens in many existing ecosystems. 
* ⚡ Are tokens input to policy? It's a little circular, because you also need policies to issue the tokens in the first place. 
* ⚡ There are many types of tokens, and transaction tokens perhaps just increase the heavy cognitive load already on developers. Transaction tokens are just one of many tokens that might be input to policy. And a developer might need to handle a bunch of transaction tokens to grant access to a resource. 
* ⚡ From a governance perspective we want to manage and report on who can do what. But a bundle of tokens implicitly identifies a number of different entities--person, workload, organization. Isn't "who can do what" always a subset of the larger policies an enterprise must define and manage? 
* ⚡ Authzen defines how you can send a PARC request (principal, action, resource, context). But it doesn't provide any guidance on what goes in that request. In TBAC, we send a bundle of tokens as the Princiipal--if you want to know who is requesting access, see the signed assertions by a trusted issuer. 

## Livestream Audio Archive

[Will be Here](.)
