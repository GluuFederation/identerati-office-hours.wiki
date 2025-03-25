## Title: No things in IGA: Considering non-human account management

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest:  [André Koot](https://www.linkedin.com/in/meneer), IAM Strategist, [SonicBee](https://www.sonicbee.eu/)
* Co-Host: [Senthil Chandrasekaran](https://www.linkedin.com/in/techproductmanagement/), Salesforce Senior Manager--Security Engineering / Product Management

### Channels

* [Linkedin Event](https://www.linkedin.com/events/episode32-nothingsiniga7211833102048841730/theater/)
* [Youtube Video](https://www.youtube.com/live/S6-cddbziT0?si=1l9w2Elg18bqA6w0)

## Description

Often vendors suggest our customers to manage things--robotic process automation (RPA), service accounts, etc--in an IGA system. Naaahh, that's not how you manage those type of accounts! 

## Homework 

* Blog: [Governance of things – II](https://www.sonicbee.eu/governance-of-things-ii/)
* IdPro Article: [Introduction to Privileged Access Management](https://bok.idpro.org/article/id/101/)
* [SGNL](https://sgnl.ai/) Blog: [Access Risks of Non-Human Identities](https://sgnl.ai/2024/07/access-risks-of-non-human-identities) by [Atul T](https://www.linkedin.com/in/tulshi/)
[Identifying stakeholders in access governance](https://www.sonicbee.eu/identifying-stakeholders-in-access-governance/)
* [NIST SP 800-207 Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)

## Takeaways 

* Traditional RBAC models were not designed to handle non person users. Enterprises should not use the Join-Move-Leave lifecycle to manage access for non-person entities. Password rotation doesn't apply to service accounts--it is preferable to use asynchronous authentication anyway. 

* Andre suggests a new lifecycle for non person entity access governance: Create - Provision - Authenticate - Manage/Maintain - Deprovision Access ? 

* Rather then blanket role based permissions, we should move to "just-in-time access", granted to authorize a specific task, upon successful evaluation of relevant policies. To accomplish this, application developers need to externalize policies, and infrastructure products (e.g. API gateways) need to support delegating authorization. 

* Each instance of a machines should register a unqiue public key used for subsequent authentication. This is essential to audit all the actions performed by a person using a specific software instance. Both FIDO and OAuth offer mechanisms for cryptographic registration.


## Livestream Audio Archive

[here](https://drive.google.com/file/d/15x3z-cmJHJXTlHBb-bJo9imlazsF5-ZJ/view?usp=drive_link)

## Artwork

![machine-identity](https://github.com/user-attachments/assets/80b137d8-df3e-47f0-b814-9fd7beedb549)


***


![CIS 2018 - What makes OpenID client software good_](https://github.com/user-attachments/assets/c650d048-1c4b-4b9b-81ad-70b05f7eaaaa)

