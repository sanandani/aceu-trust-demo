# Entra v0.1 scoring note

This is a historical note for the bundled `aceu-entra-trust` package. That package's weighted total and bands are a pragmatic triage heuristic. They are **not** an ACE-U assessment and must not be presented as one. The v0.1 implementation is maintained in the [canonical `entra-trust-demo` repository](https://github.com/sanandani/entra-trust-demo).

ACE-U's conceptual framing treats Authenticity, Credibility, Empathy, and Uniqueness as four separate, non-compensatory checks. This framework has not been empirically validated. The synthetic-profile API in this repository illustrates the four dimensions separately and does not calculate a combined total.

The Entra package reads workload-identity data and its rules depend on the completeness and freshness of Microsoft Graph data and configured permissions. Its output is only a transparent triage aid, not proof of trust, security, or compliance. Do not use it to make decisions about people.
