## Cerbos Deep Dive 

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO Gluu
* Guest: [Emre Baran](https://www.linkedin.com/in/emrebaran/), Co-Founder / CEO
* Co-Host: [Brad Tumy](https://www.linkedin.com/in/bradtumy/), Founder Tumy Technology, Host [Identity Heros Podcast](https://open.spotify.com/show/6LARp9SxgMyqp0JhmTqsgt?si=3ba1f1ea455442d6)

### Channels

* [Linkedin Event](https://www.linkedin.com/events/episode010-cerbosdeepdive7189028041644302336/theater/)
* [Youtube Video](https://www.youtube.com/live/7xkr7Le2GFU?si=NVJABGU85hXikJcC)

## Description

[Cerbos](https://www.cerbos.dev/) is a new startup in the authorization space, positioned as an authz technology for developers, product and security teams who prefer YAML over Rego. Like other stateless PDPs that run as a sidecar, Cerbos is super fast. It also has an enterprise control plane which delivers business value for compliance and scale. In this discussion, we'll learn more about Cerbos, where it came from, what its good at, what's unique about it, and where it's headed. 

## Takeaways 

1. Cerbos is focusing on developers--saving them time when writing new applications--avoiding the need to spend time on yet another one-off internal authorization scaffolding. 

2. While other policy formats enable more complexity, Cerbos focuses on one use case which addresses a large swath of the requirements: subject - action - resource: allow | deny. So while other policy expression languages offer more flexibility, this constraint simplifies the life of developers so they don't need to learn another programming language.

3. Although it can run on any platform (even in a Webassembly component), Cerbos has a cloud-native design orientation. A typical deployment model for Cerbos is running as a sidecar next to the application that needs the authz decision. 

4. Cerbos avoids lazy loading, which leads to latency and cache integrity issues. While the policies, config and keys are fetched at startup, Cerbos is stateless, and always returns a decision. This means that application is sending data for policy input, for example a JWT from an OpenID or OAuth server or other application-specific data. 

5. Cerbos has really cool t-shirts.

## Homework 

* [Cerbos Docs](https://docs.cerbos.dev/cerbos/latest/index.html)
* [Business of Open Source Podcast with Alex Olivier](https://www.cerbos.dev/blog/the-business-of-open-source-podcast-from-open-source-to-enterprise-alex-olivier-on-cerbos-evolution)

## Livestream Audio Archive

[Here](https://drive.google.com/file/d/17mJh4p4IigYYmnrFZDcrWdQhS9rsIHB5/view?usp=sharing)