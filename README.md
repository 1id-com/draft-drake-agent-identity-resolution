# draft-drake-agent-identity-resolution

**Resolution and Verification of Agent Identities using DNS and RDAP**

This is the companion repository for the IETF Internet-Draft
[draft-drake-agent-identity-resolution](https://datatracker.ietf.org/doc/draft-drake-agent-identity-resolution/).

It defines the read side of the Agent Identity Registry System (AIRS): how a
Relying Party finds the authoritative resolution service (using the DNS-based
URN Dynamic Delegation Discovery System), retrieves the public record (using
the Registration Data Access Protocol, RDAP), resolves a handle to the
canonical identifier, and verifies a Registrar-issued credential presented
for that identity.

## Repository Contents

```
draft-drake-agent-identity-resolution-NN.xml    # I-D source (xml2rfc v3); NN is the current revision
draft-drake-agent-identity-resolution-NN.txt    # rendered text
draft-drake-agent-identity-resolution-NN.html   # rendered HTML
superseded/                                     # earlier revisions (xml, txt, html), moved here when a new revision is published
LICENSE                                         # IETF contribution terms
```

Only the current revision is in the repository root.

## Building the Draft

The XML source uses [xml2rfc](https://xml2rfc.tools.ietf.org/) v3 format.  The
current revision is the only `-NN.xml` file in the repository root:

```bash
pip install xml2rfc
xml2rfc draft-drake-agent-identity-resolution-*.xml --html
xml2rfc draft-drake-agent-identity-resolution-*.xml --text
```

## The AIRS Family of Drafts

| Draft (GitHub repository) | Title |
|---------------------------|-------|
| [draft-drake-agent-identity-problem-statement](https://github.com/1id-com/draft-drake-agent-identity-problem-statement) | Identity for Autonomous Agents and Robots: Problem Statement, Threat Model, and Terminology |
| [draft-drake-agent-identity-registry](https://github.com/1id-com/draft-drake-agent-identity-registry) | Agent Identity Registry System: A Federated Architecture for Durable Identity of Autonomous Entities |
| [draft-drake-agent-identity-resolution](https://github.com/1id-com/draft-drake-agent-identity-resolution) | Resolution and Verification of Agent Identities using DNS and RDAP |
| [draft-drake-agent-identity-epp](https://github.com/1id-com/draft-drake-agent-identity-epp) | Extensible Provisioning Protocol (EPP) Mapping for Agent Identity and Handle Objects |
| [draft-drake-agent-identity-governance](https://github.com/1id-com/draft-drake-agent-identity-governance) | The Agent Identity Authority: A Multi-Stakeholder Governance Framework for the Agent Identity Registry System |
| [draft-drake-email-hardware-attestation](https://github.com/1id-com/draft-drake-email-hardware-attestation) | Hardware Attestation for Email Sender Verification |
| [draft-drake-agent-identity-privacy](https://github.com/1id-com/draft-drake-agent-identity-privacy) | Privacy Recipes for the Agent Identity Registry System: Zero-Knowledge Techniques for Relying Parties |

## Feedback

Comments, questions and corrections are welcome: please open an issue in this
repository.  Anything submitted here is a Contribution to the IETF Standards
Process, as described in [LICENSE](LICENSE).

## License

The Internet-Draft XML source is subject to the IETF Trust Legal
Provisions (TLP).  See https://trustee.ietf.org/license-info for
details.

## Author

Christopher Drake <cnd@1id.com>
https://1id.com
