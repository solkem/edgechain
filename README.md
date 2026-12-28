# EdgeChain

> **Prove quality. Keep privacy. Own rewards.**
>
> AI-powered, privacy-preserving microclimate intelligence for smallholder and independent agriculture, built on Midnight's zero-knowledge infrastructure.

EdgeChain is an open-source **research-to-practice initiative** at the intersection of privacy-preserving Edge AI, decentralized IoT, and participant-controlled intelligence. Agriculture is its initial application and validation domain.

### Our North Star

> **How can emerging intelligence technologies enhance the productive capabilities of independent economic actors while preserving their autonomy, privacy and ability to participate in collective learning?**

This question guides the research beyond any particular model, device, blockchain or application. EdgeChain investigates how smaller, independent producers can benefit from intelligence technologies in their own operating environments, without making centralized data custody or collective participation a condition of access.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Midnight Testnet](https://img.shields.io/badge/Midnight-Network-8B5CF6)](https://midnight.network)
[![Python Lab CI](https://github.com/solkem/edgechain/actions/workflows/python-lab-ci.yml/badge.svg)](https://github.com/solkem/edgechain/actions/workflows/python-lab-ci.yml)

**Live app:** [edgechain-midnight.fly.dev](https://edgechain-midnight.fly.dev)  
**Blog:** [DisruptiveIoT.org](https://disruptiveiot.org)  
**Contact:** [Solomon Kembo](https://linkedin.com/in/solomonkembo)

**Explore:** [Research motivation](#research-motivation-and-intellectual-foundations) · [Three dimensions of intelligence](#three-dimensions-of-intelligence) · [PASS framework](#pass-research-framework) · [Research strategy](#research-strategy) · [Agricultural pilots](#agricultural-pilots) · [Current MVP](#current-mvp-and-research-platform) · [Publication agenda](#research-publication-agenda) · [Technology horizon](#evolving-technological-landscape) · [Architecture](#architecture) · [Collaboration](#collaboration-and-resourcing) · [Local development](#local-development)

**At a glance (December 2026):**

| Area | Status and evidence |
|---|---|
| Research foundations | Published research from 2020 and 2023; see [Research Lineage](#research-lineage). |
| Applied platform | Farmer-facing MVP and coordinator workflow; observations currently include manual inputs. |
| Experimental platform | Synthetic federated-learning and oversight experiments; prototype/testnet privacy infrastructure. See [codebase status](CODEBASE_STATUS.md). |
| Odzi, Zimbabwe | Existing farmer-facing development and engagement; field validation and hardware expansion remain in progress or planned. |
| Maryland, United States | Proposed independent agricultural pilot; stakeholder discovery and recruitment, not an established field deployment. |
| Outcomes | Agricultural impact, economic viability, production privacy guarantees and broader replication remain to be evaluated. |

---

## Research Motivation and Intellectual Foundations

Emerging AI, data and automation technologies may improve productivity, but the ability to adopt and benefit from them is uneven. For independent producers, access to intelligence is not the same as access to intelligence that reflects their actual circumstances. Nor does access necessarily imply control over the resulting data, models, decisions or infrastructure.

### Methodological foundation: diagnostics before prescription

EdgeChain draws particularly on Dani Rodrik's [Diagnostics Before Prescription (2010)](https://doi.org/10.1257/jep.24.3.33) and the Growth Diagnostics framework developed with Ricardo Hausmann and Andrés Velasco. The central insight is that development constraints differ across economies and that interventions should be selected in response to the constraints that actually bind in a particular context, rather than prescribed from a universal sectoral or technological model.

EdgeChain applies this reasoning by analogy at the level of independent producers and pilot communities: identify the constraints to productive activity, investigate their local causes, and evaluate whether emerging intelligence technologies can address them. The research does not assume that every producer needs the same technology, or that edge processing, cooperative learning, or agricultural automation is always beneficial.

**Universal questions. Context-specific answers.** Generalize the research framework and evaluation methods, not the circumstances of its participants.

Rodrik's later work on technological change and global value chains extends this rationale: changing technologies can reshape the productive opportunities available to different economies. Ndii's agriculture-led development thesis provides a complementary, sector-specific hypothesis for investigation, not a universal prescription for African economies. The relevance of agricultural productivity and other potential constraints must be examined in their own economic and institutional contexts.

### Selected research foundations

| Reference | Relevance to EdgeChain |
|---|---|
| **Dani Rodrik (2010), [Diagnostics Before Prescription](https://doi.org/10.1257/jep.24.3.33)** | Primary methodological reference: identify context-specific binding constraints before choosing remedies; informs pilot discovery and evidence-led selection of interventions. |
| Dani Rodrik (2018), [New Technologies, Global Value Chains, and Developing Economies](https://www.nber.org/papers/w25164) | Examines how technology and global value chains alter traditional labor-intensive development opportunities, informing assessment of evolving productive capabilities. |
| David Ndii (2022), [Africa's Infrastructure-Led Growth Experiment Is Faltering. It Is Time to Focus on Agriculture](https://carnegieendowment.org/research/2022/12/africas-infrastructure-led-growth-experiment-is-faltering-it-is-time-to-focus-on-agriculture?center=global) | Motivates investigation of smallholder agricultural productivity as one possible development pathway in sub-Saharan Africa; its applicability and relative priority depend on local conditions. |
| Raissa Fabregas, Michael Kremer and Frank Schilbach (2019), [Realizing the Potential of Digital Development: The Case of Agricultural Advice](https://doi.org/10.1126/science.aay3038) | Reviews empirical evidence and limitations of digital agricultural advice, motivating evaluation of useful, accessible information. |
| FAO (2022), [The State of Food and Agriculture: Leveraging Automation in Agriculture for Transforming Agrifood Systems](https://www.fao.org/3/cb9479en/cb9479en.pdf) | Examines opportunities and barriers to inclusive agricultural automation. |
| World Bank, [Digital Progress and Trends Report 2025: Strengthening AI Foundations](https://www.worldbank.org/en/publication/dptr2025-ai-foundations/report) | Emphasizes connectivity, compute, context (including locally relevant data) and competency as foundations for AI adoption. |
| University of Maryland (2026), [Facing Water Shortages, Local Farmers Tap Into Tech to Save Money, Boost Yield](https://www.agnr.umd.edu/news/facing-water-shortages-local-farmers-tap-tech-save-money-boost-yield) | Documents field-specific irrigation sensing and the limitations of advice drawn from different soil and climate conditions, illustrating a practical Maryland research context. |

These are external intellectual foundations, not endorsements, partnerships or evidence of EdgeChain's effectiveness. They motivate different aspects of the research; they do not settle debates about industrial policy, agriculture-led development, automation or the choice of technical architecture. The literature review will include competing explanations, limitations and domain-specific evidence. EdgeChain's own earlier publications are listed separately under [Research Lineage](#research-lineage).

---

## The Problem

Independent producers need timely, affordable and contextually relevant information to make productive decisions. In agriculture, regional weather, generic recommendations and existing advisory tools are useful starting points, but may not capture differences in soil, rainfall, crops, water availability, management practices or a farmer's accumulated experience.

Farm-level observations, such as soil moisture, rainfall, temperature and humidity, may improve decisions about irrigation and other farm activities. Whether the improvement justifies the cost and complexity of additional data collection is an empirical question.

Useful information can also be sensitive: location, production conditions, business practices and economic vulnerability may be inferred from agricultural data. Centralized collection and opaque model decisions can create concerns about privacy, data control, dependence and trust. Participants may have little reason to share data if the benefit to them is uncertain.

EdgeChain therefore investigates three related problems: contextual usefulness, appropriate control over intelligence infrastructure, and trustworthy voluntary knowledge exchange. Its research begins with a producer's real decision-making needs, rather than assuming that federated learning, blockchain, physical hardware or cooperative membership is necessary.

---

## Three Dimensions of Intelligence

| Dimension | Definition | Agricultural example |
|---|---|---|
| **Local intelligence — relevance** | Intelligence grounded in a participant's circumstances, environment, observations and accumulated knowledge. | An AI Farm Manager adapts guidance to a farmer's crop, field conditions and prior observations. This may use cloud or edge computing. |
| **Edge intelligence — proximity and control** | Intelligence processed near the source of data, potentially improving privacy, resilience, latency and control. | A farm-controlled device processes sensor observations locally, where the workload and resources permit. |
| **Cooperative intelligence — collective learning** | Intelligence enhanced through voluntary, appropriately governed learning or knowledge exchange among participants with relevant and complementary experiences. | Comparable farms opt in to benchmark or collaboratively improve a model, with suitable privacy safeguards. |

The dimensions are complementary but independent. A cloud-hosted assistant can be locally relevant; an edge device can run a generic model without local adaptation; and a cooperative model can use different computing architectures. Incorporating all three is not a prerequisite for usefulness.

**Cooperative intelligence is not cooperative farming.** Participants need not pool land, management, finances or raw farm data, join a formal agricultural cooperative or learn across dissimilar environments. A farmer can use the individual intelligence workflow without contributing to shared learning.

The research evaluates the individual and combined benefits and costs of these dimensions. If cooperative learning or edge processing does not improve a given use case, that result should inform the design rather than be treated as a failure to adopt the technology.

---

---

## PASS Research Framework

**PASS** is EdgeChain's research framework: four complementary pillars that define what the initiative investigates and how research outputs are made available for scrutiny. It is distinct from the overall research strategy, which determines how research is planned, resourced, executed, evaluated and communicated.

The framework connects the established research lineage to applied experiments, field validation and dissemination. The fourth pillar is cross-cutting.

| Research objective | Principal workstreams | Intended outputs |
|---|---|---|
| **P — Privacy-Preserving Edge AI** | Local/edge inference, Ndani Kit, federated learning, farmer-controlled data and portability | Reference implementations, comparative model evaluation, deployment guidance |
| **A — AI Oversight and Contribution Integrity** | MARS, adversarial FL evaluation, governance of AI-assisted oversight, human review | Reproducible experiments, baseline comparisons, audit methods, research manuscripts |
| **S — Selective Disclosure and Privacy-Preserving Coordination** | BRACE, ACR, hardware-backed credentials, nullifiers, Midnight, Freedom Nodes | Protocol specifications, threat models, security analyses, performance benchmarks |
| **S — Scientific Publication and Open Dissemination** | Literature review, rigorous experimental design, independent collaboration, reproducible research and publication | Technical reports, preprints where appropriate, peer-reviewed conference and journal submissions, open code and replication artifacts |

The fourth objective is a cross-cutting commitment: research results should be shared, critically evaluated, and made reproducible, including negative or inconclusive findings. Publication is an intended outcome, not a claim of acceptance or peer review.

---

## Research Strategy

The North Star defines the enduring question; PASS defines the research framework; the research strategy sets out how the questions will be investigated; the pilots supply contrasting real-world environments. The following is the current public strategic outline. A fuller, versioned research strategic plan and operational roadmap are planned, not represented as already published.

### Research questions and comparative evaluation

| Question | Proposed comparisons | Candidate evaluation measures |
|---|---|---|
| Does local intelligence improve individual decisions? | Existing farm practice, public weather and advisory tools, versus context-aware assistance using farm observations and history. | Recommendation relevance and accuracy against expert or observed evidence; usability, adoption, timeliness, irrigation decisions and resource use where measurable. |
| When does edge intelligence improve delivery or control? | Comparable workloads on centralized and local/edge infrastructure, where technically feasible. | Cost, latency, uptime, offline resilience, energy use, data exposure and portability. |
| Does cooperative intelligence add value beyond individual intelligence? | Local-only versus suitable centralized and collaborative/federated baselines; compare participants with relevant profiles and evaluate heterogeneous data. | Incremental predictive or decision performance, fairness, robustness, participation burden and privacy trade-offs. |
| Can contributions be verified without unnecessary disclosure? | Alternative credential, aggregation, oversight and proof approaches under explicit threat models. | Threat resistance, leakage, false acceptance/rejection, proof cost, auditability and human oversight. |

These are research hypotheses, not established EdgeChain results. Specific endpoints, sample sizes, agronomic measures, data policies and acceptance criteria will be agreed before substantive field studies with appropriate collaborators. Comparisons will account for crop, season, site, baseline tools and other confounding factors. Small feasibility pilots cannot by themselves establish causal yield or economic impact.

### Execution and evidence

1. **Diagnose before prescribing:** interview growers and advisers; document existing workflows, unmet needs, available alternatives, cost constraints and consent. Identify and test which constraints matter most in each pilot before selecting an intervention. Scope out problems already adequately solved.
2. **Review and design:** map relevant literature and prior art, specify experiments and threat models, choose appropriate benchmarks, define measures and seek agricultural and technical review.
3. **Prototype and evaluate:** use synthetic lab experiments for controlled technical questions; field evaluation only when suitable participants, permissions, equipment and safeguards are in place.
4. **Analyze and disseminate:** document uncertainty, negative results, costs and limitations; publish permitted reproducibility artifacts and seek independent review and publication.
5. **Iterate and transfer:** use findings, not the existence of a prototype, to decide whether to refine, discontinue or replicate an approach in other settings.

Field work requires site-specific consent, data governance and any applicable institutional or ethics review. Farmer-facing recommendations require agronomic review and appropriate human oversight; experimental advice is not a substitute for qualified agricultural guidance.

### Implementation and publication milestones

| Planning horizon | Focus | Evidence of progress |
|---|---|---|
| Early 2027 | Pilot partner engagement, research questions, protocol inventory, related-work review | Interview summaries, approved pilot scope, research questions, literature map |
| 2027 field season (subject to readiness) | Maryland and Odzi pilot activities; protocol and model evaluation | Documented consent and recruitment, calibrated measurements where available, benchmark results, limitations |
| 2027–2028 | Reproducible research artifacts and initial manuscript preparation | Versioned experimental code, protocols, technical reports, preprint or manuscript submissions where scientifically justified |
| 2028 onward | Independent replication, additional field sites and publication cycles, transferability and sustainable deployment | External evaluation, documented replication, publications if accepted, evidence-based expansion |

These are planning horizons, not commitments by any external collaborator or funding body. Milestones may change in response to farmer needs, funding, research results, and deployment readiness.

### Evolving technology as a strategic input

The research strategy will incorporate periodic horizon scanning of AI, data systems, edge computing and robotics, with adoption based on evidence rather than novelty. See [Evolving Technological Landscape](#evolving-technological-landscape).

---

## Agricultural Pilots

EdgeChain has two complementary, independently designed agricultural research tracks: **Maryland, United States**, and **Odzi, Manicaland, Zimbabwe**. They investigate shared research questions under different conditions; neither is intended to represent an entire country.

### Maryland, United States

**Preferred initial profile:** small commercial specialty-crop growers or market gardens, provided interviews confirm a genuine unmet problem and willingness to participate.

The potential focus is farm-specific microclimate intelligence and irrigation decision support in a setting with established Extension services, public weather infrastructure and commercial precision-agriculture tools. The research must therefore demonstrate incremental usefulness, affordability or autonomy relative to available alternatives, rather than recreate them.

- Engage independent growers, agricultural researchers and Extension professionals to identify decisions where farm-specific information could be useful.
- Evaluate the AI Farm Manager, Virtual Ndani Kit and physical sensing as appropriate to the selected needs.
- Compare context-aware assistance against existing practices and public baselines, then investigate edge deployment and optional collaborative learning if justified.
- Assess agricultural usefulness, reliability, cost, privacy, reproducibility and implications for water/resource management where measurable.
- Investigate relevant peer benchmarking or learning only if comparable growers express interest and an incremental benefit can be tested.

**Status:** proposed pilot, partner discovery and planning. Recruitment, institutional participation, funding, study scope and field deployment are not represented as secured. The choice of profile may change after discovery. No requirement exists for growers to join a farming cooperative.

### Odzi, Zimbabwe

The Odzi pilot in Manicaland focuses on accessible, context-aware farmer assistance and farmer-controlled agricultural intelligence, particularly under resource and connectivity constraints.

- Localized weather and AI-assisted farm guidance, including accessible language and workflows.
- Human-assisted observations through the Virtual Ndani Kit.
- Farmer and coordinator workflows and follow-up on practical recommendations.
- Continued development and validation of affordable physical sensing, connectivity resilience and privacy-preserving contribution mechanisms.
- Investigate voluntary learning among farmers with genuinely comparable conditions and needs where consent and evidence justify it.

**Status:** existing farmer-facing pilot development and engagement; broader hardware deployment, recruitment and field outcomes remain subject to validation.

- [Odzi field pilot repository](https://github.com/solkem/edgechain-pilot)
- [Virtual Ndani Kit and pilot design context](docs/VIRTUAL_NDANI_AI_FARM_MANAGER_PILOT_PIVOT_CONTEXT.md)

### Why two contrasting environments?

| Maryland | Odzi |
|---|---|
| Evaluate usefulness against existing agricultural tools, infrastructure and advisory services. | Evaluate accessible advice and affordable, context-aware workflows under more constrained resources and connectivity. |
| Investigate edge control and interoperability where they offer measurable advantages. | Investigate whether low-cost edge infrastructure, offline resilience and human-assisted inputs are practical. |
| Study voluntary peer learning only if relevant growers have a reason to collaborate. | Study voluntary community learning only among participants whose knowledge is relevant and whose permissions allow it. |

The transferable outputs are common research methods, software architecture, privacy protocols, evaluation procedures and permitted research findings. **The two tracks are not a cross-border farming cooperative, and cross-border sharing of farm-specific knowledge, raw data or model updates is not presumed.** Any cross-site learning experiment would require an independently established scientific rationale, comparable data and appropriate permissions.

---

## What EdgeChain Does

EdgeChain combines farmer-facing AI with privacy-preserving infrastructure designed to let useful facts be verified without routinely exposing the underlying raw agricultural data.

```text
Illustrative protocol goal (not a production guarantee):
Device proves: "My soil moisture reading is above threshold"
Chain verifies: yes
Authorized participant receives: proof of the condition
Proof does not need to reveal: farmer identity, precise location, or raw sensor value
```

The farmer-facing contextual workflow can operate independently of the deeper research infrastructure. Where justified, the architecture investigates three core technologies:

1. **Federated learning**  
   Models can be trained across distributed endpoints while reducing the need to centralize raw farm data.

2. **Zero-knowledge proofs**  
   Devices can prove specified predicates or eligibility under explicit assumptions while minimizing disclosure of identity, location and raw values. A proof alone does not establish that a sensor is accurate or that its inputs reflect physical reality.

3. **Midnight smart contracts**  
   Private contract state, replay resistance, and privacy-preserving eligibility logic can support coordination without requiring a central operator to custody every participant's underlying data.

---

## Current MVP and Research Platform

EdgeChain is not a single chatbot demonstration. The repository combines a functioning farmer-facing MVP with an implemented research and technical platform whose deeper infrastructure continues through prototype and research-validation stages.

| Area | Current role |
|------|--------------|
| **Farmer-facing MVP** | AI Farm Manager, farmer profiles, structured memory, check-ins, plans, recommendations, outcomes, timelines, reports, monitoring, Virtual Ndani Kit observations, and farmer PIN access. |
| **Coordinator tools** | Farmer administration, onboarding, observation review, evidence exports, fleet visibility, and operational monitoring. |
| **AI Oversight Lab** | Reproducible synthetic experiments for adversarial federated learning, MARS scoring, aggregation comparison, and privacy-safe AI/LLM oversight. |
| **Core protocol / infrastructure** | Midnight contracts, MARS contribution scoring, federated-learning packages, firmware scaffolding, Freedom Node services, proof-server orchestration, IPFS paths, and privacy-preserving reward-eligibility research. |
| **Physical Edge AI** | ESP32-based Ndani Kit firmware and hardware-development path for environmental sensing, secure device identity, LoRa communication, and local/edge processing. |

For a concise reviewer-facing distinction between implemented, simulated, and future components, see [`CODEBASE_STATUS.md`](CODEBASE_STATUS.md).

---

## Farmer Experience

The current application supports a low-friction farmer workflow without requiring blockchain or wallet literacy on day one.

The farmer-facing experience includes:

- farmer number + PIN access
- AI Farm Manager onboarding
- farmer and farm profiles
- structured AI memory
- Virtual Ndani Kit manual observations
- periodic check-ins
- generated plans and recommendations
- recommendation outcome tracking
- timeline and reporting views
- coordinator support and review

The **Virtual Ndani Kit** is a transition mechanism. Current manual observations are human-entered observations and must not be represented as measurements produced by physical sensor hardware. Physical Ndani Kit hardware is intended to automate more observations as hardware development and field validation progress.

This staged approach allows the farmer-facing AI workflow to be evaluated while the physical sensing, decentralized infrastructure, federated-learning, and privacy-preserving proof layers continue to mature.

---

## Why Privacy Matters

EdgeChain treats data protection and participant control as architectural requirements. The appropriate safeguards should be proportionate to actual risk and evaluated for usefulness, operational cost and residual leakage. Federated learning alone does not guarantee privacy; zero-knowledge proofs do not eliminate all metadata or input-integrity risks.

For farmers, privacy-preserving infrastructure can support:

- greater control over farm-generated information
- participation in collaborative AI without routine surrender of raw datasets
- contribution verification with reduced identity disclosure
- stronger local and cooperative intelligence
- future participation in research, insurance, or marketplace systems with data-minimization safeguards

For institutions, the architecture explores ways to collaborate with distributed agricultural communities without requiring unrestricted access to all underlying raw data.

---

## Research Lineage

EdgeChain grows from a longer research program on privacy-preserving IoT, edge systems, federated learning, decentralized authentication, and data ownership.

| Year | Venue | Contribution |
|------|-------|--------------|
| 2020 | IEOM | [Privacy-Preserving IoT Edge and Fog Architecture](https://index.ieomsociety.org/index.cfm/item/47585) |
| 2020 | IEOM | [GDPR-inspired data portability and personal data monetization opportunities](https://index.ieomsociety.org/index.cfm/item/47584) |
| 2023 | Emerald IJIEOM | [Privacy-preserving federated learning on edge endpoints](https://doi.org/10.1108/IJIEOM-02-2023-0020) |
| 2023 | Emerald IJIEOM | [Attribute-based credentials and permissioned blockchain design](https://doi.org/10.1108/IJIEOM-02-2023-0021) |

The underlying research questions predate the current EdgeChain implementation and Midnight developer tooling. EdgeChain provides a practical environment for integrating and testing those research directions in distributed agricultural settings.

---

## Research Publication Agenda

EdgeChain is developing candidate research contributions that deserve evaluation beyond their software implementation. The following are **proposed research topics and working paper directions**, not completed studies or claims of novelty.

| Candidate research stream | Research question | Evaluation and publication prerequisites |
|---|---|---|
| **MARS — Multi-signal Attestation-Rooted Scoring** | Can privacy-constrained contribution scoring improve robustness and fairness in federated learning relative to established aggregation methods? | Systematic related-work review; comparison with FedAvg and appropriate robust baselines; adversarial and non-IID scenarios; ablation studies; uncertainty and failure analysis; reproducible results. |
| **BRACE — Blind Registration via Anonymous Commitment Enrollment** | Can hardware-backed enrollment establish eligible device membership while minimizing identity disclosure and linkability? | Formal protocol and trust assumptions; adversarial model; correctness and privacy analysis; comparison with alternative credential/commitment schemes; hardware and proof performance tests. |
| **ACR — Anonymous Contribution Rewards** | Can verified eligibility and nullifiers support private, replay-resistant contribution accounting without unnecessarily linking claims to participants? | Explicit eligibility and security properties; duplicate/replay and collusion tests; privacy-leakage analysis; proof cost and scalability evaluation; no assumption of production reward settlement. |
| **Privacy-preserving AI oversight** | Can a human-supervised AI auditor detect anomalous contributions from minimized audit records without exposing raw participant data? | Compare heuristic and model-assisted oversight; labeled scenarios, calibrated error metrics, privacy analysis, reproducible configurations; do not equate dry-run outputs with live model performance. |
| **Applied local microclimate intelligence** | Does context-aware assistance improve individual decisions beyond existing practice and public-weather or advisory baselines? | Agricultural research collaboration, consent and appropriate ethics review, calibrated observations where applicable, adequate sample size, meaningful baselines and field limitations. |
| **Edge intelligence deployment** | Where do local processing and farmer-controlled infrastructure provide measurable benefits relative to centralized alternatives? | Comparable workloads; performance, cost, privacy, connectivity and reliability measures; documented resource constraints. |
| **Cooperative microclimate intelligence** | Under what conditions does voluntary learning among relevant participants add value beyond individual local intelligence? | Site-specific relevance, consent, non-IID analysis, local-only and appropriate aggregation baselines, uncertainty and privacy evaluation. |

Research references and implementation starting points:

- [MARS package](packages/mars/)
- [Federated learning package](packages/fl/)
- [Python AI Oversight Lab](research/python-lab/)
- [BRACE verifier](apps/freedom-node/proof-server/src/brace-verifier.ts) and [device implementation](firmware/esp32-ndani/src/brace_client.cpp)
- [ACR handler](apps/freedom-node/proof-server/src/acr-handler.ts)
- [Midnight contracts](packages/contract/)

### Research-to-publication workflow

1. Define the research question, prior art, contribution hypothesis and scope.
2. Document the protocol/model, threat model, relevant baselines, evaluation plan and limitations before running experiments.
3. Version the experimental code, dataset provenance, configuration, random seeds, dependencies and test results.
4. Analyze results, including ablations, uncertainty, negative findings, and privacy/security tradeoffs; seek independent critical review.
5. Prepare a technical report or preprint where appropriate, then submit suitable manuscripts to relevant peer-reviewed venues. Record submission and acceptance separately.
6. Publish permitted reproduction artifacts and cite the exact release or commit associated with each paper.

Public research artifacts must exclude private farm data, secrets and identifying information unless appropriate consent and protections are in place. Authorship and acknowledgments should reflect actual contributions and be agreed with collaborators. Formal human-participant research and data collection should follow applicable institutional review, consent, and data-governance requirements.

---

## Evolving Technological Landscape

EdgeChain's research strategy treats emerging AI, data and robotics capabilities as an evolving set of tools, not an end in themselves. The North Star and PASS framework guide decisions as technologies change.

| Area | Research relevance | Current boundary |
|---|---|---|
| Agentic AI | Contextual reasoning, planning, memory, tool use, feedback and oversight. | AI Farm Manager and structured memory workflows exist; autonomous agent capabilities require explicit evaluation and appropriate human control. |
| Data systems | Locally relevant data, provenance, calibration, interoperability, portability and privacy. | Manual observations and synthetic data are distinguishable from future validated physical sensor data. |
| Edge AI and IoT | Efficient distributed inference, reliable sensing, local control, connectivity resilience. | Firmware, edge infrastructure and proof paths are at varying stages of prototyping; local deployment is to be compared with alternatives. |
| Robotics and automation | Potential progression from sensing and planning to authorized physical intervention. | Forward-looking research consideration, not an implemented agricultural robotics capability. |

The planned technology horizon review will record dated developments, sources, relevant research questions, feasibility, safety and privacy risks, and evidence required for adoption. It should be reviewed periodically and whenever material changes occur. Candidate technologies are adopted only when evaluation indicates value in usefulness, affordability, reliability, autonomy or trustworthy participation.

A possible long-term progression is observation → interpretation → prediction → planning → authorized intervention → outcome feedback. Physical automation is optional and remains subject to field needs, safety constraints and human oversight.

---

## Python AI Oversight Lab

EdgeChain includes a Python research environment for testing contribution scoring, adversarial federated-learning behavior, aggregation methods, and AI-assisted oversight under privacy constraints.

The lab uses **synthetic microclimate data** for controlled smallholder-agriculture scenarios. It does not expose farmer identities, private keys, wallet data, real GPS coordinates, raw pilot readings, or production secrets.

Current research capabilities include:

- synthetic microclimate data generation
- MARS contribution scoring
- adversarial federated-learning attack scenarios
- baseline aggregation comparison
- heuristic oversight
- LLM oversight dry-run evaluation

See [`research/python-lab`](research/python-lab) for implementation, tests, and experiment entry points.

Reward values used in research simulations are abstract accounting units for experimentation and fairness analysis; they are not production farmer payments.

---

## Architecture

```text
Layer 4 - Settlement / incentive rails (forward-looking)
Potential settlement and reward mechanisms remain an area of exploration.

Layer 3 - Midnight Network
Private contract state, Compact contracts, nullifier-based replay prevention,
and privacy-preserving eligibility logic.

Layer 2 - Freedom Node
Locally controlled edge/proof infrastructure that receives device messages,
manages relevant state, coordinates proofs, and interacts with Midnight.

Layer 1 - Sensor Node
ESP32-S3 + secure element + LoRa + environmental sensors,
with device keys protected in hardware.
```

### Farmer-Owned Nodes and Exit Rights

EdgeChain is intended as a reference implementation for farmer-controlled digital infrastructure rather than a system that requires permanent dependence on one centralized operator.

The architecture therefore aims toward:

- exportable observations
- documented data formats
- auditable and replaceable firmware where feasible
- pluggable transports and infrastructure providers
- farmer-controlled access to data and AI memory
- meaningful ability to withdraw from participation

See [`ARCHITECTURE.md`](ARCHITECTURE.md) for the production-domain architecture and ownership principles.

---

## Privacy Guarantees Under Development

| Label | Goal |
|-------|------|
| PG1 | Device anonymity within an anonymity set |
| PG2 | Cross-epoch unlinkability for attestations |
| PG3 | Proofs reveal predicate satisfaction rather than raw values |
| PG4 | Replay resistance through nullifier tracking |
| PG5 | Limited metadata exposure at the proof-server layer |
| PG6 | Hardware-backed key protection |

The current repository contains prototype/testnet implementations and should not be interpreted as a claim that every privacy guarantee is production-hardened across every application flow.

---

## Implementation Phasing

### Phase A - Farmer-first AI + Virtual Ndani Kit

Phase A provides immediate farmer-facing value while minimizing technical barriers to participation.

The reusable workflow supports:

- farmer number + PIN login
- coordinator/admin support
- isolated farmer and farm profiles
- Virtual Ndani Kit manual observations
- coordinator review for uncertain or higher-risk observations
- AI Farm Manager onboarding
- structured memories and contextual chat
- check-ins, plans, recommendations, and outcomes
- timelines, reports, monitoring, and evaluation

```text
Today:
Farmers can enter observations manually. EdgeChain remembers, organizes,
advises, and follows up.

Next:
Physical Ndani Kit hardware can automate selected observations.

Future:
Farmers can participate through increasingly local, privacy-preserving,
farmer-controlled intelligence infrastructure.
```

### Phase B - Physical Ndani Kit + Privacy-Preserving Contribution Workflow

Phase B introduces physical Ndani Kit hardware and advances the privacy infrastructure toward a load-bearing contribution workflow: verifying that an eligible device supplied a qualifying contribution, preventing duplicate claims, and supporting private eligibility without unnecessarily revealing device-to-farmer linkage.

---

## Current Implementation Footprint

Demonstrable in the repository today:

- ESP32 firmware scaffolding in [`firmware/esp32-ndani`](firmware/esp32-ndani)
- in-repo Node.js proof server in [`apps/freedom-node/proof-server`](apps/freedom-node/proof-server)
- unified backend flows in [`apps/freedom-node`](apps/freedom-node)
- React UI in [`apps/web`](apps/web)
- IPFS integration in [`apps/ipfs-service`](apps/ipfs-service)
- Compact contracts and deployment artifacts in [`packages/contract`](packages/contract)
- Python AI Oversight Lab in [`research/python-lab`](research/python-lab)
- production-oriented federated-learning components in [`packages/fl`](packages/fl)
- MARS scoring and reward-eligibility components in [`packages/mars`](packages/mars)
- AI Farm Manager and Farm Assistant foundation
- Virtual Ndani Kit manual-observation workflow
- coordinator administration and monitoring tools
- farmer profiles, structured memories, check-ins, plans, outcomes, timeline, reports, and evaluations
- Midnight testnet deployment artifacts
- live demonstration services on Fly.io

### In Progress

- end-to-end ZK proof generation and submission across live flows
- anonymous device registration and privacy-preserving eligibility paths
- reduction of simulated contract paths
- physical Ndani Kit development and validation
- stronger production observability, queueing, persistence, and failure handling
- field-derived federated-learning research where appropriate data and permissions become available

---

## Prototype Boundaries

The repository intentionally distinguishes a functioning application-level MVP from deeper infrastructure that remains experimental or prototype-grade.

Current limitations include:

- the Python research lab uses synthetic data
- some application paths use demo data or simulated infrastructure
- some ZK/proof and contract flows remain prototype or testnet implementations
- Virtual Ndani Kit observations are manual, not physical sensor measurements
- physical Ndani Kit hardware is under development and validation
- production anonymous reward settlement is not claimed as complete
- the system is not claimed to have a production agronomic model with validated disease, yield, or financial predictions
- fully decentralized farmer-owned nodes and data custody are longer-term architecture goals

These boundaries are documented so that reviewers can distinguish what is demonstrable today from what remains part of the research and implementation roadmap.

---

## Repository Layout

```text
edgechain/
|- .github/workflows/       CI/CD and research-lab validation
|- apps/
|  |- web/                  React frontend
|  |- freedom-node/         Backend, AI Farm Manager, and Freedom Node services
|  |  |- proof-server/      Proof/device orchestration service
|  |- ipfs-service/         Storacha/IPFS service
|- packages/
|  |- contract/             Compact contracts and deployment scripts
|  |- fl/                   Federated-learning aggregation and model-update types
|  |- mars/                 MARS scoring and reward eligibility
|  |- cli/                  CLI tools and scripts
|- research/python-lab/     Synthetic FL, MARS, attack, and oversight experiments
|- firmware/                ESP32 / Ndani Kit firmware
|- docs/                    Project documentation
|- scripts/                 Repository toolchain checks
|- demo/                    Demo assets and supporting material
```

---

## Live Services

| Service | URL |
|---------|-----|
| Unified app and backend | [edgechain-midnight.fly.dev](https://edgechain-midnight.fly.dev) |
| IPFS Service | [edgechain-ipfs.fly.dev](https://edgechain-ipfs.fly.dev) |

The unified application supports both a technical/wallet-first experience and a farmer-oriented pilot experience from the same codebase.

---

## Hardware Reference

### Sensor Node / Ndani Kit Direction

| Component | Reference |
|-----------|-----------|
| MCU | ESP32-S3-DevKitC-1 |
| Secure element | ATECC608B |
| Radio | RYLR896 LoRa |
| Air environment | BME280 |
| Soil moisture | capacitive soil-moisture sensor |
| Soil temperature | waterproof DS18B20 |
| Light | BH1750 |
| Rain | rain-sensing component |
| Power | solar + battery, sized per deployment |
| Enclosure | weather-resistant IoT enclosure |

Hardware specifications remain subject to validation and revision as field requirements are tested.

### Freedom Node Reference Platform

Current development has used general-purpose edge compute with Ubuntu Server, Docker, PostgreSQL, Midnight proof-server infrastructure, local proof/device orchestration, LoRa connectivity, and secure storage. The architecture is intended to remain portable to lower-power edge hardware as requirements are validated.

---

## Team and Contributors

EdgeChain is a collaborative initiative led by **Solomon Hopewell Kembo**, originating researcher and technical architect, based in Maryland, United States.

The following contributors and coordination roles were documented in the project's pre-September 2026 history:

| Contributor | Documented contribution / role | Location |
|---|---|---|
| **Solomon Hopewell Kembo** | Originating research, architecture, strategy and integration; hackathon project lead | Maryland, United States |
| **Shankar Rao Mata** | Blockchain development and Compact contracts | India |
| **Lokesh Yadav** | Frontend development / React UI | India |
| **Charity Chirowamhangu** | AI governance and security | Maryland, United States |
| **Odzi field coordination** | Farmer relationships, pilot onboarding, check-ins and review | Manicaland, Zimbabwe |

Historical attribution is preserved without implying that every listed collaborator is currently committed to the U.S. pilot. Current and future deployment roles, research participation and authorship will be confirmed separately. The project welcomes agricultural researchers, privacy engineers, federated-learning researchers, and field partners.

See [EdgeChain Insights #7](https://www.linkedin.com/pulse/edgechain-insights-7-when-fields-speak-proof-fear-fight-kembo-9zjoe) for the original hackathon team account and [the historical README](https://github.com/solkem/edgechain/blob/f9e047c9acdb184f86c1936796b4105aaf26d332/README.md) for the previously documented team and field roles.

---

## Research and Impact Direction

EdgeChain's objective is not limited to a single deployment location. Smallholder and independent agriculture provide contrasting application environments for investigating broader questions in privacy-preserving Edge AI and decentralized IoT, including:

- how distributed participants can contribute to collaborative AI without routinely centralizing raw data
- how contribution quality can be evaluated under privacy constraints
- how edge devices can establish trustworthy identity without exposing unnecessary participant information
- how local or farmer-controlled infrastructure can reduce centralized data dependency
- how AI systems can remain useful under intermittent connectivity and resource constraints
- how participants can retain meaningful data ownership and exit rights

Field expansion, adoption, and economic-impact claims will be based on documented results rather than assumed deployment numbers.

### Public progress and repository evolution

The repository will serve as a living, evidence-based record of the research program. Substantial milestones should be linked to dated commits, releases, experiment artifacts, field reports, or independently verifiable partner documentation. Planned milestones, active experiments, validated results, and accepted publications should be distinguished explicitly.

Planned documentation improvements (not all files exist today):

- [x] `README.md` — North Star, external research foundations, intelligence dimensions, PASS framework, public strategic outline, independent pilot tracks, publication agenda, contributor history and technical maturity.
- [ ] `STRATEGIC_PLAN.md` — public research strategy, pilot milestones, resources, risks, evaluation, and scientific publication objectives.
- [ ] `research/PASS.md` — detailed research framework and its mapping to research programs.
- [ ] `research/FOUNDATIONS.md` — expanded multidisciplinary literature review and competing perspectives.
- [ ] `research/TECHNOLOGY_HORIZON.md` — dated technology horizon reviews and adoption decisions.
- [ ] `ROADMAP.md` — measurable milestones with GitHub issues and acceptance criteria.
- [ ] `CHANGELOG.md` — dated, substantive changes and research milestones.
- [ ] `CONTRIBUTORS.md` — historical attribution and confirmed current contributions.
- [ ] Separate U.S. and Zimbabwe pilot documentation, with site-specific status, consent/data governance, study design, and permitted results.
- [ ] Research publication workstream: a research-question and manuscript register, protocol specifications, literature reviews, benchmark/evaluation reports, reproducibility packages, and links to actual preprints or publications as they become available.
- [ ] GitHub issues, milestones and releases supporting traceable progress across implementation and research.

The public plan should be reviewed periodically against actual work, not retroactively rewritten to make historical targets appear accomplished.

### Social value and sustainable participation

The initiative's original social impact objectives include SDG 1 (No Poverty), SDG 2 (Zero Hunger), SDG 10 (Reduced Inequalities), and SDG 17 (Partnerships for the Goals). These are areas of intended contribution, not demonstrated SDG outcome claims. Research, on-farm usefulness, farmer control, and sustainable economics should reinforce one another. Any commercial or reward model requires independent testing of farmer value, funding or willingness to pay, and appropriate legal/governance safeguards.

---

## Collaboration and Resourcing

EdgeChain welcomes collaboration from growers, Extension professionals, agronomists, agricultural economists, privacy and security researchers, Edge AI and federated-learning researchers, engineers, and institutions interested in independently evaluating the work.

| Potential collaboration | Concrete starting point |
|---|---|
| Growers and farm advisers | Discovery interviews and review of decision workflows; potential site-specific feasibility studies with consent. |
| Agricultural researchers | Define relevant pilot profiles, agronomic baselines, outcome metrics, sampling and study design. |
| Technical researchers | Reproduce synthetic experiments, critique threat models, compare algorithms and verify protocol assumptions. |
| Funding and implementation partners | Support appropriately scoped field equipment, instrumentation, coordination, data governance, research evaluation and dissemination. |

Pilot logistics depend on access to participating growers, site coordination, appropriately calibrated equipment, connectivity, study design, consent, and the resources required to conduct and publish the work. The Maryland track is based on the originating researcher's location and proposed local collaboration, not evidence of an existing institutional partnership. Specific budgets, secured funding and partner commitments will be documented only when available and verified; none are implied by listing potential collaborators.

The intended outputs extend beyond a single farm or institution through publicly available code, documented protocols, reproducibility artifacts, independent comparison and potential replication. Expansion into other domains remains contingent on evidence of transferability. Practical sustainability and reward economics will be evaluated against participants' needs and costs rather than assumed.

For preliminary collaboration inquiries, contact [Solomon Kembo](https://linkedin.com/in/solomonkembo).

---

## Local Development

### Prerequisites

- Node.js 22+
- Yarn 4.x
- Python 3.12+ and [`uv`](https://docs.astral.sh/uv/)
- npm for standalone service folders
- PlatformIO for firmware work
- CompactC when building/checking Compact contracts
- optional hardware for full integration testing

### Setup

```bash
git clone https://github.com/solkem/edgechain.git
cd edgechain
yarn install

docker run --name edgechain-postgres \
  -e POSTGRES_USER=edgechain \
  -e POSTGRES_PASSWORD=edgechain \
  -e POSTGRES_DB=edgechain \
  -p 5432:5432 \
  -d postgres:16

export DATABASE_URL=postgresql://edgechain:edgechain@localhost:5432/edgechain

yarn build:node
yarn build:ui
```

Pilot/web services can be run individually with workspace commands documented in the relevant application folders.

### Python Lab

```bash
cd research/python-lab
uv sync
uv run pytest
uv run ruff check .
uv run mypy src
uv run python -m edgechain_lab.experiments.mars_baselines
uv run python -m edgechain_lab.experiments.llm_oversight
```

The lab uses synthetic data only. Generated research artifacts can be regenerated locally.

<details>
<summary>Pilot account recovery with Google (operator setup)</summary>

Use the unified, same-origin web and API deployment for Google recovery. In Google Cloud,
register a Web application OAuth client with the exact redirect URI
`<app origin>/api/v1/auth/google/callback`. Set `EDGECHAIN_GOOGLE_APP_ORIGIN` to
that app origin, supply `EDGECHAIN_GOOGLE_CLIENT_ID` and `EDGECHAIN_GOOGLE_CLIENT_SECRET`
on the server, and include the app origin in `CORS_ORIGINS`. The pilot API must be
enabled with `AGENT_ENABLED=true`. The database applies migration 016 on startup.

An operator sends `POST /api/v1/auth/google/invites` with the existing
`x-pilot-admin-key` header and a JSON body containing the existing account's
`pilot_code` and intended Google `email`. Share the returned `invite_url` privately
with that account holder. The link expires after 24 hours and issuing a replacement
invalidates the previous link.

For the first recovery check, use the existing coordinator account in a signed-out
browser. Open the invitation, select **Link your Google account**, and choose the
invited Google identity. Verify the existing coordinator ID, role, and access.
Then sign out and verify **Continue with Google** restores the same account. The
pilot-code and PIN login and admin coordinator enrollment remain available.

</details>

---

## Security Notes

- never commit wallet seeds or deployment secrets
- treat proof-server wallet storage as sensitive
- restrict CORS and disable demonstration endpoints in production
- keep LoRa settings synchronized across firmware and proof-server deployments
- encrypt sensitive artifacts before external storage
- distinguish testnet/prototype infrastructure from production systems

---

## Related Documentation

| File | Contents |
|------|----------|
| [`CODEBASE_STATUS.md`](CODEBASE_STATUS.md) | implemented, simulated, and not-yet-complete functionality |
| [`ARCHITECTURE.md`](ARCHITECTURE.md) | production-domain architecture and farmer-owned nodes principle |
| [`docs/README.md`](docs/README.md) | project documentation entry point |
| [`docs/ai-farm-manager-personalization-spec.md`](docs/ai-farm-manager-personalization-spec.md) | AI Farm Manager personalization, safety, evaluation, and phased implementation |
| [`research/python-lab/README.md`](research/python-lab/README.md) | Python AI Oversight Lab overview and experiments |
| [`apps/freedom-node/proof-server/README.md`](apps/freedom-node/proof-server/README.md) | proof-server operations |

---

## Contributing

1. Create a branch.
2. Make focused changes.
3. Add tests or validation notes where feasible.
4. Open a PR with a clear behavior summary and operational impact notes.

---

## License

MIT - see [LICENSE](LICENSE)

*Built from long-horizon research, field-driven constraints, and the principle that farmers should be able to benefit from their data without having to surrender control of it.*
