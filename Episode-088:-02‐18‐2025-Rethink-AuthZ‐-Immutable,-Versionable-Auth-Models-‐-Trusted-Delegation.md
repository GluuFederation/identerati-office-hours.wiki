## Title: : Rethink AuthZ: Immutable, Versionable Auth* Models & Trusted Statements

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Nicola Gallo](https://www.linkedin.com/in/nicolagallo83), Co-founder / CTO at [Nitro Agility](https://www.nitroagility.com/) 
* Guest: [Antonio Radesca](https://www.linkedin.com/in/antonioradesca/), CTO at [Nitro Agility](https://www.nitroagility.com/)

### Channels

* [Linkedin Live](https://www.linkedin.com/events/episode88-authz-immutable-versi7286903454273355776/theater/) 
* [Youtube Live](https://www.youtube.com/live/k6DZQ_GzWmg?si=466VxYYsUHMSHLZ0)

## Description 

ZTAuth* rethinks authorization onboarding with Immutable, Versionable, and Transferable Auth* Models. It introduces a new concept of trusted layer, implemented through Trusted Statements (Trusted Elevation and Trusted Delegation) and following Zero Trust principles. This solution was originally designed to address the challenges of disconnected systems in distributed environments, following the CAP theorem principles. It enables eventual consistency onboarding and later evolved into a more solid framework, this to enable companies to govern both policies and trusted statements.

ZTAuth* also provides a way to rethink the solution to the Confused Deputy Problem and enables a new approach to risk management, based on immutable authorization contexts. It works in cases where an authentication token is missing, relying on implied trust, such as
REM (Registered Electronic Mail). 

In this livestream, we will talk about ZTAuth* and how it is implemented in Permguard. We will also see why systems like this make enterprises think again about authorization. The goal is to start a discussion on how this broader approach can help other solutions and, hopefully, create interest in taking key ideas and working on a common standard.

## Homework 

* [ZTAuth* Identity Actor Model Specification](https://github.com/ztauthstar/ztauthstar-specs/blob/main/identity-actor-mode-spec/01/identity_actor_model_spec_01.md)
* [ZTAuth Medium Page](https://medium.com/ztauth)
* [Permguard Authz API Docs](https://www.permguard.com/docs/0.1/authorization-api/authorization-api/)
* [Permguard Github Page](https://github.com/permguard/permguard)

## Diagrams from Episode 


**Diagram 1**

* ![slide-1](https://github.com/user-attachments/assets/d6e926aa-23dc-4755-a388-eb3f85ed3297)

**Diagram 2**

* ![slide-2](https://github.com/user-attachments/assets/df247314-5067-4a3f-a6f8-bb972eb06db1)


## Takeaways 

* ⚡ Written in Go, Permguard is a new cloud native authorization infrastructure that can even run as a standalone, disconnected container. It uses a git-like protocol to get eventual consistency in its policy store.  

* ⚡ The ZTAuth* approach tries to solve some of the complexity around delegation, which is very hard if you have a series of delegation rules that enable someone to do something on someone else's behalf. 

* ⚡ LLMs can help to analyze authz policies and authz decision data, and the application of this ML technology has a lot of potential commercial value, especially with regard to risk management. 

* ⚡ Permguard has an innovative design around policy integrity. The product uses a git-like replication mechanism for policies, which can produce important information about "what changed". 

## Livestream Audio Archive

[here](https://drive.google.com/file/d/1ITom81blTpL_8Jal2A8Y1vcxVgNODPfi/view?usp=drive_link)
