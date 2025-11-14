## KubeCon Live: Taming Kubernetes Access Control

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Lucas Käldström](https://www.linkedin.com/in/luxas/), Kubernetes and cloud native contributor 

## Channels

* [Youtube Video](https://www.youtube.com/live/WspeeQDv0nI?si=phuCUeXWHQPYwRwz)

## Description 

Have you ever struggled writing least-privilege access control policies for Kubernetes? Are you concerned about the wide permissions of installed Helm charts? Do you manage to regularly audit who has access to sensitive resources? How to right-size your RBAC rules semi-automatically, audit who can access sensitive resources, and check whether policy refactors are correct. What is the Kubernetes Conditional Authorization feature? Dynamic Resource Allocation?

Join us for a practical, high-signal discussion, live from KubeCon, to follow-up on Lukas and Micah's 2025 Kubecon session.

## Session

* [Tools and Strategies for Making the Most of Kubernetes Access Control - Lucas Käldström, Upbound & Micah Hausler, AWS](https://kccncna2025.sched.com/event/27FdC/tools-and-strategies-for-making-the-most-of-kubernetes-access-control-lucas-kaldstrom-upbound-micah-hausler-aws) 
* Mike's notes, see Linkedin Comments on [this post](https://www.linkedin.com/feed/update/urn:li:ugcPost:7394757264995385345?commentUrn=urn%3Ali%3Acomment%3A%28ugcPost%3A7394757264995385345%2C7394771571506257920%29&dashCommentUrn=urn%3Ali%3Afsd_comment%3A%287394771571506257920%2Curn%3Ali%3AugcPost%3A7394757264995385345%29)

## Takeaways 

* ⚡ Partial analysis in Cedar is helpful because it can prevent a denial of service attack where the payload is large. It's sort of like database index optimization. For example, before the Rust Cedar engine processes a large entity, it checks metadata conditions first make sure they all pass--no use parsing the large object until it's clearly necessary. 
* ⚡ Kubernetes first supported RBAC, which is useful, but can be limited. For example, you can't make policies about the content of the request, only its metadata.
* ⚡ Kubernetes is exposing more features that will make Cedar more useful, like "Conditional Access" and "Dynamic Resource Allocation". 
* ⚡ Platform engineers can use multiple policy engines for Kubernetes, including CEL, OPA, Cedar and probably OpenFGA. 

## Livestream Audio Archive

[here](https://drive.google.com/file/d/1NpfznxtPWZXjK36_u2-uGj2OlWqr2_Y2/view?usp=drive_link)