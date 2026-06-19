## Title: OpenID4VCI Meets OAuth First-Party Apps

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Frederik Krogsdal Jacobsen](https://www.linkedin.com/in/fkjac/), Staff Software Engineer, [Idura](https://idura.eu/)

## Channels

* [Linkedin Event](https://www.linkedin.com/events/7461499761322438657)
* [Youtube Video](https://www.youtube.com/live/oPaOvrgobuM?si=YcF4TpW5e4xjjMXC)
* [Short](https://youtube.com/shorts/JYoawf3D218?si=MCqF173Z1SWE5iVQ)

## Description 

Could OpenID for Verifiable Credential Issuance reuse the new OAuth First-Party Applications draft instead of reinventing its own Interactive Authorization Endpoint? This session explores the overlap, the protocol quirks that still need solving, and whether shared security analysis and a plugin-style architecture make the dependency worthwhile. Discussions may ensue on redirect semantics, negotiation patterns, and fixes for AS mix-up attacks that could shape the future of digital credential flows.

## Homework 

* Github Issue: [Revisiting building IAE on top of first party apps draft #719](https://github.com/openid/OpenID4VCI/issues/719)
* Github Issue: [AS Mix-Up Attack on Interactive Authorization Endpoint](https://github.com/openid/OpenID4VCI/issues/595)
* [OpenID for Verifiable Presentations 1.0](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html)
* [OAuth 2.0 for First-Party Applications IETF Draft](https://datatracker.ietf.org/doc/draft-ietf-oauth-first-party-apps/)
* [IIW Notes](https://docs.google.com/document/d/1L8uXOWB8puyqNkntb5oHrGShX5sIQjXkBxFdi9c6K1Y/edit?tab=t.0)


## Takeaways 

* ⚡ OpenID4VCI does not need to reinvent interactive authorization if OAuth First-Party Apps already solves most of the flow. But a profile is probably needed for some of the wallet specific trust models. 

* ⚡ Wallet trust frameworks could safely extend “first-party” concepts into regulated third-party ecosystems.

* ⚡ Wallets are evolving from passive credential holders into personal identity orchestration engines! When will they incorporate MyTerms? 

* ⚡ A new class of hybrid wallets are emerging that have some of the benefits of "restorability". Cloud wallets are also more accessible, and may be a bridge from the current OpenID-based systems (or OpenID-like...) that exist today in some countries, like the Nordics. 

## Livestream Audio Archive

[here](https://drive.google.com/file/d/1Rj6IYjX9ZiCDA2tnSA_47JnIbgXzBmVf/view?usp=drive_link)