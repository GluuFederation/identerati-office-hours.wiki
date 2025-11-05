## Title: Agentic Access: OAuth Gets You In, Zero Trust Keeps You Safe

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Nick Taylor](https://www.linkedin.com/in/nickytonline/), Developer Advocate [Pomerium](https://www.pomerium.com/)

## Channels

* [Linkedin Event](https://www.linkedin.com/events/episode150-agenticaccess-oauthg7383545506729422848/theater/)
* [Youtube Video](https://www.youtube.com/live/1sF3KzFQ4fQ?si=bWupn1hoo6ufILe5)

## Description 

AI agents are no longer speculative—they’re querying APIs, rewriting records, and chaining tools via protocols like MCP (Model Context Protocol). The latest MCP spec requires OAuth 2.1 and Resource Indicators (RFC 8707), strengthening identity security while leaving authorization up to the implementer. But OAuth alone can’t enforce what an agent does after login—or whether it should act at all.

## Homework 

* https://github.com/pomerium/pomerium
* https://www.pomerium.com/docs/capabilities/native-ssh-access 
* https://www.pomerium.com/docs/capabilities/mcp

## Takeaways 

* ⚡ Pomerium in Roman times was the core of the city, the safest place. Pomerium is emulating this as a combined Web-MCP proxy which defines a kind of internal safe place.

* ⚡ Pomerium can be used as an internal SSO service--i.e. it is "identity aware". Although it relies on external OpenID Providers for identity (like Google or Entra), it keeps a local Pomerium session. You should register the Pomerium front channel logout URI with your upstream IDP to get SLO to the Pomerium protected websites. 

* ⚡ The Pomerium proxy uses OPA for authz. There are some basic policy authoring tools, but for more complex policies, you dive into Rego. 

* ⚡ The proxy is an important place to enforce policy--a proxy shouldn't forward a obviously unauthorized request. But isn't the true spirit of Zero Trust that the proxy shouldn't be trusted? For example, what about a service that is two hops downstream from the proxy in a microservice deployment? But as "inconceivable" has different meanings in the Princess Bride, "Zero Trust" is not exactly fixed either. 

## Livestream Audio Archive

[here](https://drive.google.com/file/d/16w1tA6fSd9CL-UcYHUV0n8oZwxmBO3op/view?usp=drive_link)

basically we can talk about zero trust in general, and I can talk about how we're securing mcp, and we can also touch on native ssh access with zero trust baked in (no client)