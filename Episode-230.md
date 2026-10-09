## Title: Detecting One Bad Access Among Billions

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Co-Host: [Rohit Khare](https://www.linkedin.com/in/rohitkhare/), Product Manager & Software Architect • Simplifying Security
* Guest: [Casper Neo](https://www.linkedin.com/in/casper-neo/), Founder and CEO, Palace Cybersecurity 

## Channels

* [Linkedin Event](https://www.linkedin.com/events/7514369674369826818)
* [Youtube Video](https://www.youtube.com/live/QnTHBsRoFIw)

## Description 

Google’s Facade uses deep contextual anomaly detection to find suspicious insider activity hiding among billions of legitimate access events. Trained only on normal historical activity, it compares what a person accesses with their role, peers, and past behavior, achieving false-positive rates below 0.01% in Google’s evaluation. How does it work? Where does it fall short? Can the approach extend beyond employees to agentic AI?

## Homework 

* White Paper: [Facade: High-Precision Insider Threat Detection Using Deep Contextual Anomaly Detection](https://www.usenix.org/conference/usenixsecurity26/presentation/kantchelian)
* [Blackhat 2025 presentation](https://elie.net/talk/facade-high-precision-insider-threat-detection-using-contrastive-learning)
* [Facade Github](https://github.com/google/facade)

## Takeaways

* ⚡ An allowed action on a resource can still lack a business justification. Facade targets abuse of existing permissions, including access to sensitive information outside an employee’s work.

* ⚡ Coworker relationships help explain resource access. Facade compares who an employee works with against who previously accessed a resource. A first-time access may be reasonable when their peers already work with it.

* ⚡ One sensitive access can matter. Volume-based detection can miss someone taking a single valuable document. Facade scores individual accesses and combines suspicious activity to prioritize investigations.

* ⚡ LLMs fit better after detection. Casper described Facade as much cheaper for continuous monitoring. LLMs can then enrich flagged activity, investigate context, and help ask employees for business justification.

* ⚡ Agent detection needs better telemetry and a credible baseline. Agents using a person’s account can be evaluated against that person’s history. Independent agents need different features—and reliable records of what they do and whose authority they use.

## Livestream Archive

* [Audio](https://drive.google.com/file/d/11dHBGMNQ7shLGJERoRyjMea0pix2dAFq/view?usp=drive_link)
* [Transcript](https://github.com/user-attachments/files/33265176/episode-230_-detecting-one-bad-access-among-billions-Oct-09-2026-restream.txt)

