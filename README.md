# AFG protocol research

This repository collects interoperability questions for independently governed agents. No wire format, compatibility certification or adopted specification has been released here.

## Proposed roadmap

| Stage | Public deliverable | Review criterion |
| --- | --- | --- |
| Compare terminology | Glossary of roles and commitments | Two organizations can describe the same scenario consistently |
| Define interactions | Draft interaction profiles | Each party can identify the requested action and authority |
| Evaluate behavior | Synthetic scenarios | Reviewers can distinguish permitted, denied and unresolved outcomes |
| Review a draft | Versioned proposal and feedback record | Assumptions, limitations and unresolved objections are documented |

## Example review question

A provider accepts a reservation. The buyer later revokes the agent’s permission to execute it. How should both parties distinguish a recorded agreement from permission to act?

A useful proposal identifies the actors, initial permissions, change in policy, expected observable outcome and a counterexample. Link public evidence and state which assumptions could fail.

See the [framework](https://github.com/agentic-federation-global/afg-framework) and [evaluation scenarios](https://github.com/agentic-federation-global/reference-implementation).

## Research publications

Yohannes Getahun Gebre · Zenodo · 18 December 2026 · Version 1.0

- [Federated Agent Agreements with Conditional Resource Reservations](https://doi.org/10.5281/zenodo.25397832) examines how agents can reserve limited resources for mutually exclusive commitments and check authority again before execution.
- [Distributed Cumulative Information Exposure Control Across Independently Governed Autonomous Agent Federations](https://doi.org/10.5281/zenodo.25398478) examines how individually permitted disclosures can collectively reveal sensitive information across organizations.

Both reports describe proposed approaches with preliminary local validation. Independent replication and operational evaluation remain open research questions.

## Participation

[Research & Publications](https://agenticfederation.org/research) · [Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Security](SECURITY.md) · [Documentation conventions](docs/CONVENTIONS.md)

Use the proposal form for public feedback. Keep sensitive information out of issues and pull requests. Repository licensing remains pending founder approval.
