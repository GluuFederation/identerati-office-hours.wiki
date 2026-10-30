## Title: Who Let the Agents In? IGA and the Agent Gateway

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Nov Rosenman](https://www.linkedin.com/in/novrosenman/),  IT Infrastructure & Cloud Engineer at [Monday.com](https://monday.com)

## Channels

* [Linkedin Event](https://www.linkedin.com/events/7515263280278339584)
* [Youtube Video](https://www.youtube.com/live/KH_E71E9W58?si=HOUp_4CYkRbc4oAj)

## Description

AI agents use MCP tools to take actions, but broad credentials and prompt injection can turn those actions into security risks. We’ll explore how an MCP gateway identifies the agent and the person it acts for, authorizes each tool call, protects credentials, and records what happened. We’ll also cover tool tampering, injection checks, human approval for high-risk actions, and where to deploy the gateway.

## Homework

* [MCP specification 2026-07-28, Authorization](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization) Read for: resource-bound tokens, the ban on passing tokens through, the stateless transport and per-request headers that make gateways practical, the client-credentials and Enterprise-Managed Authorization extensions.

* [NSA Cybersecurity Information Sheet, "Model Context Protocol (MCP): Security Design Considerations for AI-Driven Automation"](https://www.nsa.gov/Portals/75/documents/Cybersecurity/CSI_MCP_SECURITY.pdf). Released on May 20, 2026 by the NSA's Artificial Intelligence Security Center, it is the clearest statement of the agent-specific risks: trust boundaries, dynamic tool invocation, implicit trust, token lifecycle, human approval. 

* [OWASP MCP Top 10](https://owasp.org/www-project-mcp-top-10/). Read for: tool poisoning, scope creep, token mismanagement, intent-flow subversion, shadow servers, missing audit. The talk maps each gateway function to the items it closes.

* [Linkedin Post](https://www.linkedin.com/posts/novrosenman_iam-agentidentity-mcp-share-7518690689635975168-kv1f)

## Takeaways

* ⚡ Start with the agents that pose the most risk. Prioritizes agents that write production code over harmless chat assistants. When an agent starts taking consequential actions, track its activity and identify its owner.

* ⚡ The gateway becomes critical runtime infrastructure. A provisioning delay may be tolerable; a gateway outage stops agents from working. Gateways must be highly availability alongside policies controlling which agents can use which tools.

* ⚡ Authorizing a tool isn’t enough—its arguments matter. Permission to read a database may need limits on the source or columns accessed.

* ⚡ AI-generated policies still need human accountability. AI can help develop policies, but the person managing the agent or approving its policy must stand behind the result. You can’t blame the agent for the policy it created.

## Livestream Archive

* [Audio](.)
* [Transcript](.)
