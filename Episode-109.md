## Title: Federation Challenges of BlueSky and Mastadon

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Aaron Parecki](https://www.linkedin.com/in/aaronparecki), Director of Identity Standards at Okta

#### Channels
* [Linkedin Event](https://www.linkedin.com/events/episode109-federationchallenges7312595857357357056/theater/)
* [Youtube Video](https://www.youtube.com/live/qjW67eIIHPg?si=PX3_cArMmK_GKsf8)

## Description 

Federated social networks are trying to solve some interesting dynamic trust challenges. On a monolithic social network, re-posting a person's message is easy--both the author and re-poster have identities on one central system. But how do I re-post a message to my feed, if the author's account resides on another federated node? Dynamic client registration presents a part of the solution. But how can we avoid duplicate client registrations? 

## Homework 

* [BlueSky OAuth Client Implementation](https://docs.bsky.app/docs/advanced-guides/oauth-client)

* [Mastadon Thread about DCR challenges](https://github.com/mastodon/mastodon/issues/27740)

* [OAuth Client ID Metadata Document Draft](https://datatracker.ietf.org/doc/draft-parecki-oauth-client-id-metadata-document/)

* [IETF 121 Slides](https://datatracker.ietf.org/meeting/121/materials/slides-121-oauth-sessc-client-id-metadata-document-00)

* [IETF 122 Slides](https://datatracker.ietf.org/meeting/122/materials/slides-122-oauth-sessa-oauth-client-id-scheme-01)

## More links from the show:

Follow aaron on Mastodon: `https://aaronparecki.com/@aaronpk` or BlueSky: `@aaronpk.com`

* [DPoP RFC 9449](https://datatracker.ietf.org/doc/html/rfc9449)

* [OAuth 2.0 for Browser-Based Applications](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-browser-based-apps) (Draft 24)

## Takeaways 

* ⚡ It's the mobile and web clients of end users that raise issues for dynamic client registration in Bluesky and Mastodon federations. These are in general untrusted public clients, registering without a software statement (or other token) to convey trust. 

* ⚡ Use of a metadata URI for the purpose of client identity makes sense--this way the client can specify where it stores its keys, and other metadata (what scopes it needs). 

* ⚡ Bluesky uses very advanced OAuth features, like DPoP and asymetric client authentication. 

* ⚡ If these are untrusted clients, they don't have a lot of long term value. Without a software statement presented during registration, there is not any information you can trust. It's hard to map any meaningful policy to client data--so if you never use the client info for security, you should aggressively vaccuum inactive clients. 

## Livestream Audio Archive

[here](https://drive.google.com/file/d/1ee52KlFzSOobaZdgh3lItmPIZw8kAhiY/view?usp=drive_link)