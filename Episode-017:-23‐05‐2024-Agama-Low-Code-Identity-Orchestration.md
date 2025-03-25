
* Host: [Mike Schwartz](https://www.linkedin.com/in/nynymike/), Founder/CEO [Gluu](https://gluu.org)
* Guest: [Prabath Siriwardena](https://www.linkedin.com/in/prabathsiriwardena/), Senior Developer at [DevRev](https://devrev.ai/)
* Co-Host: [Dhaval Desai](https://www.linkedin.com/in/dhavaltdesai/), Gluu Community Manager

### Channels

* [Linkedin Event](https://www.linkedin.com/events/episode017-agamalowcodeidentity7194495147680702465/theater/)
* [Youtube Video](https://www.youtube.com/live/E3bNJioYWXw?si=ROhNPGDpExuCs29p)

## Description

Agama is a domain specific language ("DSL") for identity orchestration. It's governed at the Linux Foundation [Janssen Project](https://jans.io).  There is also an Agama project archive format, which is a standard way to package all the assets required by an IDP to run an Agama Project. The Agama DSL is "IDP-neutral"--any IDP could use it, although Jans Auth Server and Keycloak are currently the only IDPs where it's possible to run an Agama Project. In this Identerati Office Hours, Mike will present the current state of Agama with help from Dhaval and get feedback from Prabath about the current challenges for Agama and low code identity orchestration in general.

## Homework 

* [Agama Docs](https://docs.jans.io/head/agama/introduction/)
* [Agama Landing Page](https://gluu.org/agama-lab)
* [Agama Project of the Week Videos](https://gluu.org/agama-project-of-the-week/)
* [Agama Lab](https://cloud.gluu.org/agama-lab)

## Takeaways

* Real-time debugging would be nice. This might be more of an IDP feature then an Agama feature per se. Could the Agama transpiler provide some runtime interface to get back debug info or to insert a break? Also, an Agama policy language extension for Visual Studio Code would be nice, not necessarily as an alternative to the drag and drop interface, but for people who are reviewing the actual Agama source code. 

* Gluu is targeting Agama support for both Keycloak and Janssen Auth Server. This would make Agama the only identity orchestration solution that runs on more then one IDP. Mike is not sure if any other IDPs will adopt it, perhaps because as Prabath points out, vendors might not want easy portability of this kind of custom code.

* In both the Jans and Keycloak implementations, an Agama Flow is invoked by specifying the `acr_values` param of an [OpenID Connect Authn Request](https://openid.net/specs/openid-connect-core-1_0.html#AuthRequest). It could be possible to invoke a flow in another way, but that would be up to the IDP.

* The four "special" agama commands or "blocks" are : RRF, RFAC, Trigger and Call. The rest of Agama will look pretty similar to other programming languages. You could think of Agama as a very tight interface that facilitates re-use of code.

## Livestream Audio Archive

[Here](https://drive.google.com/file/d/1v1UBu_UVVEXwffuHUN8ruf4LTWgsu2A4/view?usp=sharing)