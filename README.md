# tekmor-contracts

Smart contracts for the Tekmor KYC attestation registry.

Part of [Tekmor](https://github.com/tekmor-xyz/tekmor) — provable identity infrastructure.

## What this does

On-chain infrastructure for storing KYC attestations and verifying zero-knowledge proofs of identity attributes.

## Contracts

### KYC Registry

Authenticated data structure that stores attestation commitments. Supports multiple issuers, each with their own subtree.

```
leaf_key   = hash(nullifier)
leaf_value = hash(expiry_timestamp, issuer_id, attribute_flags)

attribute_flags (bitfield):
  bit 0: identity_verified
  bit 1: age_over_18
  bit 2: accredited_investor
  bit 3: non_sanctioned_jurisdiction
  ... extensible
```

**Operations:**
- Insert attestation (called by verified enclave)
- Revoke/update attestation
- Query current registry root

### Enclave Key Registry

Maps enclave measurements (PCR / MRENCLAVE values) to enclave public keys. Only attestations signed by a registered enclave key are accepted into the KYC registry.

**Operations:**
- Register enclave key (governance-controlled)
- Revoke enclave key
- Verify enclave signature against registered keys

### Proof Verifier

Verifies zero-knowledge proofs from users. Protocols call this to check KYC status without learning the user's identity.

**Example proof statement:**
> "I know a leaf in the KYC registry such that it is included under the current root, has not expired, and attribute X is true — without revealing which leaf."

## Structure

```
src/
  registry/
    insert.masm        Insert attestation leaf
    revoke.masm         Revoke/update leaf
    root.masm           Query current root
  enclave_keys/
    register.masm       Register enclave public key
    verify_sig.masm     Verify enclave signature
  verifier/
    membership.masm     Prove registry membership
    attributes.masm     Prove attribute predicates
  lib/
    tree.masm           Merkle tree helper procedures
    ed25519.masm        Ed25519 verification (uses Miden precompile)
tests/
  registry_test.masm
  verifier_test.masm
```

## Verification approach

TEE attestations use P-384/ECDSA, which is expensive to verify on-chain. Instead, the enclave re-signs attestations with a chain-native key. The on-chain contract only needs to check:

1. The signature is valid against a registered enclave key
2. The enclave key maps to a valid PCR/MRENCLAVE measurement

All P-384 complexity stays off-chain inside the TEE.

## Status

In development.

## License

MIT
