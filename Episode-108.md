## Title: The Many Faces of Delegated Authorization

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [George Fletcher](https://www.linkedin.com/in/gffletch/), Identerati at [Capital One](http://www.capitalone.com/)
* Co-Guest: [Jen Schreiber](https://www.linkedin.com/in/jischr), Sr Software Engineer, Identity at [Workday](http://www.workday.com/) 

#### Channels
* [Linkedin Event](https://www.linkedin.com/events/episode108-themanyfacesofdelega7312595393303703552/theater/)
* [Youtube Video](https://www.youtube.com/watch?v=F2BUjjhwQCc)

## Description 

Delegated Authorization has been around for a long time. 

🔑 OAuth is about one entity (usually a human) delegating authority to another entity (usually software) regarding resources owned by the first entity.  

🤝 User Managed Access (UMA) addressed what became known as “Alice to Bob sharing.”  

But with the rise of AI agents, another key use case has come to the forefront: the “on-behalf-of” model, where one entity delegates the authority for another entity to act as a fiduciary of the first. ⚠️ Much less work has been done within the industry to address this pattern. 

In an world where the AI agents (🤖, 🤖 , 🤖 ...) might outnumber the humans, what models will we need to enable trusted delegation? 

## Homework 

* [What Agentic Software Really Means: It’s Not Autonomy, It’s Delegation](https://gluu.co/agentic-mike), blog

* Linkedin Post (Feb-2024): [𝗔𝗿𝗲 𝗗𝗲𝗹𝗲𝗴𝗮𝘁𝗶𝗼𝗻 𝗮𝗻𝗱 𝗢𝗻-𝗯𝗲𝗵𝗮𝗹𝗳-𝗼𝗳 𝘁𝘄𝗼 𝘀𝗶𝗱𝗲𝘀 𝗼𝗳 𝘁𝗵𝗲 𝘀𝗮𝗺𝗲 𝘂𝘀𝗲 𝗰𝗮𝘀𝗲?](https://www.linkedin.com/posts/gffletch_delegation-oauth-onbehalfof-activity-7296621439502200833-XRTz?utm_source=share&utm_medium=member_desktop&rcm=ACoAAAArUy4Bb5Ha4b5n1mmyBhevew7nxXkSV14)

* Linkedin Article (Apr-2025): [Delegating Your Personas: As-Known-As Delegation](https://www.linkedin.com/pulse/delegating-your-personas-as-known-as-delegation-jen-schreiber-59ubc)

* Linkedin Thread (Feb-2024): [Some thoughts on how to obtain an on-behalf-of token.](https://www.linkedin.com/posts/gffletch_onbehalfof-oauth-delegation-activity-7300155778294845441-qAkr?utm_source=share&utm_medium=member_desktop&rcm=ACoAAAArUy4Bb5Ha4b5n1mmyBhevew7nxXkSV14)

* Linkedin Article (Mar-2024): [What Might an On-Behalf Of Token Look Like](https://www.linkedin.com/posts/gffletch_delegatedauthorization-authorization-onbehalfof-activity-7310722987354193920-Zxk4?utm_source=share&utm_medium=member_desktop&rcm=ACoAAAArUy4Bb5Ha4b5n1mmyBhevew7nxXkSV14)

* Early Slides [Delegated Authorization](https://github.com/user-attachments/files/19523425/2025.OSW.Delegated.Authorization.pdf)

## Takeaways 

* ⚡ Net-net, we're really far away from solving federated delegation. It's not clear what protocols are needed, to obtain what tokens, to input to what policy, defined by what schema, or what claim-to-schema mapping. So the good news, it's there are a lot of known unknowns. But of course there are also unkown-unknowns too.

* ⚡ UMA "Alice to Bob" sharing (i.e. Alice gives Bob access to her photos)--even this is not really widely possible today. Delegating access to an agent or fiduciary would be even harder. 

* ⚡ The current token exchange process defined by "OAuth Identity and Authorization Chaining Across Domains" is convenient for a limited use case, but pretty inadequate for delegation. The two domains would still need to agree on the taxonomy of the tokens, i.e. the claims and the values of the JSON payload. I still think a bundle of Transaction Tokens, each representing a distinct delegation, could collectively capture a series of delegations. But the designers of transaction tokens unanimously don't like this idea.

* ⚡ Bespoke solutions are the typical current workaround. But this leaves gaps in audit logs, inconsistent applications, and difficulty scaling. 

### oauth chaining Diagram

![oauth-identity-chaining](https://github.com/user-attachments/assets/5f2c7aae-d21f-4632-8cd5-ca63345832fc)


### authzen Diagram

![authzen](https://github.com/user-attachments/assets/2eff8eb8-27fd-478a-96ea-7056990c589b)

## Livestream Audio Archive

[here](https://drive.google.com/file/d/1DsTWCb9s2kl-jGh8_gZJJdMY9fyxb5Lk/view?usp=drive_link)