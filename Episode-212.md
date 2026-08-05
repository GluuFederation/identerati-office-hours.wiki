## Title: MCP Auth Grows Up: Inside the 2026-07-28 Spec

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Ayesha Dissanayaka](https://www.linkedin.com/in/ayeshadissanayaka/), Associate Director / Architect [WSO2](https://wso2.com)

## Channels

* [Linkedin Event](https://www.linkedin.com/events/7487965434458152960)
* [Youtube Video](https://www.youtube.com/live/BCribpdAq_Y?si=53ZMnNs5wvM1fJIB)
* [Short](https://youtube.com/shorts/OJqxMqa0Qxk)

## Description 

Fresh off 2026-07-28 MCP spec release, there's no better time to zoom in on MCP authorization. This session focuses on how auth has grown up in the new spec. Authorization now sits cleanly on OAuth 2.1 and OpenID Connect, with hardened issuer and token validation, plus cleaner client registration and a stable Enterprise-Managed Authorization extension that eases the repeated consent prompts in enterprise deployments. From there we get honest about what is still unsolved, where agent and human identity blur, how least privilege holds up in a stateless world, and what identity teams should migrate first.

## Homework 

* MCP SDK betas for 2026-07-28 to see how the new spec lands in the SDKs. - https://blog.modelcontextprotocol.io/posts/sdk-betas-2026-07-28/

* Why MCP Security Matters: The New Attack Surface of Agentic AI for the threat framing behind why auth matters here. - https://medium.com/@ayshsandu/why-mcp-security-matters-the-new-attack-surface-of-agentic-ai-9fd3bd2aec92

* The Evolution of MCP Auth: Every Spec, Every Lesson, 2024-11-05 to 2026-07-28 for the full arc of how the authorization model got here. - https://medium.com/@ayshsandu/the-evolution-of-mcp-auth-every-spec-every-lesson-2024-11-05-2026-07-28-draft-e3f165a12fdb

* [New MCP specification addresses the main barrier to enterprise adoption](https://arstechnica.com/ai/2026/07/with-a-stateless-makeover-new-mcp-spec-targets-enterprise-scale/)

## Takeaways

* ⚡ CIMD enables stateless client onboarding, but identifies a software class—not an individual agent instance.
* ⚡ The new iss check reduces mix-up attacks, but protection depends on authorization servers actually returning it.
* ⚡ Declaring application_type: native prevents CLI and desktop clients from being rejected for using localhost callbacks. 
* ⚡ Stateless MCP removes fragile session binding, but host identity and instance-level revocation remain unfinished.

## Livestream Archive

* [Audio](https://drive.google.com/file/d/1UHXWtb9o1M0FZibeGErhPE5y-Z9AgunS/view?usp=drive_link)
* [Transcript](https://github.com/user-attachments/files/30711883/episode-212_-mcp-auth-grows-up_-inside-the-2026-07-28-spec-Aug-04-2026-restream.txt)

