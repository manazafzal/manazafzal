# Manaz Afzal

Applied AI · Melbourne, Australia

I design AI workflows and test when a person needs to step in. My work in property consulting taught me to ask which evidence supports a decision and what happens if it changes.

[Portfolio](https://manazafzal.com.au/) · [CV](https://manazafzal.com.au/cv/) · [LinkedIn](https://www.linkedin.com/in/manazafzal/) · [Email](mailto:hello@manazafzal.com.au)

## What happens after a model flags a message?

In a retrospective study of 360 Banking77 messages, a classifier caught 179 of 180 labelled alerts. I passed the flags to a review scheduler. With one simulated reviewer, 142 alerts got a slot. With two, 179 did. The missed message never reached the queue.

[Inspect the model comparison](https://github.com/manazafzal/frontier-enterprise-ai/tree/main/studies/alert-triage) · [Check the scheduling assumptions](https://github.com/manazafzal/last-review-slot)

## Explore the work

| Question | Open the demo | Inspect the implementation |
|---|---|---|
| Should a more accurate model ship if it misses more alerts? | [Release Gate](https://manazafzal.com.au/release-review/) | [Paired evaluation](https://github.com/manazafzal/frontier-enterprise-ai/blob/main/apps/release-gate-review.mjs) |
| Can a team review a draft and still handle a correction? | [ProofWeave](https://manazafzal.com.au/experiment/) | [Scheduling engine](https://github.com/manazafzal/last-review-slot/tree/main/v3/engine) |
| Which amount was known at the time? | [DataChronos](https://manazafzal.com.au/apps/datachronos/v3/) | [Revision ledger](https://github.com/manazafzal/enterprise-ai-systems-lab/tree/main/products-stage/datachronos/v3) |
| What evidence is still missing? | [Decision Register](https://manazafzal.com.au/decision-register/v3/#workbench) | [Source evidence](https://github.com/manazafzal/frontier-enterprise-ai/tree/main/studies/decision-register-v3) |
| What did an agent have permission to do? | [Agent Gateway](https://manazafzal.com.au/frontier/agent-gateway/verify/) | [Policy engine](https://github.com/manazafzal/frontier-enterprise-ai/blob/main/apps/agent-gateway.mjs) |
| Which repairs mattered in a simulated outage? | [Incident Atlas](https://manazafzal.com.au/apps/incident-atlas/v3/) | [Investigation logic](https://github.com/manazafzal/enterprise-ai-systems-lab/blob/main/products-stage/incident-atlas/v3/diagnosis.py) |

[Eight supporting studies](https://manazafzal.com.au/lab/) · [Architecture](https://manazafzal.com.au/architecture/) · [Recorded scenario tests](https://github.com/manazafzal/frontier-enterprise-ai/blob/main/evidence/scenario-assurance/README.md)

I led the design and evaluation and used AI tools to implement and test the code. The projects use public or fictional data. The demos show selected capabilities. None has independent human validation or a customer deployment.
