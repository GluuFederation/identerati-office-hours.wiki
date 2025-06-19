## Title: Agent Name Service (ANS) Protocol

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Ken Huang](https://www.linkedin.com/in/kenhuang8/), AI and Cybersecurity Expert 

## Channels

* [Linkedin Event](https://www.linkedin.com/events/episode117-agentnameservice-ans7329960344192196608/theater/)
* [Youtube Video](https://www.youtube.com/live/x59V_Wp6AFY?si=DJgkG7kFUT2M0b3C)

## Description 

Developed under the OWASP GenAI Security Project – Agentic Security Initiative, the Agent Name Service (ANS) Protocol has some interesting properties for agent identity and discovery:
* ✅ DNS-inspired universal registry for AI agents
* ✅ PKI-based identity verification (X.509) for trust
* ✅ Capability-aware discovery (find agents by what they do!)
* ✅ Protocol-agnostic design (A2A, MCP, ACP & more)
* ✅ Threat Analysis using MAESTRO Agentic AI Threat Modeling framework

Could a protocol like this provide a path towards building interoperable, trustworthy, and scalable AI ecosystems that can work together seamlessly across platforms and organizations? Join us to find out! 

## Homework 

* White Paper: [Agent Name Service (ANS) for Secure Al Agent Discovery v1.0](https://genai.owasp.org/resource/agent-name-service-ans-for-secure-al-agent-discovery-v1-0/)

* IETF Draft [Capability Attestation Extensions for the Entity Attestation Token (EAT) in Agentic AI Systems](https://datatracker.ietf.org/doc/draft-huang-rats-agentic-eat-cap-attest/)

## Takeaways 

* ⚡ Some kind of Agent Discovery Service is probably needed. But DNS is a security and privacy nightmare. PKI is a nightmare to scale. Is putting these two things together really a good idea? 

* ⚡ Capabilities search is a great idea, but if the registries are federated, it's unclear how this could be accomplished. And what about fuzzy pattern matching, for example "voice authentication" and "speech authentication". 

* ⚡ Why isn't ANS just a DID method? For example: `did:ans:mcp://<ANSName>`? What wouldn't that accomplish? Do we really need the PKI if domains publish their public keys somewhere like on a URL or "on the blockchain"? PKI is warranted for banking... but is it really warranted for Agent Discovery? 

* ⚡ It's unclear what identifer to use for ANSName. Will each protocol (e.g. mcp, a2a) define its own naming convention? Will the names have some kind of built in trust model, for example to delegate authority for a "top level domain"? 

* ⚡ Is a new ANS Server worth the risk of compromise? Just look how much trouble we have with DNS servers getting hacked... and people being hurt because they "trust" DNS. The ANS server is yet another infrastructure with hard-to-detect subtle compromises in the data.

* ⚡ To what extent we can trust the data itself? If "federation" is the answer, what kind of federation? A banking-like multi-party federation where a federation operator vets and certifies the participants? An open federation, like the Web, where anyone can connect who aligns with HTTP messaging? Or will different federations arise in different ecosystems? If so, this is un-DNS-like... DNS is an Internet scale infrastructure. 

### ANSName Screenshot

![ioh-117-ANSName](https://github.com/user-attachments/assets/56030a8f-bf6d-445b-b875-cdb5f111fdf2)

### Sequence Diagram

![ioh-117-sequence](https://github.com/user-attachments/assets/3ab440d4-bb45-4a79-beda-df30edad584b)

## Livestream Audio Archive

[here](https://drive.google.com/file/d/1DJfvvrC2zOLvM22i4lYF_qQJ_wEAkXuu/view?usp=drive_link)