## Title: CNCF Cedar Update

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [John Kastner](https://www.linkedin.com/in/john-kastner-906378174/), Senior Applied scientist in Automated Reasoning  at AWS

## Channels

* [Linkedin Event](https://www.linkedin.com/events/7486155813871570944)
* [Youtube Video](https://www.youtube.com/live/AjjI88INORc)
* [Short](https://youtube.com/shorts/DnbnwqyrnWg)

## Description 

Since joining the CNCF, Cedar is evolving from an AWS-originated policy language into a vendor-neutral community project with broader governance and a growing ecosystem. We’ll explore how Cedar’s verification-guided foundations—expressive policies, predictable performance, and automated analysis—are finding adoption across application authorization, Kubernetes, databases, and AI-agent security. Where is the community taking Cedar next, and can CNCF stewardship establish it as a common authorization layer for cloud-native systems?

## Homework 

* [How we built Cedar: A verification-guided approach](https://www.amazon.science/publications/how-we-built-cedar-a-verification-guided-approach)
* [Cedar: A new language for expressive, fast, safe, and analyzable authorization](https://www.amazon.science/publications/cedar-a-new-language-for-expressive-fast-safe-and-analyzable-authorization)
* [Emina Torlak](https://www.linkedin.com/in/emina-torlak-00451013/) presentation at AWS ReInvent  [The Science behind the Cedar Policy Engine Design](https://www.youtube.com/watch?v=k6pPcnLuOXY&t=1779s) - 23 min video
* [AWS re:Inforce 2025 - How MongoDB uses Cedar policy language for fine-grained authorization](https://youtu.be/Ui7cFy23Y9o?si=CSyMaoAKksBlq379)
* Amazon Science Article (Background): [A gentle introduction to automated reasoning](https://www.amazon.science/blog/a-gentle-introduction-to-automated-reasoning)

## Takeaways

* ⚡ CNCF membership will help Cedar move beyond its AWS origins, but Amazon still provides the key resources that make it possible--i.e. without the dream team of formal reasoning innovating and maintaining it, Cedar wouldn't be possible. Almost every successful open source project needs some organization to drive it forward, and Cedar is no exception.

* ⚡ Analyzability is Cedar's most important differentiator, but are the Cedar Rust analysis tools up to the job? How can organizations turn formal reasoning into simple, “push-button” answers that ordinary developers and auditors can use without writing formal specifications.

* ⚡ AI agents and MCP may become Cedar’s strongest adoption path. Cedar can derive schemas from MCP tool definitions, govern which tools agents may invoke, and formally identify whether an AI-generated policy change makes particular actions more or less permissive. See also the recent announcement about Project Dogwood which is Cedar-adjacent.

* ⚡ Open source and community governance is a requirement for adoption, but it doesn't necessarily lead to adoption. Adoption requires community outreach, tools, packaging, tutorials, case studies, and strategic planning. The CNCF provides some of the metaphorical lanes, but the project must still drive everything.

## Livestream Archive

* [Audio](https://drive.google.com/file/d/1mEtQPz2NZ9v98pEcGQnW46QXmz6R5FeB/view?usp=drive_link)
* [Transcript](https://github.com/user-attachments/files/30803867/episode-213_-cncf-cedar-update-Aug-06-2026-restream.txt)
