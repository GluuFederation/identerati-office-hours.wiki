## Title: Trust Before Runtime: Authority at Action Time


* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Katerina Kalimeri](https://www.linkedin.com/in/katerinakalimeri/), Director, Cyber Security 

## Channels

* [Linkedin Event](https://www.linkedin.com/events/7512622905105588225)
* [Youtube Video](https://www.youtube.com/live/dFxzbqJQt6g)
* [Short](https://youtube.com/shorts/v8QxSxrEGLgV)

## Description

AI agent security requires three distinct controls: approve before runtime, verify at runtime, and authorize at action time. We’ll explore how agent registries, workload identity, runtime attestation and delegated authorization fit together—and why a trusted agent can still be unauthorized. Cross-industry examples will show how to tighten authority for consequential actions and record who asked, which agent acted, under whose authority and what happened.

## Homework

* [CSA Agentic Agent Registry Specification v1](https://labs.cloudsecurityalliance.org/agentic/agentic-agent-registry-specification-v1/)
* [RFC 8693 — OAuth 2.0 Token Exchange](https://www.rfc-editor.org/rfc/rfc8693.html)
* [OpenID AuthZEN — Authorization API 1.0](https://openid.net/specs/authorization-api-1_0.html)

## Takeaways

* ⚡ Trust does not automatically confer authority. Establishing which agent is running is separate from deciding whether it may perform a particular action on a resource under current conditions.

* ⚡ Agent registries perform a similar role to federations, for example the OBIE "Directory" of banks and payment processors. 

* ⚡ Delegation should preserve accountability and limit authority. For agents acting on behalf of humans, retain the human’s business authority and give the agent bounded delegation. Easier said then done, but that's the goal. 

* ⚡ Authorization depends on trusted, sufficiently fresh context. A claim’s presence does not make it trustworthy; its source matters. Ensure suspensions, revocations, and emergency risk changes reach PDP's quickly.

* ⚡ Evidence must connect permission to execution and outcome. Recording an authorization decision does not prove an action occurred. Accountability requires correlated evidence of who delegated authority, which agent acted, which policy version applied, and what was actually committed.

## Livestream Archive

* [Audio](https://drive.google.com/file/d/1s6aflZrLrthrlOd5-i4-gfvfVvWIwi1K/view?usp=sharing)
* [Transcript](https://github.com/user-attachments/files/34999684/episode-237_-trust-before-runtime_-authority-at-action-time-Nov-17-2026-restream.txt)


