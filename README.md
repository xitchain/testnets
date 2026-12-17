# Xitchain Testnets

Canonical genesis and public configuration files for the Xitchain test networks. Xitchain is the proof-of-stake chain of XTC, built with the Cosmos SDK and compatible with the EVM. Mainnet is not launched; its identifiers `xitcoin` and `101088` are reserved.

## Active public testnet

| Parameter | Value |
| --- | --- |
| Network | Xitchain Testnet |
| Cosmos chain ID | `xitcoin-testnet-pq-1` |
| EVM chain ID | `101090` (`0x18ae2`) |
| Native symbol | `XTC` |
| Base denomination | `axtc` |
| Decimals | `18` |
| Genesis supply | `477,000,000 XTC` |
| Genesis | [`genesis.json`](./xitcoin-testnet-pq-1/genesis.json), started 2026-12-11 17:37 UTC |
| Genesis SHA-256 | `3b227971ce07f87c80bd1ef6ec08847ddaa9b47065ca4ffc24c467faf8ca9f2d` |
| Validator consensus keys | ML-DSA-65 only, from genesis |
| Initial validators | `4` |
| Validator capacity | `258` |
| Minimum self-delegation | `5,000,000 XTC` |
| Administrative authority | 2-of-3 multisig `xtc14eyqufw6lmaz9zc36zmr76srz9j8kram6j8f03` |
| Software | `xitchain/pos-chain` commit `92d3b4b` from block 62851 (upgrade `xitcoin-community-votes-v1`), commit `d6477c2` before it |
| Public faucet | `10 XTC` per successful request |

The validators sign blocks with ML-DSA, the post-quantum signature standard (NIST FIPS 204). Ordinary EVM wallets keep classic keys. The genesis follows the mainnet rules and the network rehearses the mainnet launch. The network files are stored in [`xitcoin-testnet-pq-1`](./xitcoin-testnet-pq-1).

## Public endpoints

| Service | URL |
| --- | --- |
| CometBFT RPC | https://rpc-testnet.xitchain.com |
| REST API | https://api-testnet.xitchain.com |
| EVM JSON-RPC | https://evm-rpc-testnet.xitchain.com |
| Cosmos explorer | https://explorer-testnet.xitchain.com/xitcoin-testnet |
| EVM explorer | https://evm-explorer-testnet.xitchain.com |
| Faucet | https://faucet-testnet.xitchain.com |

Documentation: https://xitcoin.com/chain/ and https://xitcoin.com/docs/. Source code: https://github.com/xitcoin-xtc.

## Bridge route

The route between Cronos Testnet (338) and Xitchain Testnet was in the genesis, disabled and paused. Two of the three bridge signers opened it for tests on 12 December 2026. It carries test tokens with no monetary value. No bridge to Cronos mainnet is open.

Verify the byte-identical genesis file with:

```bash
cd xitcoin-testnet-pq-1
sha256sum -c genesis.sha256
```

## Retired networks

| Network | EVM chain ID | Retired |
| --- | --- | --- |
| [`xitcoin-testnet-v2-1`](./xitcoin-testnet-v2-1) | `101089` | 12 December 2026 |
| [`xitcoin-testnet-1`](./xitcoin-testnet-1) | `101089` | Replaced by `xitcoin-testnet-v2-1` |

Their files are retained only for historical verification. They are not active and must not be used for new deployments or transactions. The standard EVM contracts listed in [`xitcoin-testnet-v2-1/standard-contracts.json`](./xitcoin-testnet-v2-1/standard-contracts.json) were installed on that retired network; they are not installed on the active testnet yet.

## Planned Member State seats

[`xitcoin-testnet-1`](./xitcoin-testnet-1) also holds the reference allocation for the planned Member State validator seats. Seats and vesting are planned for mainnet and are not implemented on chain: the running software only caps the validator set at 258.

| Parameter | Value |
| --- | --- |
| Seat pool | `308,800,000 XTC` |
| Seats | 189 planned, 4 on hold (`seat_status` in the CSV) |
| Equal share | `1,200,000 XTC` for each of the 193 UN Member States (`231,600,000 XTC`) |
| Population pool | `77,200,000 XTC`, in proportion to the square root of each Member State's population |
| Population | UN World Population Prospects 2024, medium variant, 1 July 2026, the figure published for each Member State, used as it is |
| Rounding | Whole XTC, largest remainder, ties by ISO3 code; the total is exactly `308,800,000 XTC` |
| Smallest | Tuvalu: population 9,362, `1,208,972 XTC` |
| Median | Hungary: population 9,585,818, `1,487,107 XTC` |
| Largest | India: population 1,476,625,576, `4,763,401 XTC` |

The pool is funded from the Xitchain reserve of Kcalb Ltd (Cronos wallet `0x8515a588723f0b69492eb694d8e9A34CCFd275b1`). At mainnet it crosses the bridge one for one, locked on Cronos, so the total supply stays 5,250,000,000 XTC.

No seat opens and no XTC is delegated where applicable international sanctions forbid it. A seat is on hold while the government of the State is under international financial sanctions: it cannot be claimed, no XTC is set aside for that State, and its share stays in the Xitchain reserve. Every State is checked again before its seat opens.

Recompute or check the files with:

```bash
cd xitcoin-testnet-1
python3 compute-sovereign-allocation-2026.py --check
```

Add `--wpp WPP2024_TotalPopulationBySex.csv.gz` (from https://population.un.org/wpp/) to check every population against the UN file.

Private keys, mnemonics, keyrings, passwords, runtime state and validator backups must never be committed to this repository.
