## Title: Proof of Continuity: From Capabilities to Continuous Authority

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Nicola Gallo](https://www.linkedin.com/in/nicolagallo83), Co-founder / CTO at [Nitro Agility](https://www.nitroagility.com/) 

## Channels

* [Linkedin Event](https://www.linkedin.com/events/7482496181831507968)
* [Youtube Video](https://www.youtube.com/live/Td1H-hYhPcg)
* [Short](.)

## Description

In distributed systems and AI agent workflows, the next executor may not yet exist—so identity-based delegation cannot fully explain why a later action remains authorized. Proof of Continuity introduces a temporal authorization model in which each execution step must be causally linked to the previous one, while authority can only narrow as it crosses services, queues, agents, and application domains. We will explore how translation, enforcement, and trust policies can govern these transitions and prevent authority from silently expanding across heterogeneous systems.

## Homework

* WhitePaper [Proof-of-Continuity: A Temporal Model for Authority Propagation in Distributed Systems and AI Agents](https://arxiv.org/abs/2607.08906)
* Linkedin Post [Cloud-native AI agent security](https://www.linkedin.com/posts/nicolagallo83_cloud-native-ai-agent-security-imagine-activity-7482347743152353281-VJgP)
* [Why PIC](https://www.pic-protocol.org/why-pic/)

## Takeaways

* ⚡ Possessing a token proves control, not causality. Proof-of-Continuity adds the missing temporal question: Is this action a valid continuation of the authority that initiated the execution?

* ⚡ Authority must only shrink as execution progresses. Every hop must prove its relationship to the previous hop, and permissions removed earlier cannot be recombined or restored later.

* ⚡ Continuity solves the “unknown next executor” problem. Instead of delegating authority to a future workload that may not yet exist, the successor proves its connection to the execution’s past.

* ⚡ Lineage prevents an agent from combining unrelated tokens—or using its own ambient privileges—to turn one authorized task into a different, more powerful action.  This is particularly important for AI agents holding multiple authority sources. 

* ⚡ The paper defines a security invariant, not yet a complete protocol. Practical adoption still requires cryptographic relationship proofs, revocation, branching execution, cross-domain semantic translation, and integration profiles for OAuth/JWT systems.

#### Diagrams from Episode

[208-diagrams-from-gallo.pdf](https://github.com/user-attachments/files/30090886/208-diagrams-from-gallo.pdf)

#### Equations
* <img width="835" height="218" alt="208-1" src="https://github.com/user-attachments/assets/6ade8cb7-23fe-4fb6-90d0-9da54871a992" />

* 
<img width="1336" height="287" alt="208-2" src="https://github.com/user-attachments/assets/fc59ea0c-4e95-41bc-bc1f-a389fee3abde" />

* 
<img width="1075" height="412" alt="208-3" src="https://github.com/user-attachments/assets/fa965b94-b66e-43a8-b684-de80378d6433" />


## Livestream Archive

* [Audio](https://drive.google.com/file/d/1hvkbxGiE9Puxi9cvLR0j22F60XmCfnYH/view?usp=drive_link)
* [Transcript](https://github.com/user-attachments/files/30094776/episode-208_-proof-of-continuity_-from-capabilities-to-continuous-authority-Jul-16-2026-restream.txt)
[episode-208_-proof-of-continuity_-from-capabilities-to-continuous-authority-Jul-16-2026-restream.txt](https://github.com/user-attachments/files/30094776/episode-208_-proof-of-continuity_-from-capabilities-to-continuous-authority-Jul-16-2026-restream.txt)
