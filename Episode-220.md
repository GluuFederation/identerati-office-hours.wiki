## Title: Not Promises: Attesting What Your AI Agent Is


* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Imran Siddique](https://www.linkedin.com/in/imransiddique1986/), Chief Platform Officer, [OPAQUE Systems](https://www.opaque.co/)

## Channels

* [Linkedin Event](https://www.linkedin.com/events/7497775746959106048)
* [Youtube Video](https://www.youtube.com/live/-tX_YeaxFMc)

## Description 

Identity infrastructure answers who called. Agentic systems must also answer what was actually running. Imran Siddique, Chief Platform Officer at OPAQUE, will show how hardware attestation can verify an agent’s runtime state beyond tokens and audit logs. He’ll cover agentrust-io projects including TRACE, Agent Manifest, and Confidential MCP, plus real failure modes and the work’s direction within the Agentic AI Foundation.

## Homework 

* [TRACE](https://github.com/agentrust-io/trace-spec), the attestation record format. Start with the spec README and the conformance levels.
* [Confidential MCP](https://github.com/agentrust-io/cmcp) — . The most mature running code, and the fastest way to see enforcement rather than description.
* [AgenTrust-IO Project Hub](https://agentrust-io.com) - home to incubate several projects
* [CSA](https://cloudsecurityalliance.org/) Webinar: [The Verifiable Agent Virtual Briefing](https://events.zoom.us/e/view/ZkQndrCWSvS01Vjg2uSSwg/purchase)
* Imran's new book [Architecting at Scale: A Practical Guide to Large-Scale System Design: From Monolith to AI-Native, Beyond Scaling Servers](https://a.co/d/0akEfSSA)

## Takeaways 

* ⚡ Form Imran's perspective, "authorization" decides whether an action is allowed; governance asks whether the agent is behaving as intended over time—and whether you can observe, control, and correct it.
 
* ⚡ Deployment intent is not proof of runtime state. Agent Manifest addresses the “day 1 versus day 30” problem: can you prove the model, policy, and other artifacts running now are what you approved?

* ⚡ Attestation comes in different assurance levels. Software hashes and signatures provide useful evidence, but TPMs and TEEs can provide much stronger guarantees because the governed workload cannot simply rewrite the evidence.

* ⚡ TRACE is evidence, not telemetry. Telemetry can be a firehose; TRACE is intended to preserve the durable facts an auditor or investigator needs to reconstruct what happened.

* ⚡ Proof should bind execution to policy. A TRACE record can identify the model, runtime measurement, policy bundle, data classification and tool activity so a third party can independently verify what actually ran.

* ⚡ Default deny fits agentic systems particularly well. Instead of trying to enumerate everything an unpredictable agent must not do, declare what it may do and deny everything else.

* ⚡ The emerging trust architecture is a chain, not a product. The goal is composable, open infrastructure rather than another monolithic

## Archive

* [audio](https://drive.google.com/file/d/1Bum9eU3qu4oLhfCw830GuA3RRbL5VXna/view?usp=drive_link)
* [transcript](https://github.com/user-attachments/files/31706486/episode-220_-proof.-not-promises_-attesting-what-your-ai-agent-is-Sep-01-2026-restream.txt)
