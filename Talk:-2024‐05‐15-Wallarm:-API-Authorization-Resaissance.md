# Title:  Authz Renaissance: Why now?

# **[https://gluu.co/wallarm-24](https://gluu.co/wallarm-24)**

## Topic

Controlling access to API endpoints is critical for business success. In the past 5 years, there has been a plethora of new authorization solutions. Is it finally time to externalize policies, i.e. to remove them from API code and Gateways? Fine Grain? Course Grain? What's a developer to do?

## Audience Questions:
* How many externalize policy management?
* How many of you have multiple IDPs for workforce identity? Multiple IDPs for Consumer identity?
* How many of you have to show auditors code in order to comply with a security audit of policies? 
* How many of you leverage SBOMs? 
* Have you noticed that there are a lot of new authz companies out there? 

## Assumptions
* Person authn happened
* Client authn happened
  * Client has previously registered and obtained a client_id 
  * Client has obtained a JWT access token, optionally on behalf of a person
  * Client authn can happen via either:
     * shared secret
     * MTLS/SPIFFIE
     * Private key JWT

## Course Grain v. Fine Grain? 
* Course Grain? 
  * Filter requests, e.g. allow POST to URL-x if OAuth access token scope values contain "write" 
* Fine Grain? 
  * Should the drop down be greyed out?

## Authz Decision Tree

<img width="1034" alt="image" src="https://github.com/GluuFederation/identerati-office-hours/assets/3717101/f7f1bc20-ed2a-4cf3-9dc9-fb0e909bb1c7">

## 3 Interesting Open Source PDPs

* [OPA](https://github.com/open-policy-agent/opa) - Open Policy Agent
  * Pros: Rego programming langugage can express any policy! 
  * Cons: High bar for developers to learn new programming lanaguage

* [OpenFGA](https://github.com/openfga) 
  * Pros: Relationship based
  * Cons: Relationship based

* [Cedar](https://github.com/cedar-policy), e.g. [Amazon Verified Permissions](https://aws.amazon.com/verified-permissions/)
  * Deterministic
  * Not as flexible (but more expressive then RBAC!)

* Honorable mention: [Alpha](https://alfa.guide/), [Topaz](https://www.topaz.sh/), [Cerbos](https://docs.cerbos.dev/cerbos/latest/index.html), [OSO](https://github.com/osohq/oso), [OPAL](https://github.com/permitio/opal)

## Read Also

* [IDPro Authz Taxonomy](https://idpro.org/a-taxonomy-of-modern-authorization-models/)
* [Identerati Office Hours Episode 4:  Authz Renaissance: Why now?](https://gluu.co/ioh-wiki-4)
* **Follow** on Linkedin for more great events: [Identerati Office Hours](https://gluu.co/ioh-home)
* Check out [Gluu](https://gluu.org)