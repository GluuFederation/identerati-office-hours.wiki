## Title: IIW 43 WIMSE Update 

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Pieter Kasselman](https://www.linkedin.com/in/pieter-kasselman-0259862/), VP of Open Standards at [Defakto Security](https://defakto.security/)
* Co-Host: [Yaroslav Rosomakho](https://www.linkedin.com/in/yaroslavrosomakho/), Chief Scientist at ZScaler](https://www.zscaler.com/)

## Channels

* [Linkedin Event](https://www.linkedin.com/events/episode236-5-wimseworkloadident7524146620834299904/theater/)
* [Youtube Video](https://www.youtube.com/live/kAP5HK94C1Y?si=fsncS_p164bz-TPg)

## Description

WIMSE (Workload Identity in Multi-System Environments) addresses the growing challenges of securing non-human identities, including applications, workloads, containers, and AI agents. In this episode, Mike Schwartz, Pieter Kasselman, and Yaroslav Rosomakho discuss the origins and evolution of WIMSE, its relationship with SPIFFE, and the development of open standards for workload identification and authentication.

The conversation explores how dynamic credential provisioning can eliminate the need for bootstrap secrets, why workload identity is fundamental to Zero Trust security, and how existing identity and authorization standards can be applied to Agentic AI. The speakers also discuss emerging requirements around workload authorization, AI agent identity management, and the importance of preparing identity infrastructure for post-quantum cryptography.

## Homework

* [WIMSE – Workload Identity in Multi-System Environments](https://datatracker.ietf.org/wg/wimse/about/) – Explore the purpose of the WIMSE working group, its architecture, workload identifiers, workload identity tokens, and ongoing standardization efforts.

* [SPIFFE – Secure Production Identity Framework for Everyone](https://spiffe.io/) – Understand how SPIFFE provides cryptographically verifiable identities to workloads, how workload attestation works, and how credentials can be provisioned dynamically without relying on bootstrap secrets.

* [IETF Datatracker – WIMSE Working Group Documents](https://datatracker.ietf.org/wg/wimse/documents/) – Review the current WIMSE specifications and drafts. Focus on workload identity identifiers, workload identity tokens, HTTP signature profiles, work proof tokens, and workload identity best practices.

## Takeaways

* ⚡ Non-human identities need stronger governance. Workloads, applications, and containers often have extensive access privileges but historically have not received the same identity management attention as human users.

* ⚡ Eliminate bootstrap secrets through dynamic credentials. Workloads should be able to establish their identity through runtime attestation and receive credentials dynamically, reducing dependency on hard-coded credentials, shared secrets, and the secret-zero problem.

* ⚡ Workload identifiers are a foundational building block. Identifiers must be flexible enough to support everything from short-lived cloud functions to long-running physical servers while providing sufficient structure for security policies and implementations.

* ⚡ Zero Trust requires fine-grained authorization. Identifying a workload is only the first step. Organizations must also ensure that workloads and AI agents can access only the resources and perform only the actions they are authorized to.

* ⚡ Build on existing standards rather than reinventing them. Many emerging AI security challenges can be addressed through existing standards and improved implementations. New specifications should focus on genuine gaps and emerging use cases.

## Livestream Archive

* [Audio](.)
* [Transcript](.)
