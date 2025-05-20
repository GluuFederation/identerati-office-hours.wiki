## Title: Federating Identity is Difficult, Expensive, and Unnecessary?

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Alan Karp](https://www.linkedin.com/in/alanhkarp/), Distributed Systems Architect 

#### Channels
* [Linkedin Event](https://www.linkedin.com/events/episode1110-federatingidentityi7329868758703886336/theater/)
* [Youtube Video](https://www.youtube.com/live/v3TRnN0gHOw?si=SHzBqeHJ2_wcMJ_T)

## Description 

"Identity" is a cybersecurity cottage industry. And while uniquely naming things--like people and software entities--is clearly important for audit records, we shouldn't conflate naming with access control. Alan is a long-time access control expert, who proposed [ZBAC](https://www.researchgate.net/publication/292018749_From_ABAC_to_ZBAC_The_evolution_of_access_control_models) in 2010, which was perhaps before its time. In this episode, we're going to use the context of the recent letter from Chase CISO Patrick Opet to discuss the challenges of modern access control which crosses domain boundaries. Is federation unnecessary? Or are the expectations for the problems it solves too expansive? Prof Karp always has an interesting opinion on these things! Join us to find out! 

## Homework 

* [An open letter to third-party suppliers from Patrick Opet, Chase CISO](https://www.jpmorgan.com/technology/technology-blog/open-letter-to-our-suppliers)
* [Mike Schwartz's response to the above](https://gluu.co/opet-response)


## Takeaways 

* ⚡ A car key is the best example of capabilities based access control--you're car doesn't care who you are. You have the key--it turns on. If you've give someone your key--you've delegated the capability to drive your car. 

* ⚡ If you base access control on identity, people will share credentials. 

* ⚡ JWT tokens are well suited to convey capabilities, especially across domain boundaries. 

* ⚡ Capability based access control is better suited to protect privacy. You may need reference identifiers to track back a transaction to the original domain. But you don't necessarily need the human identity data. 

## Livestream Audio Archive

[here](https://drive.google.com/file/d/1_t1xrtUa2a5-FLFz6yfMoA-A3LHt2JT1/view?usp=drive_link)