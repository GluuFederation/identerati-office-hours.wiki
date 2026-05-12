## Title: Bots With Keys: Welcome to AAuth

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* [Dick Hardt](https://www.linkedin.com/in/dickhardt), Founder/CEO [Hellō](https://www.hello.coop/), Previous guest on [IOH-5](https://gluu.co/ioh-5) and [IOH-99](https://gluu.co/ioh-99)

## Channels

* [Linkedin Event](https://www.linkedin.com/events/7439444540756836352)
* [Youtube Video](https://www.youtube.com/live/R2ZtWzU4iTs)
* [Short](https://youtube.com/shorts/WnkglA3O4EA?si=FDNnM2v8KTblz7G8)

## Description 

AAuth (Agent Auth) is a proposed protocol for authenticating AI agents when they access APIs and MCP servers. Instead of relying on a single identity token, agents sign requests and perform a challenge-response flow to obtain authorization tokens bound to their keys. The protocol combines HTTP Message Signatures with JWT token exchange so resource servers, auth servers, and agents can establish trust dynamically. In this episode, we examine how agent identity, delegation, and authorization might work in a world where software agents—not humans—are the primary clients of APIs.

## Homework 

* Github Home: [AAuth](https://github.com/dickhardt/draft-hardt-aauth/blob/main/README.md)
* [How Agent Auth points toward a new approach to agentic security](https://thefocusgrouponline.substack.com/p/dick-hardt-on-mcp-security) article by [Mike Neuenschwander](https://substack.com/@mikespubs) and [Jamie Lewis](https://substack.com/@jml58), 12/8/2025

## Takeaways 

* ⚡ With AAuth, instead of a shared client ID, each agent instance has its own keys and identity, enabling precise, per-agent accountability and stronger security boundaries.

* ⚡ A "Person Server" is a new idea... a service not just for humans--anything can be a person--an organization, an agent, software! 

* ⚡ "Mission Accomplished" -- with the help of the Authorization Server! Whereas OAuth flows require the agent to know the required scopes upfront—agents need a different north star. Enter the "mission" claim, expressed in Markdown (ergonomic syntax on steroids!), links multiple authorization decisions into a coherent narrative, enabling better reasoning about why access is being requested.

* ⚡ Resource-first interaction (v. Authorization Server first...) inverts the classic OAuth flow--kinda like UMA. Agents can start by calling a resource, which then returns requirements for authorization via a signed resource token.

* ⚡ HTTP Message Signatures provide request-level proof-of-possession, which—when combined with key-bound tokens—offers a flexible alternative to mTLS and DPoP, trading some standardization and transport guarantees for lower deployment friction.



## Livestream Audio Archive

[here](https://drive.google.com/file/d/1rICIroZzeqYjL8AYN6sNMpOE_zIWI5Ka/view?usp=drive_link)