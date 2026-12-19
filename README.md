# Observation Commitment Protocol (OCP)

If one byte changes, verification fails — across any chain, any system.

A chain-agnostic primitive for independently verifying that a specific byte sequence was committed to a public ledger.

Minimal. Verifiable. System-independent.

---

## Ethereum standard: ERC-8281

The Ethereum binding of OCP is published as **ERC-8281**, a draft Ethereum standard, merged into the official ERCs repository on December 1, 2026.

- Standard: https://eips.ethereum.org/EIPS/eip-8281
- Discussion: https://ethereum-magicians.org/t/erc-8281-observation-commitment-protocol-ocp/28399
- Reference contract, verifier and 34 conformance vectors: https://github.com/ethereum/ERCs/tree/master/assets/erc-8281

OCP is the chain-agnostic protocol. ERC-8281 defines how it works on Ethereum and other EVM chains: `record(bytes32)`, the `Recorded(bytes32,address)` event, the proof envelope and the verification rule.

### Deployments

| Network | Chain ID | Address | Notes |
|---|---|---|---|
| Ethereum mainnet | 1 | `0x7186599d6Eb50905ecd34346e705E4C93871143b` | |
| Arbitrum One | 42161 | `0x65884e7db1E57cA2AEf0d66eFcff9c738684B02a` | |
| Base Sepolia (testnet) | 84532 | `0x0963Fd33DF80c94360F2DC22e5c09517AeE7ED5c` | Usage record. Emits `Recorded`. Does not answer ERC-165. |
| Base Sepolia (testnet) | 84532 | `0xf29588e8dCCf6fD54857B49512c2Bd6EBA7Be641` | The merged ERC-8281 contract, source verified. Answers ERC-165. |

### ocp-verify and the standard

The `ocp-verify` package implements OCP and includes features that ERC-8281 does not define, such as extraction profiles, revocation and temporal bounds. For conformance with the ERC itself, use the reference `verify.mjs` and the test vectors in the ERC's assets, linked above.

---

## ⚡ 30-Second Demo (start here)

```bash
cd examples/oh-shit-demo
./run-demo.sh
```

Expected:

```
VALID  
INVALID  
```

If one byte changes, verification fails — across any system.

---

## 🔌 Integrate in 2 Minutes

### Install

```bash
npm install -g ocp-verify
```

Or use without installing:

```bash
npx ocp-verify myfile.txt myfile.proof.json
```

### 1) Commit (produce a proof)

```bash
npx ocp-commit report.txt
```

This automatically creates:

```bash
report.proof.json
```

### 2) Verify (anywhere, later)

```bash
npx ocp-verify report.txt
```

Expected:

```
VALID
```

If any byte changes:

```
INVALID: hash mismatch
```

### 3) Test tampering (optional)

```bash
npx ocp-verify tampered.txt report.proof.json
```

### 4) Use in your system

- Save the file + proof together
- Or store the proof alongside records/logs
- Verification requires only the file and the proof

No API. No platform dependency.

---

## The Problem

Every AI system running today has the same problem.

You can't verify what it did.

Not really. You can ask the platform. You can trust the logs. You can hope the provider is telling the truth. But there is no independent, tamper-proof record of what an AI received, what it produced, and whether anything was changed in between.

Most digital systems can prove things — but only **inside themselves**.

Step outside the system, and verification depends on:
- APIs
- platforms
- intermediaries

OCP eliminates that dependency entirely.

---

## Where This Breaks Without OCP

- AI outputs cannot be independently verified
- Legal evidence depends on originating systems
- APIs and platforms are non-permanent
- Digital artifacts become disputable over time

Without a system-independent verification boundary,
"what actually happened" becomes ambiguous.

---

## Use Cases

OCP can be used anywhere a digital artifact may need to be independently verified later:

- AI outputs and execution traces
- Legal evidence and filings
- Audit logs and compliance records
- Media provenance
- File integrity
- Institutional records

### Example: Verifying an AI Output

An AI system generates a report:

```text
AI Risk Assessment: MEDIUM_RISK
Approved for internal review.
```

That output is committed using OCP.

Later, the report is modified:

```text
AI Risk Assessment: LOW_RISK
Approved for internal review.
```

Using the original proof:

- the original output verifies as VALID
- the modified output returns INVALID

The difference is one word.

Verification does not depend on the AI system, API, or platform.

It depends only on the bytes.

---

## The Protocol

An observation is any byte sequence.

```
data → digest → public commitment
```

Verification reduces to:

```
recompute → compare → confirm inclusion
```

A verifier:
- recomputes the digest
- compares it to the committed value
- confirms that the digest exists in a referenced transaction

No API. No platform dependency. No trust in the originating system.

---

## Proof Envelope

OCP proofs are self-describing, chain-agnostic JSON artifacts. A valid proof envelope is verifiable against raw ledger data — no SDK, no RPC provider, no indexer required.

```json
{
  "ocp": "1.0",
  "chain": {
    "id": "eip155:84532",
    "namespace": "evm"
  },
  "commitment": {
    "digest": "14cca453684a18c1ef3e1c0b9a7744cfa06942660719bba373ef5fc36208bf73",
    "hash_function": "sha2-256",
    "serialization": "raw-bytes"
  },
  "ledger_ref": {
    "transaction_id": "0xf2e1f6c085768b4e3d60463717d52bb2a338803a74a4cfd48aea5738d2595ddd",
    "block_height": 41658348,
    "block_hash": "0x...",
    "finality": {
      "depth": 3,
      "assertion_time_utc": "2026-05-17T12:00:00Z"
    }
  },
  "extraction": {
    "rule_id": "evm/event-log",
    "rule_version": "1.0.0"
  },
  "meta": {
    "created_utc": "2026-05-17T12:00:05Z",
    "envelope_version": "1.0"
  }
}
```

---

## Reference Implementation — Live on Base Sepolia

Contract: `0x0963Fd33DF80c94360F2DC22e5c09517AeE7ED5c`

```solidity
contract ObservationCommitment {
    event Recorded(bytes32 indexed digest, address indexed recorder);

    function record(bytes32 digest) external {
        emit Recorded(digest, msg.sender);
    }
}
```

Live verification — zero dependencies, Node.js stdlib only:

```
  hash      MATCH  14cca453684a18c1ef3e1c0b9a7744cfa06942660719bba373ef5fc36208bf73
  chain     eip155:84532
  rpc       https://sepolia.base.org
  tx        0xf2e1f6c085768b4e3d60463717d52bb2a338803a74a4cfd48aea5738d2595ddd
  logs      found 1 Recorded event(s)
  digest    MATCH  14cca453684a18c1ef3e1c0b9a7744cfa06942660719bba373ef5fc36208bf73

VALID
```

---

## What OCP Defines

- A minimal verification model
- A system-independent verification boundary
- A portable, self-describing proof envelope (chain-agnostic)
- A formal extraction rule registry (`evm/event-log`, `solana/instruction-data`)

---

## What OCP Does Not Define

- Storage
- Identity
- Authorship
- Canonical encoding
- Application-layer semantics
- Sanitization or preprocessing pipelines

---

## In the Wild

OCP is being adopted as the Layer 3 commitment primitive in the ERC-8004 Universal AI Inference Verification Registry stack:

```
L2 — input provenance:  raw → sanitize → commit
L3 — OCP:              digest → on-chain → verify from raw block
L4 — EIP-712 signed inference attestation
L5 — registry routes to zkML / opML / TEE
```

The identity pipeline sentinel hash has been confirmed between two independent implementations:

```
8116eec29078e8f57c07077d5e8080a35bde73036581df3abb93755d1b1a16ea
```

The full stack is live in production. L3 tx on Base Sepolia, block 41731493:
https://sepolia.basescan.org/tx/0xc3aeb16d0aef167e2ebc6d4afc9333fcd13a71b8c02e5485bc6be7491e393319

Thread: https://ethereum-magicians.org/t/draft-erc-universal-ai-inference-verification-registry/28083/20

---

## Why It Matters

OCP separates **verification from systems**.

A verifier does not ask what's true —
they compute it.

The network only confirms that a commitment exists.

---

## Start Here

- 📄 Core Specification → `/docs/spec/ocp-v1.0.0.md`
- 🗂️ Proof Envelope → `/docs/spec/ocp-proof-envelope-v1.0.0.md`
- ⛓️ EVM Extraction Rule → `/docs/spec/appendix-evm-r.md`
- 🔗 Solana Extraction Rule → `/docs/spec/appendix-solana-r.md`
- 🤖 AI Inference Attestation → `/docs/spec/appendix-ai-inference-attestation.md`
- 🧾 Proof Format → `/docs/spec/proof-format-v1.md`
- 🔍 Examples → `/examples`
- ✅ Conformance Suite → `/conformance/run-conformance.sh`
- ⚙️ Contracts → `/contracts`
- 🌐 Live Demo → https://observation-commitment-protocol.vercel.app/

Reference implementation (VeraFile):
https://github.com/damonzwicker/verafile

---

## Quick Verify

```bash
npx ocp-verify examples/example-observation.txt
```

Expected output:

```
VALID
```

---

## Status

v1.0.0 — Cross-Chain Primitive  
Phase 1 complete — proof envelope schema  
Phase 2 complete — EVM reference implementation live  
Phase 3 complete — Solana devnet live, Gate 3 verified — same observation committed on EVM and Solana
Phase 4 complete — ocp-verify published to npm, zero dependencies
Phase 5 complete — conformance suite, 11/11 tests pass  
First external contribution merged — dinamic.eth / ERC-8004 (PR #1)


---

## Revocation Extension (v1.1.0)

OCP now includes an optional revocation layer. Original commitments are never deleted or mutated — revocation is additive, represented as a new on-chain commitment referencing a prior digest.

```js
const { verifyWithRevocation } = require('ocp-verify/reference-cli/revoke.js');

const status = await verifyWithRevocation(
  digest,
  asOfTimestamp,
  'eip155:84532'
);
// returns VALID | REVOKED | NOT_FOUND
```

- 📄 Revocation Spec → `/docs/spec/appendix-revocation-r.md`
- ⛓️ Deployed Contract → `0x2fa07c85439850ff6C5688d926bDa6DaEe62Db15` (Base Sepolia)
- ✅ Revocation Conformance → `/conformance/revocation/run-revocation-conformance.sh`
- 🔑 Event Topic → `0xc19951599a519bc320c0f352b2f92f315e8a2368bd0efb2e5dca3b1196e76112`

---

## Status

v1.1.0 — Revocation Extension
Phase 6 complete — additive revocation primitive, 8/8 conformance tests pass

## Temporal Bounds Extension (v1.2.0)

OCP now includes an optional temporal bounds layer. Derives a finality-bounded existence proof from on-chain state — no oracles, no trusted time servers.

```js
const { getTemporalBound } = require('ocp-verify/reference-cli/temporal-bounds.js');

const result = await getTemporalBound(txHash, 'eip155:84532');
// result.upper_bound_iso — observation existed no later than this time
// result.finalized — whether safe finality depth has been reached
```

- 📄 Temporal Bounds Spec → `/docs/spec/appendix-temporal-bounds-r.md`
- ✅ Conformance → `/conformance/temporal-bounds/run-temporal-bounds-conformance.sh`

---

## Status

v1.2.0 — Temporal Bounds Extension
Phase 7 complete — finality-derived temporal bounds, 8/8 conformance tests pass
