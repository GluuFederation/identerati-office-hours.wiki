## Title: Securing identity and context in microservices

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Atul Tulshibagwale](https://www.linkedin.com/in/tulshi), CTO [SGNL](https://sgnl.ai)

### Channels

* [Linkedin Event](https://www.linkedin.com/events/episode44-securingidentityandco7224522509461643265/theater/)
* [Youtube Video](https://www.youtube.com/live/OgAFxtJE76A?si=Bi_CxPCE7LkuFw4g)

## Description

Defending against privileged user compromise and software supply chain attacks requires newer standards that can reduce the trust in non-human (or machine) identities used by services to communicate with each other. Transaction tokens is a new proposed standard in the IETF which can effectively defend against these attacks. Learn all about it in this episode with Atul Tulshibagwale, CTO of SGNL, the inventor of CAEP and an Okta Identity 25 Listee. 

## Homework 

* [KubeCon 2023: Securing Identity and Authorization in Microservices](https://www.youtube.com/watch?v=k4tusY8-pXs&t=9s) 36 min

**Extra Credit**

* [Securing Identity and Context in Microservices with Tratteria Open Source](https://www.youtube.com/watch?v=iKjMJIx-u9w) 23 min
* [Secure Identity and Context in Microservices with Tratteria](https://sgnl.ai/2024/09/secure-identity-and-context-in-microservices-with-tratteria/)
* [OAuth TX Token Draft](https://datatracker.ietf.org/doc/draft-ietf-oauth-transaction-tokens/)
* [OAuth 2.0 Rich Authorization Requests](https://datatracker.ietf.org/doc/html/rfc9396)

## Slides

![atul-ioh-44-image-1](https://github.com/user-attachments/assets/d9d04873-1189-4acb-a69a-ef1351023f87)

![atul-ioh-44-image-2](https://github.com/user-attachments/assets/0861bc02-7627-44c1-a2c2-b873ccee379a)

## Takeaways 

* Transaction Tokens are complimentary to SPIFFE and MTLS, which you could say help to secure the transport layer and a base level of which service should be able to "talk to each other". 

* While you could include any claims for authorization details in an OAuth access token, transaction tokens help to standardize how this information is conveyed. Defining a new JWT token gives domains more granularity for deployment of the technology, for example shorter expiration times.

* There is some overlap with the WIMSE Working Group's efforts, although Transaction Tokens pre-dates that effort, and will be ready for deployment sooner, hopefully we'll see an RFC in 2025.

* SGNL has released a new Open Source framework called Tratteria ("TraT" is shorthand for "transaction token").  The framework consists of a TraTs issuance service, a Kubernetes custom controller for configuration management, and sidecar agents for verifying TraTs.  

* Janssen Auth Server also supports transaction tokens. See Jans [docs](https://docs.jans.io/head/admin/auth-server/tokens/oauth-tx-tokens/)

## Livestream Audio Archive

[Here](https://drive.google.com/file/d/12LLA5i_ePV69c6ccU6TywVMHH3EkKwWj/view?usp=drive_link)