## Title: Attenuating Agentic Delegation Tokens

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Aimable Niyikiza](https://www.linkedin.com/in/niki-aimable/), Security Engineering @Snap

## Channels

* [Linkedin Event](https://www.linkedin.com/events/7482543284532293632)
* [Youtube Video](https://www.youtube.com/live/A2qPvcq9pqY)
* [Short](https://youtube.com/shorts/ZKxtJVwaqiw?si=XacDtnPAdSKG7Qc7)

## Description 

AI agents increasingly delegate work across chains of agents and tools—but today’s OAuth tokens often carry more authority than each step actually needs. This episode explores Attenuating Authorization Tokens, a proposed OAuth credential that lets agents derive progressively narrower, task-scoped permissions while preserving a cryptographically verifiable delegation chain. We’ll examine how offline attenuation, tool-level constraints, and proof of possession could reduce prompt-injection and confused-deputy risks without requiring the authorization server at every delegation hop.

## Homework 

* OAuth Draft: [Attenuating Authorization Tokens for Agentic Delegation Chains](https://datatracker.ietf.org/doc/draft-niyikiza-oauth-attenuating-agent-tokens/)
* [Tenuo](https://tenuo.ai/)

## Takeaways

* ⚡ Attenuation is not automatically least privilege. Two individually narrowed tokens can potentially be recombined to recreate dangerous authority. AAT therefore depends on each invocation being tied to one task-specific, traceable delegation chain.

* ⚡ AAT prioritizes provability over policy expressiveness. Instead of embedding a general-purpose policy language, the proposal uses a small set of structurally comparable constraints so a verifier can prove that every delegation becomes narrower.

* ⚡ Offline verification is the feature—and the tradeoff. Agents can derive and verify delegated authority without returning to the authorization server, but revocation becomes harder. The current answer is primarily short-lived tokens, which may still be inadequate for one-time actions such as wire transfers.

* ⚡ The architecture fits distributed agents better than agents sharing one process. Each sub-agent should control its own key pair, but proof of possession means little when every agent can read the same process memory. Ephemeral agent identity and accountability remain unresolved implementation questions.

## Livestream Archive

* [Audio](https://drive.google.com/file/d/1ShzE6kry9zeRvKcHAX3hj2can1j7sO3O/view?usp=drive_link)
* [Transcript](https://github.com/user-attachments/files/30318958/episode-210_-attenuating-agentic-delegation-tokens-Jul-23-2026-restream.txt)
