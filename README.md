# EVM Post-Quantum (PQC) Gas Analysis

[![Foundry](https://img.shields.io/badge/Framework-Foundry-gray.svg)](https://github.com/foundry-rs/foundry)
[![Solidity](https://img.shields.io/badge/Solidity-v0.8.20-blue.svg)](https://soliditylang.org/)

---

## 1. Executive Summary

This project conducts a practical engineering experiment to measure the on-chain gas cost of verifying a CRYSTALS-Dilithium signature on the Ethereum Virtual Machine (EVM). Dilithium was recently finalized by the U.S. National Institute of Standards and Technology (NIST) as a primary standard for post-quantum cryptographic signatures.

### TL;DR: The Result

The experiment uses a leading Solidity implementation of Dilithium within a Foundry test environment. The result:

**A single `Dilithium.verify()` operation consumes 71,340,822 gas.**

Given the current EVM block gas limit of ~30,000,000, this test proves that direct, on-chain verification of NIST-standard PQC signatures is currently unfeasible on Ethereum L1, exceeding the block limit by ~237%.

This repository contains the full Foundry project, test code, and analysis.

## 2. The Problem: "Expiring Cryptography"

Current leading blockchains, including Bitcoin and Ethereum, are secured by the Elliptic Curve Digital Signature Algorithm (ECDSA), specifically using the secp256k1 curve.

### The Quantum Threat

This 1970s-era cryptography is secure against classical computers but is proven to be vulnerable to a sufficiently powerful quantum computer running Shor's algorithm.

While the timeline is debated, the threat is no longer theoretical. This isn't just a "Bitcoin problem"; it's a fundamental threat to the entire digital asset ecosystem.

- **Massive Exposure**: As of 2024, an estimated 65% of all ETH and over 6 million BTC are held in addresses where the public key is publicly exposed on-chain. These assets are the first line of vulnerability.

- **"Harvest Now, Decrypt Later"**: A sophisticated attacker doesn't need a quantum computer today. They can "harvest" (record) today's encrypted transactions and public keys, waiting for the day the hardware is ready to "decrypt" them and drain the wallets.

### The NIST Solution

In 2024, NIST finalized its multi-year competition to standardize post-quantum cryptography. The winners, chosen for their security and performance, are:

- **CRYSTALS-Kyber** (for Key Encapsulation)
- **CRYSTALS-Dilithium** (for Digital Signatures)

This project focuses on Dilithium as it is the official successor to ECDSA.

## 3. The Real Engineering Challenge: Gas

The challenge for blockchains isn't *if* we should migrate, but *how*. A PQC signature scheme must be viable within the extreme constraints of a decentralized system like the EVM.

The two main challenges are:

1. **Data Cost (Calldata)**: PQC signatures are much larger than ECDSA signatures (~2.5 KB vs. 65 bytes), increasing the calldata cost of a transaction.

2. **Computational Cost (Gas)**: The mathematics to verify a Dilithium signature are far more complex than the simple `ecrecover` operation used for ECDSA.

This project was created to quantify this computational cost (Gas).

## 4. The Experiment: Measuring `Dilithium.verify()`

To find this number, I built a test rig using the following professional-grade tools:

- **Framework**: Foundry
- **Implementation**: [Tetration-Lab/dilithium-solidity](https://github.com/Tetration-Lab/dilithium-solidity) (A comprehensive Solidity implementation of Dilithium)
- **Test**: A custom test contract (`test/Gas.t.sol`) that:
  - Deploys the entire suite of Dilithium library contracts (Poly, PolyVec, Packing, etc.)
  - Loads a valid, known test signature, public key, and message
  - Uses Solidity's `gasleft()` function to precisely measure the gas consumed by the `dilithium.verify()` function call

### Acknowledgments

Special thanks to the [Tetration-Lab](https://github.com/Tetration-Lab) team for their excellent implementation of dilithium-solidity. Their clean, well-structured code made this gas analysis possible and serves as a valuable reference for anyone exploring post-quantum cryptography on the EVM.

## 5.  Results & Analysis

The experiment was run using `forge test --match-path test/Gas.t.sol -vvv`.

### Test Output:
```bash
[PASS] test_Gas_DilithiumVerify() (gas: 76,246,555)
Logs:
  Gas Used for Dilithium.verify(): 71,340,822
```

### Analysis:

| Metric | Value |
|--------|-------|
| `Dilithium.verify()` Gas Cost | 71,340,822 |
| EVM Block Gas Limit | ~30,000,000 |
| Result | ~237% over the limit |

### Conclusion:

The experiment confirms that a direct, "naive" implementation of PQC signature verification is not viable on Ethereum L1. We cannot simply replace `ecrecover` with `Dilithium.verify` in our smart contracts.

## 6. Strategic Considerations & Future Work

This result is not an "end" but a "beginning." It proves that the future of on-chain PQC will rely on innovation, not simple replacement. This experiment points toward several key areas of future research:

### L2s / Rollups
The obvious solution. By moving the expensive 71M-gas verification off-chain to a Layer 2 (like an Optimistic or ZK-Rollup), the L1 contract only needs to verify a simple proof that the verification happened. This is the most likely path forward.

### EIPs (Pre-compiles)
The EVM could introduce a new pre-compiled contract (like it did for other complex crypto). This would implement `Dilithium.verify` in native code (Go, Rust) instead of Solidity, making the gas cost dramatically cheaper. This would require a network hard fork.

### Alternative Signatures (SPHINCS+)
This experiment only tested Dilithium. Other PQC standards exist, like SPHINCS+ (also standardized by NIST). SPHINCS+ uses "hash-based" cryptography, which is much faster to verify (lower gas) but has a much larger signature size. This points to a trade-off between calldata cost and gas cost.

## 7. How to Run This Experiment

This project is built with Foundry.

### Clone the repository:
```bash
git clone [YOUR_REPO_URL]
cd EVM-PQC-Gas-Analysis
```

### Install dependencies:
(This will install forge-std and dilithium-solidity)
```bash
forge install
```

### Run the gas test:
```bash
forge test --match-path test/Gas.t.sol -vvv
```
