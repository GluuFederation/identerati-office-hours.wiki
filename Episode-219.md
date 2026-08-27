## Title: Agentgateway: Keep Infrastructure Out of Your AI Agents

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Christian Posta](https://www.linkedin.com/in/ceposta/), Field CTO, [Solo.io](https://solo.io)

## Channels

* [Linkedin Event](https://www.linkedin.com/events/7497757034411634688)
* [Youtube Video](https://www.youtube.com/live/o4jcSuO2JNs)

## Description 

The [Linux Foundation Agentic AI Foundation](https://aaif.io/) (AAIF) recently accepted the [agentgateway](https://www.solo.io/products/agentgateway) open source project as the fourth project alongside MCP (spec), AGENTS.md, and Goose. Conceptually, an agentgateway is similar to an API gateway with some specific optimizations: handling of request body, multiplexing, and advancements in identity/authorization mechanisms. Is an agentgateway critical for AI agentic governance and control in enterprises?

## Homework 

* [agentgateway Github](https://github.com/agentgateway/agentgateway)
* [Enterprise MCP gateway security in practice with agentgateway](https://aaif.io/blog/enterprise-mcp-gateway-security-in-practice-with-agentgateway)
* [What Is an Agent Gateway, and Why Does Agentic AI Need One?](https://www.kubermatic.com/blog/what-is-an-agent-gateway/)
* Linkedin Post[Credential Vault Animation](https://www.linkedin.com/posts/ceposta_credentials-vault-security-share-7487737108825288704-g6Dc)

## Takeaways 

* ⚡ You can’t govern what you can’t see. agentgateway first provides observability; authorization, quotas, tracing, and other controls follow.

* ⚡ agentgateway is CEL-native, Cedar-compatible but not Cedar-integrated. CEL makes sense for gateway expressions and transformations. For HTTP, connect Cedar through ext_authz. For MCP, implement a Cedar-backed ExtMcp policy processor. The latter is particularly compelling because it gives Cedar access to the MCP arguments that agentgateway deliberately withholds from native request-time RBAC.

* ⚡ agentgateway provides a way to use services that require credentials by vaulting them, on the theory that at least in the gateway, we can better protect them. 

* ⚡ An agent gateway is infrastructure, not a security panacea. Zero Trust still requires enforcement throughout the stack—not one giant trusted gateway.

## Livestream Audio Archive

* [audio](https://drive.google.com/file/d/1T8qGDk9eWD72YOkSG6QYFaWwpvL9flbR/view?usp=drive_link)
* [Transcript](https://github.com/user-attachments/files/31533684/episode-219_-agentgateway_-keep-infrastructure-out-of-your-ai-agents-Aug-27-2026-restream.txt)
