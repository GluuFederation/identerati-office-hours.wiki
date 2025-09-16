## Title: Cedar v. Rego v. OpenFGA

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Neha Rungta](https://www.linkedin.com/in/neharungta/), Applied Science Director, AWS Identity
* Guest: [Rohit Khare](https://www.linkedin.com/in/rohitkhare/), Product Manager & Software Architect

## Channels 

* [Linkedin Event](https://www.linkedin.com/events/episode122-cedarv-regov-openfga7333949289175371776/theater/)
* [Youtube Video](https://www.youtube.com/live/nvUcCV8JA6c?si=-QZQ2uQ70mGq4Vfp)

## Description 

Cedar’s simple and intuitive syntax supports common authorization use-cases with readable policies, naturally leveraging concepts from role-based, attribute-based, and relation-based access control models. In this episode we'll discuss a paper that compares Cedar to two open-source languages: OpenFGA and Rego. And why the subjective conclusion is that Cedar has equally or more readable policies, and objectively better performance. 

## Homework 

* White Paper [Cedar: A New Language for Expressive, Fast, Safe, and
Analyzable Authorization](https://arxiv.org/pdf/2403.04651)
* [Emina Torlak](https://www.linkedin.com/in/emina-torlak-00451013/) presentation at AWS ReInvent  [The Science behind the Cedar Policy Engine Design](https://www.youtube.com/watch?v=k6pPcnLuOXY&t=1779s) - 23 min video
* [AWS re:Inforce 2025 - How MongoDB uses Cedar policy language for fine-grained authorization](https://youtu.be/Ui7cFy23Y9o?si=CSyMaoAKksBlq379)
* Video [Neha Rungta Keynote ICSE2025: Engineering correctness for a domain](https://youtu.be/0NE_oTXoOCE)
* Amazon Science Article (Background): [A gentle introduction to automated reasoning](https://www.amazon.science/blog/a-gentle-introduction-to-automated-reasoning)
* [Cedarling Docs](https://docs.jans.io/stable/cedarling/)

## Takeaways 

* ⚡ 2025 is the dawn of the "Golden Age of Automated Reasoning"! Cedar creates a bridge to **analyzable security** via some fancy math which implementers don't need to understand. This means Cedar enables enterprises to “prove” that their policies are secure by evaluating universal statements--even about the future, like "No S3 bucket may ever be public". 

* ⚡ Rego fell into the "Turing tar-pit"--building a Rego analyzer would be difficult, as Datalog program equivalence is undecidable. Zanzibar lacks the search flexibility needed for complex ABAC filters. Cedar was developed to address deficiencies in the respective safety and flexibility of those existing solutions. 

* ⚡ Automated reasoning scales--not just from a performance, but from a governance perspective. Enterprises can eliminate the risk of a policy delta when upgrading complex systems or databases.

* ⚡ Schema is Cedar's super power. Enterprises must define the properties of any entity about which there is a Cedar policy. That's a good thing... 

* ⚡ Cedar adoption by MongoDB for fine grain authoriation is perhaps the start of a trend by database vendors. Cedar schema maps one-to-one with database models. 

## Livestream Audio Archive

[here](https://drive.google.com/file/d/19XPswytjDMOeQJmCr4q6SrwKws1rNs-p/view?usp=drive_link)