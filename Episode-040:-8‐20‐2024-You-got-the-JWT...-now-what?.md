## Title: You got the JWT... now what?

* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org/)
* Guest: [Gabriel Manor - Liechtman](https://www.linkedin.com/in/gemanor/), Engineering Leader at [Permit.io](https://www.permit.io/)
* Co-Host: [Alexandre Babeanu](https://www.linkedin.com/in/ababeanu/), CTO [3Edges](https://www.3edges.com/)

[Linkedin Event](https://www.linkedin.com/events/episode40-yougotthejwt-nowwhat7224511847792623616/)

## Description 

Once you have obtained a JSON Web Token (JWT), the next steps involve understanding, securely storing, and effectively using it for authentication and communication within your web application. A JWT comprises three parts: the Header, Payload, and Signature. It is crucial to store the JWT securely on the client-side, often in local storage or an HTTP-only cookie, to prevent cross-site scripting (XSS) attacks. For API requests, the JWT should be included in the Authorization header using the Bearer schema. On the server-side, you must verify the token’s signature, check its expiration, and validate its claims to ensure its authenticity and relevance. Handling token expiration through refresh tokens, decoding the JWT to access user information, and protecting your endpoints with role-based access control (RBAC) are essential steps to maintain security. Additionally, monitoring and logging JWT usage are vital for auditing and troubleshooting. Proper handling of JWTs ensures the security and efficiency of your authentication processes, safeguarding your application against potential vulnerabilities.

## Homework 

* [JWTs Aren’t Made for Authorization](https://www.permit.io/blog/jwts-arent-made-for-authorization)

## Takeaways 

* TBD

## Livestream Audio Archive

[Will be Here](.)