# Changelog

All notable changes to the ERC-8004 Validation Network Interface (VNI) specification
are documented in this file.

Format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
This spec uses Draft `v0.x` versioning until a frozen `v1`; while in draft, the
spec does not state a literal `interfaceId` (see SPEC.md → Interface Detection).

## [Unreleased]

### Added
- **ERC-165 conformance is now normative.** `IValidationNetwork` inherits `IERC165`;
  a conforming network MUST implement `supportsInterface`, MUST return true for both
  `0x01ffc9a7` (`type(IERC165).interfaceId`) and `type(IValidationNetwork).interfaceId`,
  MUST return false for `0xffffffff`, and SHOULD answer in at most 30,000 gas. This is
  the canonical way a client detects that an ERC-8004 `validatorAddress` is a VNI
  network, and it removes any need for a separate validation-network registry. The
  spec does not state a literal `interfaceId`. As of the `4655be2` sync these rules
  live in their own **Interface Detection** section; Backwards Compatibility refers to it.
- **Identity definitions.** Distinguish validation network, validator, and operator so
  `minOperators` is not misread as a validator count.
- **Validation lifecycle.** Document the Unknown → Accepted → Validators-selected →
  Responded / Failed-terminal progression, and the rule that a written Validation
  Registry response is canonical (later attestations MUST NOT change it).
- **Eligibility methodology.** Networks SHOULD publish a versioned, content-addressed
  operator-identification / eligibility methodology and SHOULD anchor its hash on-chain.
- **`responseURI` semantics.** Treat `responseURI` as an opaque, network-defined locator;
  the portable invariant is that the resolved file hashes to the recorded `responseHash`.
- **Payment lifecycle.** Document finite vs `OUT_OF_BAND_PRICE` pricing and that generic
  clients MUST NOT infer refund behavior from non-`vni:ok` tags.
- **`verificationProfile()` introspection.** A stable `bytes32` identifier for a network's
  aggregation / verification model, complementing `supportsPolicy()` without a registry.
- **Rationale: why `agentId` stays `uint256`.** Composition with other agent-identity
  schemes happens at the application or registry layer. (The earlier
  `wyriwe-input-provenance-v1` challenge kind and ERC-8263 composition note were removed
  upstream; see Removed.)
- **Policy validity rules.** `selectionSize`, `minOperators` and `minResponses` MUST each
  be at least 1. A policy with any of them 0, or with `minOperators` or `minResponses`
  above `selectionSize`, is invalid: `supportsPolicy()` MUST return false and `submit()`
  MUST revert `PolicyNotSupported`. `deadlineSeconds` is measured against
  `block.timestamp`, from the `submit()` block to the terminal `validationResponse` block.
- **`status()` mapping.** Lifecycle stages map to states 0-3; `validatorCount` is 0 until
  selection, which distinguishes Accepted from Validators-selected inside state 1;
  `responseAggregated` MUST be true in states 2 and 3.
- **Aggregated-response file fields and encoding.** New `agentId` field; `validators`
  lists exactly the responding validators in `attestations` order; all byte strings are
  lowercase `0x` hex and addresses MUST NOT use ERC-55 checksums (JCS does not normalize
  case); signatures are 65-byte `r || s || v` over the EIP-712 digest, with ERC-1271
  verification for contract validators.
- **`attestationsRoot` construction and worked example.** Leaves are `hashStruct(Attestation)`
  ordered by validator address; internal nodes are sorted-pair `keccak256` (compatible with
  OpenZeppelin `MerkleProof.verify`); an odd node is promoted, not duplicated. Includes the
  `ATTESTATION_TYPEHASH` and a two-attestation test vector.
- **Canonical policy schema link** from the Selection Policy section
  (`assets/erc-8294/policy-v1.schema.json` upstream, `schema/policy-v1.schema.json` here).

### Changed
- **Synced to upstream review revision `4655be2`** of
  [ethereum/ERCs#1808](https://github.com/ethereum/ERCs/pull/1808) (2026-11-30).
  `erc-8294.md` and `schema/policy-v1.schema.json` are byte-identical to that commit;
  `SPEC.md` is the same text with working links.
- **Frontmatter.** `requires` is now `165, 712, 8004`; Tracie C Myers (@Traciecmyers)
  added to `author`; `description` reworded.
- **Requirement strengths.** `submit()` MUST revert `PolicyNotSupported` for a policy it
  cannot satisfy (was SHOULD). `OUT_OF_BAND_PRICE()` MUST return `type(uint256).max`.
  A network MUST write at most one terminal `validationResponse` per `requestHash`, and
  clients treat the first (lowest `lastUpdate`) as canonical. The operator-concentration
  analysis requirement moved from Security Considerations into Operator Diversity as a
  normative MUST.
- **Nonce binding** to `requestHash` is now stated in the Attestation Envelope (was only
  in Security Considerations), and the `tag` rule names the existing `vni:x-` prefix.
- **`vni:insufficient-operators`** is now reserved for an operator set that was sufficient
  at acceptance and dropped below `minOperators` before the response.
- **`verdictMode` in the aggregated-response file** uses the `0|1|2` policy encoding
  (was a string such as `"majority"`).
- **`responseURI`** wording corrected: ERC-8004 does not store it in state; clients read
  it from the `validationResponse` argument / `ValidationResponse` event.
- **`policySchema()`** SHOULD return a URI resolving to a document identical to the
  canonical schema; the provisional self-hosted raw URL is no longer named. The schema
  `$id` is now `urn:erc-8294:policy-v1`.
- **Verification profiles** MAY reuse an identifier defined by another standard (was
  "compatible proof-verifier interfaces").
- **Open Questions** moved under Rationale as **Unresolved Questions**. Security
  Considerations uses lowercase should/must (non-normative). Abbreviations expanded on
  first use; relative links use `./eip-N.md`.
- **Submitted to `ethereum/ERCs` ([PR #1808](https://github.com/ethereum/ERCs/pull/1808)); assigned ERC-8294.**
  ERC title set to "Validation Network for ERC-8004" (dropped "Interface" per editor review);
  `eip: 8294` and updated `discussions-to` slug.
- **Aggregated-response `version` → `schema`**, with canonical value
  `vni-aggregated-response/v1` (was `erc-8004-vni/aggregated-response/v1` before the
  `4655be2` sync).
- **`evidenceHash`** is computed over the canonical, unframed evidence payload, independent
  of any transport envelope.
- **`submit()` sequencing.** Callers SHOULD ensure `submit()` observes the intended
  `validatorAddress` (e.g. bundle with `validationRequest()`) before work begins.
- **`attestationsRoot`** single-attestation case defined as the lone EIP-712 struct hash,
  with no Merkle wrapping (full construction now specified; see Added).
- **EIP-712 attestation layout is normative**; contract-specific submission/storage
  function shapes are implementation-defined.
- Recorded current-lean positions for the TEE, slashing, cost-discovery, and
  multi-network open questions; expanded AVS on first use.

### Removed
- **`wyriwe-input-provenance-v1` challenge kind** (upstream `4655be2`). The spec no
  longer defines or references a challenge-kind registry; each network documents the
  kinds it supports.
- **Reference Implementation section** and the Pocket reference-implementation mention
  in Rationale (upstream `4655be2`).
- **ERC-8263 composition note and the References section**, dropped here to match
  upstream, which had removed them before the `4655be2` revision.
- **`interfaceId` v1-freeze TODO note** in Backwards Compatibility.
- **EIP-7702 open question.** Sponsored validation is a separate trust boundary and
  should not affect validator selection or verdict logic; deferred to a possible
  follow-on extension once the base interface stabilizes.

## [0.2] - 2026-05-29

### Added
- Initial public draft of the `IValidationNetwork` interface: `submit`, `quote`,
  `policySchema`, `supportsPolicy`, `status`, errors, and events.
- Canonical `SelectionPolicy` struct and `schema/policy-v1.schema.json` (JSON Schema,
  Draft 2020-12).
- EIP-712 attestation envelope, aggregated-response file format (JCS-hashed),
  normative response-tag vocabulary, assurance tiers, and challenge-kind registry.
- Rationale entry clarifying the extension decentralizes **selection, not aggregation**,
  and that `minOperators` is bounded by each network's published operator-identification
  methodology.
- `discussions-to` frontmatter and a README link to the Ethereum Magicians thread
  (added 2026-06-01).

### Changed
- Renamed `supports()` → `supportsPolicy()` prior to first publish: `supports` is a
  Solidity reserved word (compiles today, would break and shift the interface ID if
  promoted to a keyword), and the new name disambiguates from ERC-165's
  `supportsInterface` and aligns with the existing `PolicyNotSupported` error.
- Repointed `policySchema()` from a dangling `eips.ethereum.org` anchor to the
  self-hosted raw schema URL, marked provisional pending migration to a canonical
  EIP anchor.
