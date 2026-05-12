## Title: Agentic Transaction Tokens

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Ashay Raut](https://www.linkedin.com/in/ashay-r-b06b1647/), Principal Engineer at Amazon

## Channels

* [Linkedin Event](https://www.linkedin.com/events/7430712892343328768)
* [Youtube Video](https://www.youtube.com/live/GbAE49CewYA?si=1IAzCI3EbOpaHEly)
* [Short](https://youtube.com/shorts/PfiXsbVySRM?si=oNZJpwRuKT6r1fJv)


#### Short

* [IOH 174, Ashay Raut: Reduce authz latency for a better user experience!](https://youtube.com/shorts/PfiXsbVySRM?si=oJYsY_RpyB4VINGw)

## Description 
The IETF draft "Transaction Tokens for Agents" proposes an extension to the OAuth Transaction Tokens framework that addresses secure context propagation for autonomous and delegated agent workloads. It introduces actor and principal context fields into short-lived transaction tokens, enabling microservices and API call graphs to both identify the acting agent and the human or system that initiated its actions — improving traceability and authorization granularity in AI agent-driven systems. We’ll unpack real world use cases, how this fits into the evolving OAuth ecosystem, and what this means for developers building secure agentic applications that need fine-grained access control and transparent auditability.

## Homework 

* [Transaction Tokens for Agents](https://www.ietf.org/archive/id/draft-oauth-transaction-tokens-for-agents-00.html)
* [OAuth Transaction Tokens Best Current Practice](https://www.ietf.org/archive/id/draft-oauth-transactiontokens-bcp-01.html)
* OpenId AIIM group presentation [TxTokensForAgents.pdf](https://github.com/user-attachments/files/25531436/TxTokensForAgents.pdf)
* IOH Episode 116 [Replays Rejected: Fortifying Microservices Against Stolen Tokens](https://gluu.co/ioh-116)

![amazon-retail-soa-cloud](https://github.com/user-attachments/assets/4ba85ed9-1885-4605-a46b-dc24ab4c6659)

## Takeaways 

* ⚡ The “large service graph problem” in Service-Oriented Architecture (SOA) refers to the operational, cognitive, and governance complexity that emerges as the number of services and their interdependencies grow non-linearly. Services using OAuth token exchange to obtain a transaction token (or "TrAT" as Atul says...) is an increasingly useful pattern for SOA, especially when software crosses trust boundaries. 

* ⚡ The OAuth TrAT Best Current Practices ("BCP") draft is meant to help guide deployments... much needed as the core TrAT stanadard leaves a lot of details undefined for implementors. 

* ⚡ Transaction Tokens for Agents defines some standard claims to specify the human and agentic actors involved in a transaction. It also may include claims to support encrypted data. 

* ⚡ An enterprise can make many policies based on the contents of one TrAT, issued centrally. But will one TrAT be enough? What if a software has obtained authorization from two diffent business domains? What about information orthogonal to identity, like attestations about the trust worthiness of the hardware platform? 

## Livestream Audio Archive

[here](https://drive.google.com/file/d/1f5-w73DEyagFbMN5VVmaFG97gg1Lwjqp/view?usp=drive_link)