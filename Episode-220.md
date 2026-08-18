## Title: Not Promises: Attesting What Your AI Agent Is


* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Imran Siddique](https://www.linkedin.com/in/imransiddique1986/), Chief Platform Officer, [OPAQUE Systems](https://www.opaque.co/)

## Channels

* [Linkedin Event](.)
* [Youtube Video](.)

## Description 

Identity infrastructure answers one question well: who called. Agentic systems need a harder one answered: what was actually running when it called. An agent is not a single artifact. It is a model, a system prompt, a tool roster, memory, delegated credentials, and the code wrapped around all of it, and every one of those can change between the moment you authorize the agent and the moment it acts. Imran Siddique, Chief Platform Officer at OPAQUE, will walk through what the full trust surface of an agent looks like, why tokens and audit logs stop short of covering it, and how hardware attestation lets a third party verify what an agent was without having to trust the operator running it. He will show the open work he leads at agentrust-io: TRACE, a record format for runtime attestation evidence; Agent Manifest, which binds the ten artifacts that define an agent to hardware; and Confidential MCP, a gateway that evaluates Cedar authorization policies on every tool call inside a trusted execution environment. Expect concrete failure modes from shipped code, including a live bypass where fingerprinting a component by its manifest alone let a swapped payload through unchanged, plus where this work is heading inside the Agentic AI Foundation.

## Homework 

* https://github.com/agentrust-io/trace-spec — TRACE, the attestation record format. Start with the spec README and the conformance levels.
* https://github.com/agentrust-io/cmcp — Confidential MCP. The most mature running code, and the fastest way to see enforcement rather than description.
* https://agentrust-io.com/ — project hub, for the audience.

## Takeaways 

* 

## Livestream Audio Archive

[Will be Here](.)