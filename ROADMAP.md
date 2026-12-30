TIBCOIN — Development Roadmap

Version: 0.1
Date: December 30, 2026
Organization: TIBCORE
Status: Research Roadmap

1. Project Objective

Develop an experimental, open-source cryptocurrency prototype exploring three technical areas:

* Public and decentralized mining.
* Post-quantum transaction authentication.
* Privacy-preserving transactions.

The project will advance through measurable research and testing milestones. No production readiness or security guarantees are implied.

2. Phase One — Research Foundation

Goal: Establish a technically defensible architecture.

Tasks:

* Review the Quantus architecture and its consensus mechanism.
* Investigate the feasibility of auxiliary proof-of-work (AuxPoW).
* Study ML-DSA signature integration.
* Compare practical privacy-preserving architectures.
* Document technical dependencies and limitations.

Exit criteria:

* Architecture research document published.
* Major technical assumptions identified.
* Feasibility risks documented.

3. Phase Two — Cryptographic Prototype

Goal: Demonstrate post-quantum transaction authentication.

Tasks:

* Select an appropriate ML-DSA implementation.
* Generate and verify test signatures.
* Measure signature size and verification performance.
* Test transaction authentication.
* Document compatibility and implementation constraints.

Exit criteria:

* Reproducible signature demonstration.
* Automated tests published.
* No unsupported quantum-resistance claims.

4. Phase Three — Mining Research

Goal: Investigate a publicly verifiable mining model.

Tasks:

* Study Quantus QPoW.
* Investigate whether auxiliary work can be committed to and verified by the parent chain.
* Design a theoretical TIB auxiliary mining structure.
* Evaluate replay protection and duplicate reward prevention.
* Test difficulty adjustment and invalid proof rejection.

Exit criteria:

* Documented mining architecture.
* Working local proof-of-concept, if technically feasible.
* Clear explanation of remaining security limitations.

5. Phase Four — Privacy Prototype

Goal: Demonstrate a limited privacy-preserving transaction mechanism.

Tasks:

* Study commitments and nullifiers.
* Evaluate zero-knowledge proof systems.
* Design a minimal transaction demonstration.
* Test transaction validity and double-spend prevention.
* Measure proof generation and verification costs.

Exit criteria:

* Working local demonstration, if feasible.
* Published tests and technical limitations.
* No claim of complete financial privacy.

6. Phase Five — Integrated Testnet

Goal: Evaluate whether the research components can work together.

Tasks:

* Integrate validated components.
* Run a controlled local network.
* Test transaction processing and block validation.
* Test network failures, invalid proofs, and chain reorganizations.
* Publish reproducible test results.

Exit criteria:

* Public source code.
* Documented testnet instructions.
* Independent technical feedback.

7. Security and Transparency

Throughout development:

* Publish source code and research findings.
* Document known vulnerabilities and limitations.
* Avoid unaudited production deployment.
* Do not promise investment returns.
* Do not issue a tradable token before the technical and legal implications are evaluated.

8. Current Priorities

Priority	Work Item	Status
1	Research documentation	In progress
2	Quantus architecture analysis	Pending
3	ML-DSA prototype	Pending
4	AuxPoW feasibility study	Pending
5	Privacy architecture research	Pending
6	Integrated testnet	Future

9. Development Philosophy

Proof, not promises.

Progress will be measured by working code, reproducible experiments, transparent documentation, and independent review.

⸻

TIBCORE
TIBCOIN Research & Development
