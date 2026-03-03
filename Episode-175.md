## Title: Secrets Leak! ... Why Do We Have Secrets?

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Dwayne McDaniel](https://www.linkedin.com/in/dwaynemcdaniel), Developer Advocate at [GitGuardian](http://gitguardian.com/)

## Channels

* [Linkedin Event](https://www.linkedin.com/events/7430723094555561984)
* [Youtube Video](https://www.youtube.com/live/cXAN44SW3ek?si=zatL-6R-tjiC4LtN)
* [Short](https://youtube.com/shorts/VOoeAe4TdeU?si=OSEapc_VX-_LvFOi)

## Description 

Secrets were designed for humans logging into systems. But modern software is no longer human-driven. Today, non-human identities (NHIs), such as CI/CD pipelines, cloud workloads, microservices, and now Agentic AI systems, are driving everything, but they still authenticate using long-lived credentials. But why? Let's explore how bad the issue is and what the future can look like, based on new approaches gaining steam

## Homework 

* GitGuardian Blog [Identities Do Not Exist in a Vacuum](https://blog.gitguardian.com/identities-do-not-exist-in-a-vacuum/)
* [The State of Secrets Sprawl 2025](https://nhimg.org/the-state-of-secrets-sprawl-2025)
* Entro Security Blog [What 27 Million NHIs Taught Us About Identity Sprawl, Secret Exposure, and Shadow Access](https://entro.security/blog/takeaways-nhi-secrets-risk-report/)
* CyberArk [2025 State of Machine Identity Security Report](https://www.cyberark.com/state-of-machine-identity-security-report/)

#### Shai Hulud articles
* [Shai Hulud Attacks Persist Through GitHub Actions Vulnerabilities](https://www.aikido.dev/blog/github-actions-incident-shai-hulud-supply-chain-attack)
* [An AI Agent Just Pwned Trivy's 32K-Star Repo via GitHub Actions](https://awesomeagents.ai/news/hackerbot-claw-trivy-github-actions-compromise/)

## Takeaways 

* ⚡ Supply-chain attacks are now “secret-harvesting worms,” not one-off incidents. The Shai-Hulud virus steals credentials, exfiltrates them, reinfects the downstream infrastructure dependency graph, and has mutated to wreak havoc, like wiping Github project stars--which just serves to distract from the real objective of stealing credentials.

* ⚡ Key binding can prevent replayability, but at the expense of developer simplicity. Even if you developers use the new SPIFFIE OAuth token grant, the token would still need proof of possession to prevent replay.

* ⚡ GitGuardian increases visibility, which is essential for enterprisess to govern secrets management. Their recommended first move is inventory: scan repos, CI/CD, secret managers, and even developer machines to find usable credentials (not just high-entropy strings). Governance is defined as: desired state → current state → remediation path, measured by drift and progress, emphasizing remediation workflows rather than hard enforcement gates.

* ⚡ One of the core consistent failures is standing privilege mapped against a specific software identity. Automated decisions to grant access or share information should be driven by claims + context. Yes, software identity is needed for accountability. But the software's claims are the magic input to policy. We need to move away from identity based security ("PARC")--where the principal is the software identity, towards capability based security ("ARC"), where the identity of the software is attested by tokens (e.g. JWTs) signed by trusted issuers, and is part of the context. 

## Livestream Audio Archive

[here](https://drive.google.com/file/d/1iyYRF5fDstGHy80AMloRVQUCxZ_DlypS/view?usp=drive_link)