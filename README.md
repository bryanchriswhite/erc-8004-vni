# ERC-8004 Validation Network Interface (VNI)

A standard interface for permissionless, operator-diverse validator networks plugging into [ERC-8004](https://eips.ethereum.org/EIPS/eip-8004)'s Validation Registry.

**Status:** Draft — ERC-8294 (Standards Track, extends [ERC-8004](https://eips.ethereum.org/EIPS/eip-8004))

**Discussion:** [Fellowship of Ethereum Magicians thread](https://ethereum-magicians.org/t/erc-8294-validation-network-interface-for-erc-8004/28669)

The full specification lives in [**SPEC.md**](./SPEC.md). Change history is in [CHANGELOG.md](./CHANGELOG.md).

[`erc-8294.md`](./erc-8294.md) is a local mirror of the canonical submission at [ethereum/ERCs#1808](https://github.com/ethereum/ERCs/pull/1808). `SPEC.md` is the human-readable copy with working links; `erc-8294.md` mirrors the upstream EIP file byte-for-byte, **including its `eipw` formatting** (relative `./eip-*.md` links, the `../assets/eip-8294/` schema path and the `../LICENSE.md` copyright path) — those paths intentionally do not resolve in this repo and exist only to match upstream. [`schema/policy-v1.schema.json`](./schema/policy-v1.schema.json) mirrors upstream `assets/erc-8294/policy-v1.schema.json`. Both mirrors are currently synced to upstream commit `4655be2`.

## What this is

VNI defines a contract interface, `IValidationNetwork`, that lets an ERC-8004 `validatorAddress` be a *network of independent validators* rather than a single party. A conforming network selects validators per a caller-supplied policy, collects signed attestations, and submits one aggregated response through the existing Validation Registry — with operator-diversity as a first-class policy parameter.

The proposal is strictly additive: the Validation Registry is not modified, single-address validators keep working, and any sufficiently decentralized substrate (permissionless RPC networks, restaking AVSs, TEE consortia, oracle networks) can implement it.

## Authors

- Chris "Jinx" Jenkins (Pocket Network Foundation) — @TheFeloniousMonk
- Luis Correa de León (Synaptika) — @luyzdeleon
- Bryan White — @bryanchriswhite
- Tiago Merlini — @TMerlini
- Tracie C Myers — @Traciecmyers

## License

[CC0](./LICENSE) — copyright and related rights waived.
