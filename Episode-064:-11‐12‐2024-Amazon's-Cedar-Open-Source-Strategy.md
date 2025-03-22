## Title: Amazon's Cedar Open Source Strategy

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest:  [Ricardo Sueiras](https://www.linkedin.com/in/ricardosueiras/), Principal Developer Advocate] [AWS](https://www.linkedin.com/company/2382910/)
* Co-Host: [Julian Lovelock ](https://www.linkedin.com/in/julian-lovelock/), Technical Product Manager at AWS

### Channels

* [Linkedin Event](https://www.linkedin.com/events/episode64-amazon-scedaropensour7241179666152087553/theater/)
* [Youtube Video](https://www.youtube.com/live/FIIiAcRUe5o?si=IdCEuVqqRcbGfcdJ)

## Description 

Amazon released Cedar as an open source project on May 10, 2023. Why? The open source strategy will shed light on what AWS is expecting to accomplish with Cedar. Are they expecting open source contributions? Does AWS believe open source will increase the rate of developer adoption? Why did AWS chose to open source both the policy syntax and the Engines (Rust, Java, Go). Why choose the Apache 2.0 license? What was the business case the Cedar team made to AWS management? What are some of the metrics that AWS will use to measure the success of Cedar adoption? What other open source projects does Cedar resemble at AWS? Join this episode for a deep dive into the Cedar open source strategy! 

## Homework 

* [Announcement: Introducing Cedar, an open-source language for access control](https://aws.amazon.com/about-aws/whats-new/2023/05/cedar-open-source-language-access-control/)

### Extra Credit

* [How Amazon Web Services uses formal methods](https://www.amazon.science/publications/how-amazon-web-services-uses-formal-methods)
* The AWS Developers Podcast [Twilio & Amazon Verified Permissions](https://developers.podcast.go-aws.com/web/podcasts/episode_138/index.html)

## Takeaways 

⚡ The Cedar policy syntax and engines ARE NOT tightly bundled to Amazon's cloud! Companies can use Cedar anywhere they need to externalize policies where safety, expressability and performance are needed. AWS Verified Permissions is a cloud service for enterprises who want to build a globally distributed hosted authorization service. But other ecosystem members are using Cedar to build embedded and cloud products.

⚡ Amazon sees open source as part of a long term strategy to foster adoption of Cedar and to catalyze an ecosystem. Anyone can propose an "RFC" for an enhancement to the Cedar policy language, which is reviewed by a technical committee of core contributors, and then prioritized. As Cedar develops, Amazon will review whether its current governance structure makes sense.

⚡ Developers are looking for new ideas to improve application authorization. Even though "authz" has been a challenge since the inception of software, it's still not "solved". What's clear now is that building your own authz service is not a good idea, and that externalizing policies is a good idea. 

⚡ Amazon uses formal methods to help solve difficult design problems in critical systems. Authz was a good fit for this approach because "safety" is a key requirement to build trust with developers. AWS scientists and mathemeticians provided evidence that Cedar was safe! 

## Livestream Audio Archive

[here](https://drive.google.com/file/d/1gMcH2TAzrdrSVcnN4_DlRMfwrfvwkIVj/view?usp=drive_link)
