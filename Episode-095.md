## Title: The Intersection of SPIFFIE and JWTs

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Eli Nesterov](https://www.linkedin.com/in/elinesterov), Co-founder and CTO of [SPIRL](https://www.spirl.com/)

* [Linkedin Event](.)
* [Youtube Video](.)

## Description 

Relying on data in claims for authorization is a dangerous path. Because of header size limitations (and settings on proxies, LBs, and firewalls), it leads to storing too much data and very sad outages with intermittent behavior. Then, it leads to data encoding schemes and more “fun.” 

I like the simplicity and decoupling of autnN and authz systems. This is what SPIFFE forces you to do. You can build authZ for your infrastructure by relying on SPIFFE IDs and making low-latency authorization decisions. When you need more information about SPIFFE ID, you can always call the centralized service to get more data or use it for authz decisions (depending on your model). The latter adds a bit of latency but has proven to work pretty well at large scale at Google, ByteDance, Netflix, etc.

## Homework 

* [TBD](.)


## Takeaways 

TBD

## Livestream Audio Archive

[Will be Here](.)