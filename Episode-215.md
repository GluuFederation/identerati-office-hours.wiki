## Title: Cedar Gets Temporal: Meet Dogwood

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Marc Brooker](https://www.linkedin.com/in/marc-brooker-b431772b/),  VP/Distinguished Engineer at AWS

## Channels

* [Linkedin Event](https://www.linkedin.com/events/7493364396576886784)
* [Youtube Video](https://www.youtube.com/live/v98lD7YmYnk)
* [Short](https://youtube.com/shorts/P5uBWyit3Hs)

## Description 

AWS’s new open source Dogwood project extends Cedar with temporal policies that govern what an agent can do based on what happened earlier. Dogwood can express rules like “approval must happen first,” “three failed logins and you're locked out,” or “don’t send data after accessing something sensitive.” It has the potential to bring formal runtime verification to agent behavior. In this episode, we’ll look at how Dogwood works, how it relates to Cedar and MCP, and whether temporal policy is becoming a necessary layer of AI authorization.

## Homework 

* [Introducing Dogwood: runtime verification for AI agents](https://aws.amazon.com/blogs/opensource/introducing-dogwood-runtime-verification-for-ai-agents/)

* [Dogwood Github](https://github.com/dogwood-policy/dogwood)

* [Janssen Issue to Support Dogwood](https://github.com/JanssenProject/jans/issues/14736)

* [Clawdrey Hepburn's](https://www.linkedin.com/company/clawdrey-hepburn) analysis: [Dogwood Adds Session History to Cedar Authorization](https://clawdrey.com/blog/dogwood-adds-session-history-to-cedar-authorization.html)

* [Rowan Udell Comments video short](https://www.linkedin.com/posts/rowanu_aws-iam-cloudsecurity-activity-7495741952571764736-zHkj)

## Takeaways 

* ⚡ Temporal policy makes the PDP stateful. Dogwood can maintain session or durable state, and AWS’s production implementation compiles Dogwood policies to SQL to leverage transactions, concurrency control, durability, and auditability.

* ⚡ Dogwood trades some Cedar analyzability for expressiveness. Temporal logic, regex, macros, and other features expand what policies can express, while creating new challenges for formal reasoning and verification.

* ⚡ Authorization may need to govern future obligations, not just prevent bad actions. Temporal logic introduces concepts such as always and eventually—including requirements that something good must happen later, which Dogwood frames as liveness.

* ⚡ Policy governance becomes harder as policy languages get more powerful. The ultimate goal is still to answer simple questions—“Can my agent expose this data?”—with a crisp yes or no, even when many policies and engines are involved.

## Janssen Cedarling Team analysis

>Account-scoped temporal rules (the Admin UI cases  lockout after 3 failures, reset rate limits, credential-change cooldown). These need server-authoritative history or they fail open  client-side state resets on a page refresh and the lockout is gone. But here's the thing @Yuriy Zabrovarnyy  spotted Dogwood lowers to plain Cedar and the temporal parts just become context.* values. So for this use case cedarling needs zero changes author in Dogwood, lower to plain Cedar at build time, Auth Server fills the context values from session infra (Mike's point  it already tracks this stuff),ike any other policy. No WASM bloat, no round trip,server stays source of truth.

>Instance-scoped history (the actual AWS agent case  "max N tool calls per conversation"). Here local state is correct if the agent restarts, the conversation is over anyway. This is tDogwood's stateful authorizer in cedarling makes sense  as a separate native-only experimental crate behind a bootstrap property, never in the default build.

> Computed providers (regex/rhai over request fieldd as context  they need a Dogwood runtime at evaltime, wherever evaluation happens. I think that's the "Dogwood-lite at the edge" idea, and it drags in the whole rhai/WASM-size question....


## Livestream Audio Archive

* [Audio](https://drive.google.com/file/d/15TE2L5XpLJNCGTD82VXUynZz4ekDyn0E/view?usp=drive_link)
* [Transcript](https://github.com/user-attachments/files/31043696/episode-215_-cedar-gets-temporal_-meet-dogwood-Aug-13-2026-restream.txt)

