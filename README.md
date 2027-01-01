# Manaz Afzal
Applied AI · Melbourne, Australia

I design AI workflows and test when a person needs to step in. My background in ERP business development and property consulting informs my interest in decisions, evidence and operational risks. I use AI coding tools to implement and test my independent projects.

[Portfolio](https://manazafzal.com.au/) · [Architecture overview](https://manazafzal.com.au/architecture/) · [CV](https://manazafzal.com.au/cv/) · [LinkedIn](https://www.linkedin.com/in/manazafzal/) · [Email](mailto:hello@manazafzal.com.au)

## Start here — source repositories

The six flagship systems and eight supporting studies are organised across **three source repositories**. NOUS and SGR Audio are separate projects. This profile README is the sixth public repository; it is an index, not an application.

| Repository | Contents | Review |
|---|---|---|
| [Frontier Enterprise AI](https://github.com/manazafzal/frontier-enterprise-ai) | Agent Gateway, Release Gate, Decision Register + five supporting studies | [Architecture](https://github.com/manazafzal/frontier-enterprise-ai/blob/main/controls/architecture.md) · [Tests](https://github.com/manazafzal/frontier-enterprise-ai/actions) |
| [Enterprise AI Systems Lab](https://github.com/manazafzal/enterprise-ai-systems-lab) | DataChronos, Incident Atlas + three supporting studies | [Reproduction guide](https://github.com/manazafzal/enterprise-ai-systems-lab#reproduce-this-retained-source) · [Tests](https://github.com/manazafzal/enterprise-ai-systems-lab/actions) |
| [ProofWeave](https://github.com/manazafzal/proofweave) | Reviewer-capacity scheduling with durable reservations and bounded correction planning | [Implementation](https://github.com/manazafzal/proofweave/tree/main/v3) · [Tests](https://github.com/manazafzal/proofweave/actions) |
| [NOUS](https://github.com/manazafzal/nous-local-ai-game) | Independent local AI game for interactive livestreams; recorded demo and CPU inference | [Architecture](https://github.com/manazafzal/nous-local-ai-game/blob/main/docs/architecture.md) · [Tests](https://github.com/manazafzal/nous-local-ai-game/actions) |
| [SGR Audio Concept](https://github.com/manazafzal/sgr-audio-concept) | Independent cinematic visual-design concept and sanitised front-end snapshot | [Design and provenance](https://github.com/manazafzal/sgr-audio-concept#what-this-repository-contains) |
| [Profile index](https://github.com/manazafzal/manazafzal) | This README; navigation only | [All systems and studies](https://github.com/manazafzal/frontier-enterprise-ai/blob/main/PORTFOLIO.md) |

## Six flagship systems — direct paths

| System | Problem | Demo | Source |
|---|---|---|---|
| Agent Gateway | Permit legitimate agent actions while enforcing approval boundaries | [Open](https://manazafzal.com.au/frontier/agent-gateway/verify/) | [Engine](https://github.com/manazafzal/frontier-enterprise-ai/blob/main/apps/agent-gateway.mjs) · [Architecture](https://github.com/manazafzal/frontier-enterprise-ai/blob/main/docs/agent-gateway.md) |
| Release Gate | Check model changes against quality and critical-case thresholds | [Open](https://manazafzal.com.au/release-review/) | [Engine](https://github.com/manazafzal/frontier-enterprise-ai/blob/main/apps/release-gate-review.mjs) |
| Decision Register | Hold decisions when required evidence is incomplete | [Open](https://manazafzal.com.au/decision-register/v3/#workbench) | [Implementation notes](https://github.com/manazafzal/frontier-enterprise-ai/blob/main/docs/decision-register.md) · [Study](https://github.com/manazafzal/frontier-enterprise-ai/tree/main/studies/decision-register-v3) |
| DataChronos | Reconstruct financial revisions as of a point in time | [Open](https://manazafzal.com.au/apps/datachronos/v3/) | [Source](https://github.com/manazafzal/enterprise-ai-systems-lab/tree/main/products-stage/datachronos/v3) |
| Incident Atlas | Investigate a fault without inventing missing evidence | [Open](https://manazafzal.com.au/apps/incident-atlas/v3/) | [Source](https://github.com/manazafzal/enterprise-ai-systems-lab/tree/main/products-stage/incident-atlas/v3) |
| ProofWeave | Schedule reviews while reserving capacity for corrections | [Open](https://manazafzal.com.au/experiment/) | [Source](https://github.com/manazafzal/proofweave/tree/main/v3/engine) |

[Eight supporting studies](https://manazafzal.com.au/lab/) · [Cross-system verification](https://github.com/manazafzal/frontier-enterprise-ai/blob/main/evidence/master-closure/2026-12-31-final.json) · [Recorded scenario tests](https://github.com/manazafzal/frontier-enterprise-ai/blob/main/evidence/scenario-assurance/README.md)

<details>
<summary>Example: what happens after a model flags a message?</summary>

In a retrospective study of 360 Banking77 messages, a classifier caught 179 of 180 study-labelled alerts. With one simulated reviewer, 142 true alerts got a slot; with two, 179 did. The missed message never reached the queue. Timing and reviewer capacity are simulated, not customer outcomes.

[Model comparison](https://github.com/manazafzal/frontier-enterprise-ai/tree/main/studies/alert-triage) · [Scheduling assumptions](https://github.com/manazafzal/proofweave)

</details>

The systems are bounded independent demonstrations using public or fictional data. The public workbenches expose selected capabilities; the source repositories contain additional local implementations and reproducible evidence. No customer deployment, independent human validation or production certification is claimed.
