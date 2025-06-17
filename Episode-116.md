## Title: Replays Rejected: Fortifying Microservices Against Stolen Tokens

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Mert Coskuner](https://www.linkedin.com/in/mcoskuner/), Principal Product Security Engineer at Yahoo
* Guest: [Naveen CM](https://www.linkedin.com/in/naveencm4u/), Senior Principal Software Engineer at Yahoo 

## Channels

* [Linkedin Event](https://www.linkedin.com/events/episode116-replaysrejected-fort7333923390191280130/theater/)
* [Youtube Video](https://www.youtube.com/live/q0E8oMn6X9M?si=CDjxNDKEKzd63ZrY)

## Description 

At the OAuth Security Workshop 2025, Mert and [Naveem](https://www.linkedin.com/in/naveencm4u/) co-presented a session titled "Enhancing Security with Transaction Tokens," where they introduced a novel approach to mitigating cookie theft and replay attacks in microservices architectures. This method involves the use of Transaction Tokens (TraTs)—narrowly scoped, time-limited tokens exchanged at the CDN level. These tokens are validated locally and bound to specific services, thereby reducing the risk of replay attacks and minimizing latency associated with centralized session validators. This innovative strategy is currently progressing through the IETF OAuth Working Group. 

If you're attending Identiverse this year, they will also be presenting this topic Wednesday, June 4, Mandalay Bay H at 4:35 pm - 5 pm.

## Homework 

* [Identiverse 2025 Slides](https://github.com/user-attachments/files/20776389/episode-116-Tx-Tokens.pdf) 
* [Transaction Token JWT Claims](https://drafts.oauth.net/oauth-transaction-tokens/draft-ietf-oauth-transaction-tokens.html#name-jwt-body-claims)

### Sample JWT

```
{  "sub": "foobar", 
   "txnID": "753edc0755bd", 
   "authz-context": "encrypted_user_data__authn_event_details", 
   "exp": 1689790025, 
   "iat": 123456789, 
   "scope" : "mail-read"
}

```

### Diagram 1: Problem

![116-problem](https://github.com/user-attachments/assets/278f4429-3ceb-4710-a7fa-f17d833c381d)

### Diagram 2: Sequence Diagram

![116=solution](https://github.com/user-attachments/assets/e1d30f72-eb53-431e-8418-fbda5eb58ee4)

### Diagram 3: Attack foiled

![116-attack-foiled](https://github.com/user-attachments/assets/72650cba-819a-4b25-a8ea-73f736c49738)

### Diagram 4: Misconfigured Service

Insider threat: what if a misconfigured service logs the cookie. Then it could be replayed... 

![116-attack-foiled-2](https://github.com/user-attachments/assets/297b3b77-53c6-4f59-a767-3519c23a096b)

## Takeaways 

TBD

## Livestream Audio Archive

[Will be Here](.)