## Title: Mix-Up Attacks in MCP: Multi-Issuer Confusion and Mitigations

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Emily Lauber](https://www.linkedin.com/in/emlauber/), 

## Channels

* [Linkedin Event](https://www.linkedin.com/events/7461947261766295552)
* [Youtube Video](https://www.youtube.com/live/Tbq0ZGc1PJU?si=nJx5s9bwPo6Fh8d1)
* [Short](https://youtube.com/shorts/hu3UVodMG_I?si=Hg18_VuEhAfKTJi_)

## Description 

MCP deployments increasingly involve multiple authorization servers / identity providers across tools, registries, gateways, and enterprise environments. That flexibility introduces a classic but under-discussed class of failures: mix up attacks. A mix-up attack is where a client or intermediary confuses which issuer/authorization server it’s interacting with and misroutes sign-in artifacts, such as tokens, to the wrong party, potentially a malicious one. Emily uses her pets to build a threat model for mix-up in MCP-style topologies (client↔server↔auth server). No animals were harmed in the creation of this model! 

## Homework 

* [MCP Dev Summit Slides](https://hosted-files.sched.co/mcpdevsummitna26/ed/MixUpAttackPrevention_MCP.pdf?_gl=1*ooofze*_gcl_au*NDA0MDc5NzYuMTc3OTA2NTk3MQ..*FPAU*NDA0MDc5NzYuMTc3OTA2NTk3MQ..)
* [RFC 9207: OAuth 2.0 Authorization Server Issuer Identification](https://datatracker.ietf.org/doc/html/rfc9207#name-response-parameter-iss)
* [RFC 9068: JWT Access Tokens](https://datatracker.ietf.org/doc/html/rfc9068)
* [RFC 8414: OAuth 2.0 Authorization Server Metadata](https://datatracker.ietf.org/doc/html/rfc8414)

## Takeaways 

* ⚡ MCP attacks are possible when one trusted OAuth Authorization Server (Cat) manipulates an OAuth client to return a code for a different Authorization Server (Guinea Pigs). With MCP servers interacting with multiple Authorization Servers, this hard to detect attack will become more common.

* ⚡ PKCE doesn't stop mix-up attacks. PKCE proves the client relationship, but it doesn't verify that the response came from the authorization server the client intended to use.

* ⚡ Issuer validation is the critical mitigation. Clients must remember which authorization server they started with and verify that the same issuer completes the flow. 

* ⚡ Not all OAuth Authorization Server JWTs contain an iss claim--right [Auth0](https://www.linkedin.com/preload/#)? But RFC 9068 "JWT Access Tokens" defines iss as REQUIRED, and RFC 9207 "OAuth 2.0 Authorization Server Issuer Identification", adds the issuer as a "response parameter", similar to the state param.

* ⚡ Vibe coding probably won't help, unless the developer specifies the exact OAuth RFCs and profiles to use. 

## Livestream Archive

* [audio](https://drive.google.com/file/d/1W4RAE-LxSsem8kHk0-jLvEtEdOxkoYIF/view?usp=drive_link)
* [Transcript](https://github.com/user-attachments/files/28768823/episode-198_-mix-up-attacks-in-mcp_-multi-issuer-confusion-and-mitigations-Jun-09-2026-restream.txt)

