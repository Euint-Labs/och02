# OCH-02

octra circle-hosted living nft standard, v1.3.

an OCH-02 nft is a circle-hosted nft whose art keeps changing after mint: the renderer draws each piece from its seed and its current on-chain state. OCH-02 contracts have the OCH-01 required interface, so OCH-01 integrations keep working. the standard defines the read interface, the renderer rules, metadata, provenance and how clients handle tokens that change over time.

## files
- `OCH-02_Octra_Circle-Hosted_Living_NFT_Standard.md`: the specification.
- `conformance.mjs`: checks a deployed contract and its circles against the specification.
- `LICENSE`: MIT.

## conformance
```
node conformance.mjs <contract_address> [rpc_url]
```
the rpc defaults to `https://octra.network/rpc`. the checker tests the required interface, lists the optional methods a contract has, checks the renderer rules and metadata, and checks one live token: its `token_uri` resolves, its `animation_url` seed matches `seed_of`, and any number in its name is the token id. it exits 0 when the contract conforms and 1 when it does not.

## related
- OCH-01, circle-hosted nfts: github.com/Euint-Labs/och01
