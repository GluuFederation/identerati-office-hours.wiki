## Title: Multi-layer authz? Yes please! 

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Omri Gazitt](https://www.linkedin.com/in/ogazitt), Co-founder / CEO at [Aserto](https://www.aserto.com/)
* Co-Host: [Nicholas Hunt](https://www.linkedin.com/in/nicholas-hunt-cissp-ccsp-90515087/), Founder / Chief Identity Officer at [HatSec](https://www.hatsec.com/)

### Channels

* [Linkedin Event](https://www.linkedin.com/events/multi-layerauthz-yesplease7227046187084750850/theater/)
* [Youtube Video](https://www.youtube.com/live/DFNTdU5GscE?si=eMmTDGb-JU27JU8c)

## Description

* Q: Where should you enforce your authorization policy?
* A: Everywhere you can!

There are four common scenarios and enforcement points for a defense-in-depth strategy:
* ⚡ during the authentication ceremony
* ⚡ in the resource server
* ⚡ at the API gateway
* ⚡ in service-to-service communication

## Homework 

* Aserto blog: [Where should I enforce my authorization policy?](https://www.aserto.com/blog/where-should-i-enforce-my-authorization-policy)

## Takeaways 

* Lock the front door, and all the doors behind it! Zero Trust! Zero Standing Privilege. That's the direction enterprises are headed. 

* Agreed: authz is everywhere and we need to externalize policies. If PDPs are everywhere, we can't have 100 different PDP ways to do everythying. We need standard ways to express policies, standard ways to query for authorization, and standard ways to log security events.  

* A "stateful" PDP retains some form of memory or state between policy evaluations. A "stateless" PDP evaluates based on the current input, without reference to past decisions or data. The former is better for large cloud PDPs, the latter is better to embed in a web or mobile application. 

* The PDP audit log is a gold mine for forensic analysis. Without it, most application developers don't consistently log security decisions. And given that 94% have broken access control accord to OWASP, that makes it hard to respond to a breach.

## Livestream Audio Archive

[here](https://drive.google.com/file/d/1Sj6Id9LFRuCcEH1x9bekCk9HEOQ59iZ3/view?usp=sharing)