TIBCOIN — Quantus Source Code Review

Document ID: TIB-RES-002
Version: 0.1
Date: December 30, 2026
Status: Source Inspection Plan
Research Team: TIBCORE

1. Objective

This document defines the source-code inspection required to evaluate whether Quantus could technically support an auxiliary proof-of-work architecture for TIBCOIN.

The purpose is to identify the actual consensus validation rules, block structure, mining interfaces, and possible extension points.

This document is an inspection plan. It does not claim that a complete source-code audit has been performed.

2. Official Source Repositories

Primary repository:

https://github.com/Quantus-Network/chain

Related mining repository:

https://github.com/Quantus-Network/quantus-miner

Official documentation:

https://docs.quantus.com/deep-dives/qpow/

3. Source Components to Inspect

3.1 QPoW Mathematics

Path: qpow-math/src/lib.rs

Questions:

* How is the pre-seal header hash constructed?
* How is the nonce encoded?
* How is Poseidon2 applied?
* How is the difficulty target calculated?
* How is nonce validity checked?

3.2 Consensus Engine

Path: client/consensus/qpow/

Questions:

* How does the node validate an imported block?
* Where is the QPoW seal verified?
* How is valid work recorded?
* How are competing chains compared?
* How are reorganizations handled?

3.3 Runtime QPoW Pallet

Path: pallets/qpow/

Questions:

* How is mining difficulty adjusted?
* Which block fields influence difficulty?
* What information is stored in runtime state?
* Can the runtime validate additional proof data?

3.4 Block Header and Seal

Relevant components:

* primitives/header/
* primitives/consensus/qpow/

Questions:

* What fields are included in the header?
* How is the seal represented?
* Is there an authenticated extension point for auxiliary commitments?
* Would adding such a commitment change block validity rules?

3.5 External Miner

Repository:

https://github.com/Quantus-Network/quantus-miner

Questions:

* What mining jobs are provided to external miners?
* What information is returned with a successful nonce?
* Can the miner support an auxiliary commitment?
* Would custom mining software be sufficient, or would node changes also be required?

4. Preliminary Findings From Official Documentation

The published QPoW documentation describes:

* A 512-bit nonce.
* A Poseidon2-based mining function.
* A pre-seal header hash as part of the mining input.
* Difficulty-based nonce validation.
* A separate consensus engine for block import and fork choice.

The external miner protocol uses QUIC to distribute mining jobs and receive mining results.

These findings are documentation-based. They must be checked against the exact source revision used for any implementation.

5. AuxPoW Compatibility Tests

The following tests are required before any compatibility claim:

Test	Required Evidence	Status
Header inspection	Source-level field analysis	Pending
Seal inspection	Source-level validation analysis	Pending
Commitment design	Cryptographic verification design	Pending
Miner compatibility	Reproducible prototype	Pending
Parent proof verification	Passing automated tests	Pending
Replay protection	Negative test cases	Pending
Reorganization handling	Local network tests	Pending
Difficulty separation	Consensus test results	Pending

6. Important Security Considerations

A valid Quantus mining result is not automatically a valid TIBCOIN mining result.

TIBCOIN would need its own verification rules to establish:

* Which parent-chain work is accepted.
* Which auxiliary block is committed.
* Whether the parent proof is valid.
* Whether the auxiliary difficulty target is met.
* Whether the proof has already been used.
* Whether the referenced parent block remains valid under the selected chain rules.

The security of the auxiliary network must be evaluated independently.

7. Research Decision Gate

The project must not proceed to AuxPoW implementation until these questions have evidence-based answers:

1. Can the required auxiliary commitment be authenticated?
2. Can TIBCOIN verify parent-chain work independently?
3. Can the design operate without weakening Quantus consensus?
4. Can invalid, stale, and replayed proofs be rejected?
5. Is the resulting architecture economically and technically practical?

If the answer to these questions is negative, TIBCORE must evaluate an independent mining architecture.

8. Current Conclusion

Source-code audit status: NOT COMPLETED.

The official documentation identifies the main code locations, but direct inspection of the relevant implementation and automated tests is still required.

No AuxPoW compatibility, integration, or security guarantee is claimed.

⸻

TIBCORE
TIBCOIN Research & Development
