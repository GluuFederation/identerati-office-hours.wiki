
* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO Gluu
* Guest: [Ralph Bragg](https://www.linkedin.com/in/ralphbragg/overlay/background-image/), Co-Founder/CTO Raidiam
* Co-Host: [Dick Hardt](https://www.linkedin.com/in/dickhardt/), Founder Hello

[Linkedin Event](https://www.linkedin.com/events/episode005-04-11-2024bestpracti7183247203325427712/)

## Short Title < 50 Char

Best Practices for Client Authn

## Long Title

Identerati Office Hours Livestream - Episode 5 - Best Practices for Client Authn

## Description

API developers are familiar with "client credentials"--normally a `client_id` and `client_secret`. In OAuth, client authentication happens at the token endpoint. OpenID Connect Core [defines](https://www.linkedin.com/in/justin-smith-engineer/) five possible mechanisms for client authentication: 
* client_secret_basic
* client_secret_post
* client_secret_jwt
* private_key_jwt
* none

NOTE: PKCE is not a client authn method! It's more accurately a kind of `state`.

[Nat Sakimura](https://www.linkedin.com/in/natsakimura/) presented a nice security summary of these different mechanisms in 2017: 

![image](https://github.com/GluuFederation/identerati-office-hours/assets/3717101/2706f932-9b22-425e-b023-413aa0d33c8d)
 
So in the past seven years, you'd expect developers to be moving toward `private_key_jwt` client authentication, right? 

Except they really aren't. 

In this episode, we'll dive into best practices for client authentication. Is `private_key_jwt` really so hard? And if we're moving in this direction, how can we achieve more efficiency, especially with regard to managing trust with clients?

## Homework 

* [RFC 7523](https://www.rfc-editor.org/rfc/rfc7523.txt)  JSON Web Token (JWT) Profile for OAuth 2.0 Client Authentication and Authorization Grants 
* Software Statement docs in the [UK Open Banking DCR Spec](https://openbanking.atlassian.net/wiki/spaces/DZ/pages/36667724/OpenBanking+OpenID+Dynamic+Client+Registration+Specification+-+v1.0.0-rc2#OpenBankingOpenIDDynamicClientRegistrationSpecification-v1.0.0-rc2-SoftwareStatementAssertion(SSA))

* [Linkedin Post](https://www.linkedin.com/posts/tauseeffayyaz_systemdesign-coding-interviewtips-activity-7182853121495154688-LZVi)

![image](https://github.com/GluuFederation/identerati-office-hours/assets/3717101/a9ad6b8e-2ced-4f75-a4f8-1b27d5792b52)

### Client Authn Process

##### Current 
* Find developer portal
* Create client and download `client_id` / `client_secret`
* Enter `client_id` / `client_secret` into app, probably in the clear
* Call token API with BASIC / POST 

#### Future
One time: 
1. Generate a keypair and store it in something like a `p12` keystore file
2. Output keys as `jwks` 
3. Perform DCR: set `jwks` param (or point to hosted jwks via `jwks_url`)

For each token request:
1. Generate JSON payload and RS256 sign JWT with JWK from JWKS
2. send request to Token Endpoint with params
    * client_assertion_type=`urn:ietf:params:oauth:client-assertion-type:jwt-bearer`
    * client_assertion=`JWT HERE`

Sample JWT:

Header:
```
{
  "alg": "RS256",
  "typ": "JWT",
  "kid": "<kid here>"
}
```
Payload:
```
{
  "iss": "28d0-4522-b10c-a4902c71c2f8",
  "sub": "28d0-4522-b10c-a4902c71c2f8",
  "aud": "<token endpoint here>",
   "jti": "864f-49c4-aae6-7bfa7af73457",
  "iat": 1516239022,
  "exp": 1516759000 
}
```

## Livestream Audio Archive

[Will Be Here](.)


