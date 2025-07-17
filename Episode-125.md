## Title: Is W3C's Credentials API the Future?

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Dr. Daniel Fett](https://www.linkedin.com/in/dr-fett/overlay/about-this-profile/), Security and standardization expert 

#### Channels
* [Linkedin Event](https://www.linkedin.com/events/episode110-isw3c-scredentialsap7312596305124499457/theater/)
* [Youtube Video](https://www.youtube.com/live/XDVzrGm2LB0?si=YpppZl6J07JhMy8K)

## Description 

There's been a lot of noise recently around the potential adoption of the W3C Digital Credentials API for the EUDI Wallet. While some of the issues addressed by this API can be solved in other ways, it is the only option Dr. Daniel Fett sees for solving the cross-device session fixation vulnerability. Join us on the episode to hear why. 

<img width="336" height="183" alt="image" src="https://github.com/user-attachments/assets/118f5c48-8f18-4742-b583-657092eee74c" />


## Homework 

* [Cross-Device Session Fixation and how the DC API solves it](https://danielfett.de/2025/03/10/cross-device-session-fixation/)
* Linkedin [discussion](https://www.linkedin.com/posts/dr-fett_cross-device-session-fixation-and-how-the-activity-7304788902593089536-8pjd)
* IOH Episode 37: [The Rise of Browser APIs](https://gluu.co/ioh-wiki-37) with [Sam Goto](https://www.linkedin.com/in/samuelgoto/), Senior Staff Software Engineer - Google Chrome

## Takeaways 

* ⚡ The problem is phishing: trick a user to interact with an attacker website, and wallet credential presentation can be proxied. Passkeys prevent phishing--but it's limited to one single browser (or device). But with two different devices, you need to somehow connect them--physically. This would prevent any remote browsers from establishing trust.

* ⚡ The clever use of the latptop bluetooth ("BT") beacon to broadcast part of the content used to generate an ephemeral encryption key enables the browser to prove proximity to a different device. 

* ⚡ Daniel says: focus on the standards so Europe has options to make their own tech stack later. 

* ⚡ Apple only announced support for 18013-7 protocol for DC API with mDOC (and it seems the set of allowed credential types is limited to four: mDL, EU PID, Japan My Number Card, and PhotoID). EUDI Wallet advocates would like to see support for OpenID Verifiable Credentials too. This is a problem, but it can be addressed. The security benefits of browser/operating system integration are too high for to delay due to current limited credential optionality. 

## Diagrams from the episode

<img width="1270" height="819" alt="mitm-diagram" src="https://github.com/user-attachments/assets/98a5f96c-4e6b-410c-9684-8f11f0d4c195" />

## Livestream Audio Archive

[here](https://drive.google.com/file/d/1pSpJbQ9eKXFHoM95WXbB7pqAq5XOMFFw/view?usp=drive_link)