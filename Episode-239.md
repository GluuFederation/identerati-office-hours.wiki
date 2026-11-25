## Title: Making MCP Calls COAZy with AuthZEN

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Alex Olivier](https://www.linkedin.com/in/alexolivier/), Co-founder & CPO [Cerbos](https://www.cerbos.dev/)

## Channels

* [Linkedin Event](https://www.linkedin.com/events/7518055128252375040)
* [Youtube Video](https://www.youtube.com/live/Hvz__x_0s9o)
* [Short](https://youtube.com/shorts/1sNawtAADOk)

## Description

COAZ defines how to turn application operations into AuthZEN authorization requests using declarative mappings of subjects, actions, resources, and context. COAZ-MCP applies that framework to MCP, letting tools declare how their arguments and token claims become fine-grained authorization inputs. The drafts explain how gateways or servers can enforce those decisions, use default mappings, and require multiple approvals for a single tool call.

## Homework

* [Getting Cozy with COAZ: Securing APIs and AI Agents with Standardized Authorization]()
* [COAZ: A Framework for Mapping Information Models to AuthZEN Authorization Requests - Draft 1](https://openid.github.io/authzen/authzen-coaz-framework-1_0.html)
* Article: [COAZ-MCP: COAZ Binding for the Model Context Protocol - Draft 1](https://openid.github.io/authzen/authzen-coaz-mcp-binding-1_0.html) by By Atul Tulshibagwale and Alex Olivier

## Takeaways

* ⚡ COAZ is attempting to bring interoperability to authorization requests beyond the shape of the request, i.e. what values go in the Subject, Action, Resource and Context. 

* ⚡ The goal is to enable tool authors to declare authorization requirements, which could be enforced in the infrastructure. 

* ⚡ Alex reiterates that true agent security requires defense in depth. Authorization should occur at multiple layers: the agent, the IDP (or other token issuers), the sandbox, the fleet substrate, the agent gateways, MCP gateways, MCP servers, downstream applications, the databases and maybe even the kernels (see Cisco OpenAI announcement today--eBPF Nerd alert!).

* ⚡ MCP only defines transport of one token. A collection of independently verifiable tokens to provide richer authorization context will have to figured out later. How will AuthZen map token issuers to token types so they are referenceable in policy? 

* ⚡ Will the mapping + CEL will be too much cognitive load for MCP tool authors? The path to adoption is still unclear, so it's too early to tell. 

## Livestream Archive

* [Audio](https://drive.google.com/file/d/1kaFsoiRdAlC-x8tn9X0F1Fl5JaTx6_v8)
* [Transcript](https://github.com/user-attachments/files/35358549/episode-239_-making-mcp-calls-coazy-with-authzen-Nov-24-2026-restream.txt)


