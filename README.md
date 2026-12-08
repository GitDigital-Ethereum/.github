# .github

# GitDigital Ethereum

Building the Ethereum Governance Trust Surface (EGTS) – an open standard for modeling, verifying, and operationalizing trust across Ethereum governance systems.

https://img.shields.io/badge/GitHub-GitDigital--Ethereum-blue
https://img.shields.io/badge/Standard-EGTS-9cf
https://img.shields.io/badge/License-MIT%20%2F%20Apache--2.0%20%2F%20CC0-green

---

## 📖 What is EGTS?

The Ethereum Governance Trust Surface (EGTS) is an open standard for modeling and verifying trust across Ethereum governance systems. It provides a structured framework for representing who can do what, under which conditions, and with what cryptographic guarantees – from on‑chain voting and attestations to zero‑knowledge identity and stateless block validation.

GitDigital Ethereum builds the infrastructure, specifications, and tooling that make EGTS practical: smart‑contract libraries, SDKs, provers, analyzers, and reference implementations. Our work spans the entire trust stack – from the execution layer to the application layer – with a focus on verifiability, privacy, and cross‑ecosystem interoperability.

---

### 🗂 Repository Map

The organization’s repositories are grouped into five functional areas. Each repository is independently usable, but they are designed to compose together under the EGTS umbrella.

1. EGTS Core & Specifications

Repository Description
Ethereum‑Governance‑Trust‑Surface‑EGTS‑ The canonical EGTS reference implementation and landing page. HTML.
EGTS‑Specs The formal specification repository for the EGTS standard. HTML.
egts‑governor‑modules OpenZeppelin‑based governor modules that implement EGTS governance primitives on‑chain. Forked from OpenZeppelin/openzeppelin‑contracts. Solidity.

2. Attestation (Ethereum Attestation Service)

These repositories extend the Ethereum Attestation Service (EAS) – a public good for on‑chain and off‑chain attestations – for EGTS‑related use cases.

Repository Description
egts‑attestation‑core Core EAS smart contracts (EAS.sol, SchemaRegistry.sol, resolvers) with multi‑chain deployment artifacts. Forked from ethereum-attestation-service/eas-contracts. TypeScript / Solidity.
egts‑attestation‑sdk TypeScript/JavaScript SDK for creating, revoking, and verifying on‑chain and off‑chain attestations. Forked from ethereum-attestation-service/eas-sdk-v2. TypeScript.
eas‑contracts‑example Hardhat starter kit demonstrating schema registration, attestation creation, and custom resolver logic. Forked from ethereum-attestation-service/eas-contracts-example. Solidity.

3. Stateless Validation & Zero‑Knowledge Proving

These projects push the boundary of trust‑minimized Ethereum verification – executing and proving blocks without a full node’s state.

Repository Description
gitdigital‑eth‑hegota‑witness Stateless Ethereum block validation using execution witnesses. no_std‑compatible and built for zkVMs. Forked from paradigmxyz/stateless. Rust.
gitdigital‑eth‑zk‑witness‑prover End‑to‑end ZK proof generation for Ethereum block execution using OpenVM and Reth. Forked from RSP (Reth Stateless Prover). Rust.

Related planned tool: A Glamsterdam Analyzer for auditing client and contract conformance ahead of the Glamsterdam fork is in development. It will provide static analysis for EIP‑8037/8038 gas invariants and client‑level conformance checks.

4. Zero‑Knowledge Identity & Credentials

Repository Description
ZK‑Cryptographic‑Operational‑5D‑Badges‑ A framework for ZK‑backed operational badges that attest to contributor or operator credentials without revealing sensitive data. TypeScript.
zk‑Identity‑masks Template for privacy‑preserving identity masks using zero‑knowledge proofs. TypeScript.

5. Migration & Developer Tooling

Repository Description
gitdigital‑eth‑eip8141‑migrator Migration tooling for EIP‑8141 and related execution‑layer upgrades. Forked from ethereum/execution-specs. Python.
openclaw‑zero‑token A unified gateway for accessing major AI models (Claude, ChatGPT, Gemini, DeepSeek, and others) without API tokens. Forked from RickCreator1987/openclaw-zero-token-81b82aed. TypeScript.

---

#### 🎯 Guiding Principles

· Verifiability over trust – Every claim should be backed by a cryptographic proof, an on‑chain attestation, or a stateless execution witness.
· Privacy by default – Zero‑knowledge proofs and selective disclosure are first‑class primitives, not afterthoughts.
· Composability – Each repository is a building block; together they form a complete trust surface.
· Open standards – EGTS is developed in public, under permissive licenses, with specifications that anyone can implement.

---

🛠 Technology Snapshot

Area Languages & Frameworks
Smart Contracts Solidity (Hardhat, OpenZeppelin)
SDKs & Tooling TypeScript / JavaScript
Stateless & ZK Proving Rust (Reth, Revm, OpenVM)
Specifications & Migration HTML, Python (execution‑specs)
Identity & Credentials TypeScript, zero‑knowledge proofs

---

##### 🤝 Contributing

Contributions are welcome across all repositories. Whether you are fixing a bug, adding a new EGTS primitive, or improving documentation, please:

1. Check the repository’s own CONTRIBUTING.md (where present) for specific guidelines.
2. Open an issue to discuss substantial changes before submitting a pull request.
3. Ensure tests and linting pass before requesting review.

For organization‑level questions or security disclosures, contact security@gitdigital.com.

---

###### 📄 Licensing

Each repository carries its own license, generally one of:

· MIT – for SDKs, tooling, and most application‑layer code.
· Apache‑2.0 – for Rust proving and validation infrastructure.
· CC0‑1.0 – for specification and migration repositories.

Refer to the LICENSE file in the relevant repository for the exact terms.

---

### 📚 Key Resources

· EGTS Reference Implementation: GitHub – Ethereum‑Governance‑Trust‑Surface‑EGTS‑
· EGTS Specifications: GitHub – EGTS‑Specs
· Ethereum Attestation Service: https://attest.org
· Reth Execution Client: https://github.com/paradigmxyz/reth
· OpenVM zkVM: https://github.com/openvm-org/openvm
