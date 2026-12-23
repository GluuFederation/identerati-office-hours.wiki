## Title: Will Agent Passkeys Become a Thing?

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Tanu Kaushik](https://www.linkedin.com/in/tanuk1/), Sr Manager at [eBay](https://www.ebay.com/)
* Guest: [Nick Steele](https://www.linkedin.com/in/nickelsteele/), Member of Technical Staff on the Agent Security Team, at [OpenAI](https://openai.com/)

## Channels

* [Linkedin Event](https://www.linkedin.com/events/7529240185004511232)
* [Youtube Video](https://www.youtube.com/live/5AgvznhYD5E)
* [Short](https://youtube.com/shorts/lv5y154sZ5E)

## Description

The mission of the Agentic Authentication Technical Working Group (AATWG) is to extend or complement other specifications (primarily FIDO2/WebAuthn and digital credentials ecosystem) to enable secure, phishing-resistant, privacy-preserving authentication and delegated authority for AI agents acting on behalf of users. The TWG will develop technical extensions, profiles, architectural frameworks, and best practices to support delegated credentials, intent-bound assertions, attestation and metadata for agentic features, while preserving core [FIDO privacy principles](https://fidoalliance.org/fido-authentication-2/privacy-principles/) as well as user control, credential security boundaries, and phishing and credential leak resistance.

## Homework

* [FIDO Alliance to Develop Standards for Trusted AI Agent Interactions](https://fidoalliance.org/fido-alliance-to-develop-standards-for-trusted-ai-agent-interactions/)
* [FIDO Alliance-FIDO Alliance and Agentic AI](https://fidoalliance.org/fido-alliance-agentic-ai/) — Explore FIDO's approach to developing open, interoperable standards for secure agentic authentication and commerce.
* [FIDO Alliance-Working Groups](https://fidoalliance.org/overview/working-groups/) — Learn about the technical working groups advancing authentication, secure delegation, and trusted agent-initiated transactions.

## Takeaways

* ⚡ FIDO’s agent challenge is linking a human approval to an agent running somewhere else. Nick pointed to personal assistants that operate from cloud browsers. The service needs to distinguish the agent from the human and verify that the human authorized it from a device they control.

* ⚡ What's the human's intent or "Mandate"? In e-commerce, that could mean a "Checkout Mandate," which tells the merchant what the agent is authorized to buy. Or it could mean a "Payment Mandate," which tells the merchant how that checkout can be paid. Other mandates could address other use cases. 

* ⚡ The AATWG is one of the first to use SD-JWT as a credential format. It allows the merchant to verify the purchase stayed within the shoppers instructions while seeing only the details it needs. An SD-JWT can include multiple signed JWTs. 

* ⚡ Five hundred agents sharing one API key look like one actor. Nick called out the accountability problem with standing access and shared credentials. Distinct workload identities, short-lived tokens, and proof of possession give services a way to tell which agent is acting.

* ⚡ A valid signature still leaves a question of institutional trust. Tanu asked who vouches for the signer and what assurance the relying party needs. She argued that payments, healthcare, and government could share a protocol while applying different policies for assurance, liability, and regulation.


## Livestream Archive

* [Audio](https://drive.google.com/file/d/1Qlegjj2r5XaHtFpxXFbupIVmeN9o5Kpz/view?usp=drive_link)
* [Transcript](https://github.com/user-attachments/files/36404445/episode-242_-will-agent-passkeys-become-a-thing_-Dec-15-2026-restream.txt)
