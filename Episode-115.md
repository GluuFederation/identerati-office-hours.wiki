## Title: The Next Big Challenge of AI Agents – Access and Authentication

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Paresh Bhaya](https://www.linkedin.com/in/paresh-bhaya/), Co-Founder at [Natoma](https://www.natoma.id/)
* Guest: [Yuriy Ackermann](https://www.linkedin.com/in/yuriy-ackermann/), identerati at large

## Channels 

* [Linkedin Event](https://www.linkedin.com/events/episode115-thenextbigchallenge-7333916504515612672/theater/)
* [Youtube Video](https://www.youtube.com/live/k7VttQsuN9w?si=40Rmb6iupZDwZu8m)

## Description 

The true power of AI agents is realized when they’re connected to your internal data and services. But integrating LLMs and agents into enterprise environments introduces significant challenges—particularly around security risks and weak security postures. In this podcast, we’ll take a deep dive into the MCP (Model Context Protocol) and explore how it can be used to safely and efficiently unleash the capabilities of AI agents within an enterprises.

## Homework 

* [Anthropic MCP announcement](https://www.anthropic.com/news/model-context-protocol)
* [Why MCP Won](https://www.latent.space/p/why-mcp-won)
* [MCP Authz](https://developers.cloudflare.com/agents/model-context-protocol/authorization/)
* Okta-contributed: [Enterprise Authorization Profile for MCP](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/646) - "extension is designed to facilitate secure and interoperable authorization of MCP clients within corporate environments, leveraging existing enterprise identity infrastructure."

### Example Identity Assertion Authorization Grant JWT ("ID-JAG") payload

```
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store
Pragma: no-cache
{
  "issued_token_type": "urn:ietf:params:oauth:token-type:id-jag",
  "access_token": "eyJhbGciOiJIUzI1NiIsI...",
  "token_type": "N_A",
  "scope": "chat.read chat.history",
  "expires_in": 300
}
```

## Takeaways 

TBD

## Livestream Audio Archive

[Will be Here](.)