## Title: OIDC-A: Securing AI Agent Identity

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Subramanya Nagabhushanaradhya](https://www.linkedin.com/in/nsubramanya/), Machine Learning Engineer [Dylog](http://dylog.ai/)
* Guest: [Tobin South](https://www.linkedin.com/in/tobinsouth/), Research Fellow, Stanford University

## Channels 

* [Linkedin Event](https://www.linkedin.com/events/episode134-oidc-a-securingaiage7354280404444434432/theater/)
* [Youtube Video](https://www.youtube.com/live/Sy-ldP57NoM?si=mpOlaGj4_kK2-sIL)

## Description 

Traditional OAuth and OpenID Connect protocols are inadequate to secure AI agents acting on behalf of users across complex organizational boundaries. The OpenID Connect for Agents (OIDC-A) draft introduces cryptographic attestation of agent integrity, standardized representation of delegation relationships, and attribute-based authorization. OIDC-A represents a fundamental shift from treating AI agents as simple applications to recognizing them as distinct entities requiring purpose-built identity and access management solutions.

## Homework 

* [OIDC A Proposal](https://subramanya.ai/2025/04/28/oidc-a-proposal/)
* [Strata Blog on Agentic Identity](https://www.strata.io/blog/agentic-identity/why-agentic-ai-demands-more-from-oauth-6a/)
* [Blog on OIDC A](https://agentictrust.com/blog/openid-connect-for-agents-securing-llm-identity-with-oidc-a])
* [Authenticated Delegation of Authority for AI Agents](https://youtu.be/993zAAFOXlQ?si=8OgeFgmenSgMnovO&t=7329), video of talk by [Tobin South](https://www.linkedin.com/in/tobinsouth/).

## Takeaways 

* ⚡ Given the chaotic sprawl of the AI identity landscape, the OpenID Artificial Intelligence Identity Management Community Group is trying to identify patterns and best practices. Here are a few they'll have to look for:

* ⚡ Agentic Identity: Is an AI agent uniquely identified by a URI, DID, URN or something else?

* ⚡ Agentic Authentication: Should agents use Dynamic Client Registration, Attestation Based Client Authentication ("ABC Authn"), or something else--see DCR skeptic Dick Hardt's recent suggestion: https://gluu.co/no-dcr ?

* ⚡ Agentic Federation: What will "Delegation Credentials" look like? How can domains encode obligations and restrictions, not just access? What's the trust model to scale not just the tools but the rules? 

* ⚡ Agentic Authorization: JWTs are input to policies which unlock capabilities. But how do you even make policies about tokens in multiple domains? See: https://gluu.co/multi-token-authz

## Livestream Audio Archive

[here](https://drive.google.com/file/d/1a2WlBnYWGUqWgWdVp8lBm-NPuZPmWtpZ/view?usp=drive_link)

## Claude Generated Questions 

### 1. Fundamental Identity Model
How should OIDC-A differentiate between AI agents and traditional applications in terms of identity representation? What unique attributes or claims should be included in agent tokens that don't exist in standard OIDC tokens?

### 2. Cryptographic Attestation
What cryptographic mechanisms should OIDC-A employ to attest agent integrity? Should this include hardware-based attestation, code signing verification, or behavioral attestation patterns?

### 3. Delegation Relationships
How should OIDC-A standardize the representation of delegation relationships between users and AI agents? What metadata is essential to capture the scope, duration, and constraints of delegated authority?

### 4. Cross-Organizational Boundaries
What challenges arise when AI agents operate across different organizational domains, and how should OIDC-A address trust establishment between organizations that may have different security policies?

### 5. Attribute-Based Authorization
How should OIDC-A integrate with attribute-based access control (ABAC) systems? What agent-specific attributes should be standardized for authorization decisions?

### 6. Agent Lifecycle Management
How should OIDC-A handle the lifecycle of AI agents, including provisioning, credential rotation, suspension, and decommissioning? What events should trigger credential updates?

### 7. Consent and User Control
What mechanisms should OIDC-A provide for users to grant, monitor, and revoke permissions for AI agents acting on their behalf? How granular should these controls be?

### 8. Multi-Agent Scenarios
How should OIDC-A handle scenarios where multiple AI agents need to collaborate or where one agent delegates to another? What are the security implications of agent-to-agent delegation?

### 9. Backward Compatibility
To what extent should OIDC-A maintain compatibility with existing OAuth 2.0 and OpenID Connect infrastructure? What migration path should be provided for existing systems?

### 10. Privacy and Data Minimization
How should OIDC-A ensure that agent tokens contain only the minimum necessary information while still providing sufficient context for authorization decisions? What privacy-preserving techniques should be employed?

### 11. Audit and Compliance
What audit trails and logging requirements should OIDC-A mandate for AI agent activities? How should the standard support compliance with regulations like GDPR, CCPA, or industry-specific requirements?

### 12. Implementation Challenges
What are the most significant technical and operational challenges organizations will face when implementing OIDC-A? How can the standard be designed to minimize implementation complexity while maintaining security?

## Additional Considerations
- Performance implications of enhanced security measures
- Scalability concerns for large-scale agent deployments
- Integration with existing identity providers and authorization servers
- Standards alignment with other emerging AI governance frameworks

#### Diagram

<img alt="How this works" src="https://github.com/user-attachments/assets/5db1f82c-a4ad-46ec-a77c-f1e260641216" />
