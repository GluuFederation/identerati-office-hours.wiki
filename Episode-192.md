## Title: Intent-Based Authorization in AI Agents

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Andres Aguiar](https://www.linkedin.com/in/aaguiar/), Okta/Auth0 Director of Product for the FGA portfolio

## Channels

* [Linkedin Event](https://www.linkedin.com/events/7452827983079264256)
* [Youtube Video](https://www.youtube.com/live/_UO74-Gqb6I)
* [Short](https://youtube.com/shorts/XQRwLS2QEcQ?si=0P7VhsuzZ7pz1pM-)

## Description 

As autonomous agents become more capable, the coarse-grained permission model inherited from OAuth is showing its limits. This piece examines why scope-based authorization—designed for human-driven apps—breaks down when applied to AI agents operating across dynamic, context-sensitive tasks. Drawing on ideas presented by Okta's Andres Aguiar, it explores a shift toward intent-based authorization: a framework where agents earn permissions based on the specific context of what they're doing, not a blanket list of pre-approved capabilities. The result is a more secure, adaptive model that lets agents be genuinely useful without accumulating excessive access.

## Homework 

* Reimagining authorization for autonomous AI agents through intent-based, fine-grained, and dynamic access control strategies.

* MCP Dev Summit Slides [From Scopes To Intent Reimagining Authorization for Autonomous Agents](https://hosted-files.sched.co/mcpdevsummitna26/88/MCP%20Dev%20Summit%20North%20America%20-%20%20From%20Scopes%20To%20Intent.pdf?_gl=1*p5aohv*_gcl_au*MTk2ODQzNDI3Mi4xNzc2NzEwNDU4*FPAU*MTk2ODQzNDI3Mi4xNzc2NzEwNDU4)

## Takeaways 

* ⚡  OAuth scopes are insufficient for agentic identity and have limited use for authorization--or worse, they're dangerous. 

* ⚡ Intent-based authorization is really about runtime attenuation of authority. The intent helps justify why the capability align with the mission the human approved. 

* ⚡ Prompt injection turns authorization into a runtime governance problem. Andres’ demo shows an agent tricked into sending an email, highlighting why authorization policies must constrain actions beyond simple API permissions.

* ⚡ Intent inference is “not a solved problem. Enterprises should combine mission awareness with containment strategies that dynamically limit what tools an agents can use.

* ⚡ The biggest near-term blocker may be infrastructure, not AI. Before companies can safely deploy agents, they need APIs and MCP servers with proper fine-grained authorization, dynamic token handling, and policy-aware runtimes—capabilities many enterprise systems still lack today. 

## Livestream Audio Archive

[here](https://drive.google.com/file/d/1LnJF5OGlarJW8P_swk9WQlQBYMOn8pzj)