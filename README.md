# EdgeChain

> **Prove quality. Keep privacy. Own rewards.**
>
> AI-powered, privacy-preserving microclimate intelligence for smallholder agriculture, built on Midnight's zero-knowledge infrastructure.

EdgeChain is an open-source **research-to-practice initiative** at the intersection of privacy-preserving Edge AI, decentralized IoT, and farmer-controlled collective intelligence. Agriculture is its initial application and validation domain.

Rooted in the practical challenges of smallholder agriculture in Manicaland, Zimbabwe, EdgeChain is progressing toward its next major research and field-validation initiative in the **United States, beginning with Maryland**. The Zimbabwe work remains a continuing source of field insight and a complementary development track.

EdgeChain is built on the Midnight Network.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Midnight Testnet](https://img.shields.io/badge/Midnight-Network-8B5CF6)](https://midnight.network)
[![Python Lab CI](https://github.com/solkem/edgechain/actions/workflows/python-lab-ci.yml/badge.svg)](https://github.com/solkem/edgechain/actions/workflows/python-lab-ci.yml)

**Live app:** [edgechain-midnight.fly.dev](https://edgechain-midnight.fly.dev)  
**Project platform:** [DisruptiveIoT.org](https://disruptiveiot.org)  
**Contact:** [Solomon Kembo](https://linkedin.com/in/solomonkembo)

**Explore:** [Pilot progression](#strategic-direction-from-zimbabwe-to-the-united-states) · [Strategic research program](#strategic-research-program) · [Publication agenda](#research-publication-agenda) · [Current MVP](#current-mvp-and-research-platform) · [Architecture](#architecture) · [Team](#team-and-contributors) · [Local development](#local-development)

---

## Strategic Direction: From Zimbabwe to the United States

**United States — primary expansion and field-validation priority (2027 onward)**

EdgeChain's next planned deployment environment is Maryland, where the project will seek collaboration with independent farms, agricultural researchers, Extension professionals, and other relevant institutions. The objective is to validate a reusable framework for farmer-controlled agricultural intelligence, not simply to introduce another weather or farm-management application.

Initial work will focus on:

- farmer interviews and participatory identification of practical microclimate and irrigation decisions;
- low-friction access to the AI Farm Manager and Virtual Ndani Kit, followed by calibrated physical sensing where justified;
- an initial target of 3–5 independent farms, subject to recruitment, partner agreement, funding, and an appropriate research design;
- comparison of locally trained, consented centralized benchmark, and federated models where the available data supports a meaningful comparison;
- evaluation of prediction accuracy, resource use, reliability, cost, usability, and privacy risks;
- partnerships for scientific evaluation, competitive research funding, and subsequent replication across U.S. agricultural communities.

**Status:** prospective pilot development. Recruitment, institutional participation, grants, field deployment, and measured impact are not claimed as secured or completed.

### Zimbabwe — foundation and continuing pilot track

The original agricultural application was shaped by the needs of smallholder farmers in Manicaland, including Odzi and the wider Mutare area. Farmers' ability to retain control of sensitive farm information, participate in shared intelligence, and benefit from their contributions remains foundational to EdgeChain.

The historical pilot designs progressed from a seven-farmer hardware-first concept to a 30-farmer receipt/anchoring concept and then a 20-farmer Virtual Ndani Kit and AI Farm Manager concept. These were successive planning targets, not verified enrollment or completed deployments. The continuing Zimbabwe track focuses on accessible, context-aware farmer assistance, human-assisted observations, affordability, cooperative participation, and eventual hardware and protocol validation.

- [Odzi field pilot repository](https://github.com/solkem/edgechain-pilot)
- [July 2026 pilot evolution and Virtual Ndani context](docs/VIRTUAL_NDANI_AI_FARM_MANAGER_PILOT_PIVOT_CONTEXT.md)
- [EdgeChain Insights #8: the original Manicaland, Odzi and Mutare vision](https://disruptiveiot.org/writing/edgechain-insights-8-the-data-exists-the-trust-does-not/)

The two tracks form a progression in the same research program: community-informed design in Zimbabwe, expanded field validation and institutional collaboration in the United States, and learning that can inform future deployments in both settings. Cross-border pooling of farmer data is not assumed; each deployment requires an appropriate consent, governance, and privacy model.

---

## Strategic Research Program

EdgeChain's working public strategy connects the established research lineage to applied experiments, field validation, and dissemination. The U.S. pilot is an initial agricultural validation environment for broader questions in privacy-preserving Edge AI and decentralized IoT.

| Research objective | Principal workstreams | Intended outputs |
|---|---|---|
| **1. Privacy-preserving Edge AI** | Local/edge inference, Ndani Kit, federated learning, farmer-controlled data and portability | Reference implementations, comparative model evaluation, deployment guidance |
| **2. AI oversight and contribution integrity** | MARS, adversarial FL evaluation, governance of AI-assisted oversight, human review | Reproducible experiments, baseline comparisons, audit methods, research manuscripts |
| **3. Selective disclosure and privacy-preserving edge coordination** | BRACE, ACR, hardware-backed credentials, nullifiers, Midnight, Freedom Nodes | Protocol specifications, threat models, security analyses, performance benchmarks |
| **4. Scientific publication and open dissemination** | Literature review, rigorous experimental design, independent collaboration, reproducible research and publication | Technical reports, preprints where appropriate, peer-reviewed conference and journal submissions, open code and replication artifacts |

The fourth objective is a cross-cutting commitment: research results should be shared, critically evaluated, and made reproducible, including negative or inconclusive findings. Publication is an intended outcome, not a claim of acceptance or peer review.

### Implementation and publication milestones

| Planning horizon | Focus | Evidence of progress |
|---|---|---|
| Early 2027 | U.S. partner discovery, research questions, protocol inventory, related-work review | Interview summaries, approved pilot scope, research questions, literature map |
| 2027 field season (subject to readiness) | Initial Maryland feasibility pilot; continued Zimbabwe learning; protocol and model evaluation | Documented consent and recruitment, calibrated measurements where available, benchmark results, limitations |
| 2027–2028 | Reproducible research artifacts and initial manuscript preparation | Versioned experimental code, protocols, technical reports, preprint or manuscript submissions where scientifically justified |
| 2028 onward | Independent replication, additional field sites and publication cycles, transferability and sustainable deployment | External evaluation, documented replication, publications if accepted, evidence-based expansion |

These are planning horizons, not commitments by any external collaborator or funding body. Milestones may change in response to farmer needs, funding, research results, and deployment readiness.

---

## The Problem

Smallholder farms generate hyper-local microclimate data that can support better agricultural decisions, climate research, insurance, forecasting, and collaborative AI. Soil moisture, rainfall, humidity, temperature, and related farm-level observations can provide information that regional averages cannot.

But useful agricultural data can also be sensitive. Farm-level observations may reveal identity, location, production conditions, or economic vulnerability. Centralized data collection can therefore create privacy, trust, and control concerns for the people who generate the data.

The result is a recurring coordination problem:

- valuable data may remain unused
- collaborative AI models may remain weak
- farmers may lose control over information they generate
- institutions may struggle to collaborate without creating additional privacy risk

**The data can be valuable. Participation requires trust.**

EdgeChain is designed to explore how privacy-preserving Edge AI and decentralized infrastructure can close that gap.

---

## What EdgeChain Does

EdgeChain combines farmer-facing AI with privacy-preserving infrastructure designed to let useful facts be verified without routinely exposing the underlying raw agricultural data.

```text
Device proves: "My soil moisture reading is above threshold"
Chain verifies: yes
Authorized participant receives: proof of the condition
Proof does not need to reveal: farmer identity, precise location, or raw sensor value
```

The architecture combines three core technologies:

1. **Federated learning**  
   Models can be trained across distributed endpoints while reducing the need to centralize raw farm data.

2. **Zero-knowledge proofs**  
   Devices can prove contribution quality, threshold conditions, or eligibility while minimizing disclosure of identity, location, and raw values.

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

EdgeChain treats privacy as an architectural requirement rather than an optional feature.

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
| **Applied microclimate intelligence** | Under what conditions does farmer-controlled collaborative learning add useful information beyond local and public-weather baselines? | Agricultural research collaboration, consent and appropriate ethics review, calibrated sensors, adequate sample size, meaningful baselines and honest reporting of field limitations. |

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

EdgeChain's objective is not limited to a single deployment location. Smallholder agriculture provides a demanding application environment for investigating broader questions in privacy-preserving Edge AI and decentralized IoT, including:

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

- [x] `README.md` — strategic research and pilot progression, publication agenda, contributor history, and technical maturity.
- [ ] `STRATEGIC_PLAN.md` — public research strategy, pilot milestones, resources, risks, evaluation, and scientific publication objectives.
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

---

*Built from long-horizon research, field-driven constraints, and the principle that farmers should be able to benefit from their data without having to surrender control of it.*
### Pilot account recovery with Google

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
