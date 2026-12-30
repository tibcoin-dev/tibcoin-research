TIBCOIN — AuxPoW Feasibility Research

Document ID: TIB-RES-001
Version: 0.2
Date: December 30, 2026
Status: Preliminary Research
Research Team: TIBCORE

1. Objective

This document investigates whether TIBCOIN could use mining work from an existing blockchain as part of its own consensus mechanism.

Quantus is an initial research subject because it operates a Proof-of-Work system and provides an external mining interface.

The central question is whether its existing protocol can support verifiable auxiliary work without compromising the parent network or the security of TIBCOIN.

No working AuxPoW integration or Quantus compatibility is currently claimed.

2. AuxPoW Overview

Auxiliary Proof-of-Work (AuxPoW) allows mining work associated with a parent blockchain to contribute to the security of an auxiliary blockchain.

A typical design requires:

1. An auxiliary block candidate.
2. A cryptographically verifiable commitment linking the auxiliary block to the parent-chain mining work.
3. A valid parent-chain proof-of-work.
4. Independent verification of the auxiliary proof and its difficulty target.
5. Protection against replay, duplicate rewards, and invalid parent-chain references.

Simply mining two networks simultaneously does not constitute secure merge mining.

3. Known Quantus Facts

The following points are documented in Quantus’s published technical documentation:

* Quantus uses a custom Proof-of-Work mechanism called QPoW.
* Its mining function uses Poseidon2 over a pre-seal header hash and a nonce.
* The mining system supports local CPU mining and an external miner interface.
* The external miner communicates with the node through QUIC.
* Mining jobs include the required header hash and difficulty information.

These facts describe the documented mining architecture. They do not establish AuxPoW support.

4. Unverified Questions

The following questions remain open:

4.1 Parent-Chain Commitment

* Can an auxiliary-chain commitment be included in data authenticated by the parent-chain proof-of-work?
* Would changing the commitment require changes to Quantus block construction or consensus validation?
* Does the current header and digest structure provide an appropriate mechanism?

4.2 Miner Interface

* Does the existing external miner protocol expose sufficient information to construct auxiliary proofs?
* Can a custom miner submit results that are independently verifiable by an auxiliary chain?
* Would the existing mining interface need modification?

4.3 Consensus Verification

A potential TIBCOIN implementation would need to define and verify:

* Parent block identity and header.
* Parent proof-of-work validity.
* Auxiliary commitment integrity.
* Auxiliary difficulty target.
* Parent-chain reference validity.
* Replay protection.
* Duplicate reward prevention.
* Parent-chain reorganization handling.

5. Security Requirements

Any proposed design must address:

1. Invalid proof acceptance.
2. Replay attacks.
3. Duplicate mining rewards.
4. Stale parent-chain proofs.
5. Parent-chain reorganizations.
6. Difficulty manipulation.
7. Mining centralization.
8. Low-hashrate attacks against the auxiliary chain.

Merge mining does not automatically guarantee security. The auxiliary chain must independently and correctly validate the work submitted to it.

6. Feasibility Assessment

Research Item	Current Status
Quantus QPoW mechanism	Documented
External mining interface	Documented
Auxiliary commitment support	Unknown
Native AuxPoW compatibility	Unverified
Required protocol modifications	Unknown
Auxiliary proof verification	Not implemented
Production security	Not established

7. Alternative Architectures

If native AuxPoW integration is not feasible, TIBCORE should evaluate:

* An independent proof-of-work network.
* A modified parent-chain protocol, subject to technical feasibility and approval by the relevant network maintainers.
* A separate mining architecture inspired by existing proof-of-work systems.

Each alternative must be evaluated for implementation cost, security, decentralization, and long-term maintenance.

8. Research Plan

The next experiments are:

1. Inspect the official Quantus source code.
2. Identify block-header construction and consensus validation logic.
3. Inspect the QPoW seal and mining interfaces.
4. Determine whether auxiliary commitments can be authenticated by the parent-chain proof.
5. Identify any required changes to the parent protocol.
6. Build a minimal local verification prototype if feasible.
7. Publish reproducible test results and unresolved questions.

9. Preliminary Conclusion

Current finding: AuxPoW compatibility is UNVERIFIED.

Quantus has a documented Proof-of-Work mechanism and an external mining interface. Neither fact proves that its current consensus protocol supports auxiliary-chain commitments.

The next research milestone is source-code inspection, not implementation or public claims of compatibility.

TIBCORE will not advertise Quantus merge-mining compatibility until the required protocol behavior has been demonstrated through reproducible tests.

10. Official References

* Quantus QPoW Consensus & Mining: https://docs.quantus.com/deep-dives/qpow/
* External Miner Protocol: https://docs.quantus.com/deep-dives/miner-protocol/
* Quantus Architecture: https://docs.quantus.com/architecture/
* Quantus Chain Source Code: https://github.com/Quantus-Network/chain

⸻

TIBCORE
TIBCOIN Research & Development
