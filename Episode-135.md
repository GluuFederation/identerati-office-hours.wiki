## Title: Cedar Analysis Toolkit

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Spencer Erickson](https://www.linkedin.com/in/spencer-erickson/), AWS Senior Product Manager Technical
* Guest: [Liana Hadarean](https://www.linkedin.com/in/liana-h-ab5a7a21/), AWS Principal Applied Scientist

## Channels

* [Linkedin Event](https://www.linkedin.com/events/episode135-cedaranalysistoolkit7354268471108538369/theater/)
* [Youtube Video](https://www.youtube.com/live/wtdbLLUKXTw?si=sb5yiDba19STUUY3)

## Description 

Dive into **Cedar Analysis**, AWS’s new open-source toolkit designed to give developers rigorous insight into their Cedar authorization policies. Learn how the **Cedar Symbolic Compiler** translates your policies into SMT-friendly mathematical formulas with formal soundness and completeness guarantees, thanks to Lean-based proofs. Discover how the **Cedar Analysis CLI** can automatically compare policy sets, detect unintended permission changes, uncover conflicts, and spot redundancies. 

## Homework 

* [Introducing Cedar Analysis: Open Source Tools for Verifying Authorization Policies](https://aws.amazon.com/blogs/opensource/introducing-cedar-analysis-open-source-tools-for-verifying-authorization-policies/)

* [Emina Torlak](https://www.linkedin.com/in/emina-torlak-00451013/) presentation at AWS ReInvent  [The Science behind the Cedar Policy Engine Design](https://www.youtube.com/watch?v=k6pPcnLuOXY&t=1779s) - 23 min video

* [AWS re:Inforce 2025 - How MongoDB uses Cedar policy language for fine-grained authorization](https://youtu.be/Ui7cFy23Y9o?si=CSyMaoAKksBlq379)

* Amazon Science Article (Background): [A gentle introduction to automated reasoning](https://www.amazon.science/blog/a-gentle-introduction-to-automated-reasoning)

## Takeaways 

TBD

## Livestream Audio Archive

[Will be Here](.)

## Generated questions

1. **Production Deployment Reality**: With ~1.17 million downloads and companies like MongoDB and StrongDM using Cedar in production, what specific types of security compliance requirements (SOC 2, ISO 27001, PCI DSS) are organizations currently meeting with Cedar? Can you share concrete examples of compliance audit outcomes?

2. **Tooling Gaps Assessment**: The CLI is described as a "reference implementation" representing "just a subset of potential analysis capabilities." What are the most critical missing analysis capabilities that organizations need to satisfy enterprise security frameworks? How far are we from having production-ready tooling for comprehensive compliance verification?

3. **Scale and Performance Boundaries**: At what scale of policies and complexity do the current SMT solver approaches become impractical? Have you identified performance bottlenecks that would prevent organizations from using Cedar Analysis for large-scale enterprise authorization systems required by compliance frameworks?

### Compliance Framework Integration

4. **Universal Policy Statements**: How close are we to being able to express common compliance requirements (like "separation of duties," "least privilege," or "data classification access controls") as verifiable universal statements in Cedar? What percentage of typical SOC 2 Type II controls could be automatically verified today?

5. **Audit Trail and Evidence Generation**: Security compliance often requires demonstrating continuous monitoring and evidence collection. How does Cedar Analysis integrate with audit logging and compliance reporting workflows? Can it generate the formal proofs and documentation that auditors expect?

6. **Policy Governance Integration**: Enterprise compliance requires policy lifecycle management, approval workflows, and change control. How does the current Cedar ecosystem support the governance processes that compliance frameworks mandate?

### Real-World Implementation Challenges

7. **Legacy System Integration**: Most organizations have existing authorization systems and can't start from scratch. What's the practical path for organizations to adopt Cedar for compliance purposes when they have legacy IAM systems, custom RBAC implementations, or existing policy engines?

8. **Organizational Readiness**: The formal verification aspects require mathematical sophistication. What level of technical expertise do organizations need in-house to effectively use Cedar Analysis for compliance purposes? Is this realistic for typical enterprise security teams?

9. **Completeness vs. Practicality Trade-offs**: While Cedar Analysis provides mathematical guarantees, real-world authorization often involves external systems, dynamic data, and runtime conditions. How do organizations bridge the gap between Cedar's formal model and the messy reality of enterprise systems for compliance purposes?

### Future Roadmap and Investment

10. **Commercial Tooling Evolution**: Given that this is a research-grade release, what's the timeline for enterprise-ready tooling that compliance officers and security teams can confidently deploy? Are there commercial partners developing production-grade analysis tools?

11. **Standardization and Certification**: Are there efforts underway to get Cedar Analysis approaches recognized by compliance frameworks or security standards bodies? What would it take for auditors to accept Cedar-based verification as sufficient evidence for security controls?

12. **Risk and Liability Considerations**: When organizations rely on Cedar Analysis for compliance, who bears the liability if the formal verification misses a security issue or if there's a gap between the Cedar model and actual system behavior? How should organizations think about the risk profile of adopting these tools for compliance-critical authorization decisions?
