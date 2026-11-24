## Title: Have you considered "less" privilege?

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Co-Host: [Rohit Khare](https://www.linkedin.com/flagship-web/in/rohitkhare/), Co-Chair OWASP GovOps WG
* Guest: [Rowan Udell](https://www.linkedin.com/in/rowanu/), AWS Cloud Consultant, Author
* Guest: [John Udell](https://www.linkedin.com/flagship-web/in/jon-udell-45915/), Freelance Writer, InfoWorld

## Channels

* [Linkedin Event](https://www.linkedin.com/events/7517715726791614464)
* [Youtube Video](https://www.youtube.com/live/Bf_RDyWu-BY?si=M7_6kiSdLylB9Ins)
* [Rowan Short](https://youtube.com/shorts/bEXs05iIlqI)
* [Jon Short](https://youtube.com/shorts/DrmnG4sk0TU)

## Description

"Least privilege" is something every identity team works towards, but hardly any reach it. Strict implementations backfire: teams get blocked, or work around permissions just to do their jobs. Agents make it even harder, since they might be acting on their own or on behalf of users. I want to talk about a two-tier approach: apply least privilege where it's worth the cost, and "less privilege" everywhere else. That means coarse boundaries, removing unused access, keeping identities to a minimum, and making them visible and tracked. Simple security beats complex security.

## Homework

* [Data perimeters on AWS](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html)
* [Designing Least Privilege AWS IAM Policies for People](https://alsmola.medium.com/designing-least-privilege-aws-iam-policies-for-people-ea4185c8a44b)
* 2026 Version: [TrailTool: CloudTrail for AI Agents](https://engseclabs.com/blog/cloudtrail-for-ai-agents/)
* [Access approvals considered harmful](https://alsmola.medium.com/access-approvals-considered-harmful-f24fa2fe2f87)
* Jon's Agentic Sofware Development Bot: [Bram](https://judell.github.io/bram/)
* Rowan's Book: [The Practical AWS IAM Guide](https://awsiamguide.com/)

## Takeaways

* ⚡ "Less" privilege is a better goal. "Least" is some ideal, probably unattainable state. The import thing is to keep pruning standing permissions for humans. 
* ⚡ Answering “did contractor@company.com update this S3 bucket in the last 30 days?” could mean sifting through terabytes of logs, toiling with custom queries, and correlating role assumptions by hand.
* ⚡ Evidence enables enterprises to create a profile of standing privileges for a human, which can be used to remove standing permissions. However coverage is important--this approach produces no results for systems that don't produce evidence.
* ⚡ Evidence is also useful for validating and/or verifying changes. For example, a policy was updated to $100 max first time purchases in category 3 regions. Does any evidence contradict this policy? 

## Livestream Archive

* [Audio](https://drive.google.com/file/d/1qI7YXcIJH_AWRI6-7wWswt09dA8HS31y)
* [episode-238_-have-you-considered-_less_-privilege_-Nov-19-2026-restream.txt](https://github.com/user-attachments/files/35223871/episode-238_-have-you-considered-_less_-privilege_-Nov-19-2026-restream.txt)

