# Decred (DCR) Integration Design for Rosen Bridge

**Status:** Proposal (RCS-003 Design)
**Date:** 2026-12-13
**Reference:** [RCS-003 — New Chain Integration](https://github.com/rosen-bridge/rcs/tree/master/rcs-003)

---

## 1. Executive Summary

This document specifies the architecture for integrating **Decred (DCR)** into Rosen Bridge as a native UTXO chain. Decred combines a UTXO transaction model with hybrid Proof-of-Work / Proof-of-Stake (PoW/PoS) consensus, BLAKE-256 transaction and signature hashing, versioned transaction outputs, and standard 0-DCR `OP_RETURN` data-carrier outputs up to **256 bytes** (`MaxDataCarrierSizeV0 = 256`).

The integration satisfies every mandatory RCS-003 requirement without custom consensus changes or off-chain relays:

- **Guard custody & signing:** Single standard ECDSA secp256k1 P2PKH lock address (`Ds...`) controlled by Rosen's existing ECDSA threshold signature scheme (TSS), signing Decred's BLAKE-256 `CalcSignatureHash` digests.
- **On-chain metadata (`OP_RETURN`):** Standard version-0 `STNullData` (`0x6a`) output carrying the canonical Rosen Bridge binary payload (`18 + N` bytes, well within Decred's 256-byte standard limit).
- **Hybrid PoW/PoS safety:** An approval-bound **bridge-block convention** that binds each reported height `h` to its voting child block `B[h+1]`, ensuring regular-tree transactions are never observed or spent before stakeholders approve them (`VoteBits & 0x0001 === 1`).
- **Independent infrastructure:** Watchers can run against self-hosted `dcrd` JSON-RPC (without `--txindex`), public/self-hosted Go `decred/dcrdata` (`dcrdata.org`), or pure-Rust [`data.dcr.pw`](https://github.com/jzbz/data.dcr.pw) (drop-in `/api/*` and `/insight/api/*` compatibility with no `dcrd` or PostgreSQL dependency).
- **End-user lock UX:** Day-1 GUI wallet support via [**Decred Koban**](https://github.com/jzbz/dcr-koban) (`decred:<lockAddr>?amount=<dcr>&op_return=<hex>` payment URI deep-links, QR/URI parsing, confirmation modal display, and Trezor/Ledger hardware signing), alongside `@rosen-network/decred`'s `dcr-ts` unsigned lock transaction builder (`buildUnsignedLockTxHex`) for `dcrwallet`/`dcrctl` CLI workflows.

---

## 2. RCS-003 Requirements Mapping

| RCS-003 Requirement | Status | Decred Design |
| --- | --- | --- |
| **Multi-Signer Bridge Address** | Supported | Standard mainnet ECDSA secp256k1 P2PKH lock address (`Ds...`, version-0 `OP_DUP OP_HASH160 <20B> OP_EQUALVERIFY OP_CHECKSIG`) derived from the Rosen TSS aggregated compressed public key (`BLAKE-256` + `RIPEMD-160`). |
| **Arbitrary Metadata in Lock Transactions** | Supported | Standard 0-DCR version-0 `OP_RETURN` (`STNullData`) output up to 256 bytes (`dcrd` `MaxDataCarrierSizeV0`). Standard relay permits up to 4 null-data outputs per transaction; extractors select the first valid version-0 Rosen payload. |
| **Decentralized, Independent Data Sources** | Supported | Dual Watcher scanners (`DecredRpcScanner` over `dcrd` JSON-RPC without `--txindex`, and `DecredDcrdataScanner` over `dcrdata` native REST `/api/*`). Guards use `@rosen-chains/decred-dcrdata`, compatible with both Go `decred/dcrdata` (`dcrdata.org` / self-hosted) and pure-Rust `data.dcr.pw`. |
| **Token Support** | Not applicable | Native `DCR` only (`8` decimals, `1 DCR = 100,000,000 atoms`, `hasTokenSupport: false`). |
| **User-Friendly Wallet / Lock UX** | Supported | Decred Koban desktop wallet supports `decred:<addr>?amount=<dcr>&op_return=<hex>` payment URIs, explicit Advanced `OP_RETURN` input, and Trezor/Ledger hardware signing. `@rosen-network/decred` validates lock parameters via `dcr-ts` (`buildUnsignedLockTxHex`) and presents the `decred:` QR code and URI in Rosen UI. |
| **Transaction Chaining** | Not implemented (mempool) | Guard chains onto finalized signed payouts via `getTransactionsBoxMapping` (as in `FiroChain`), while `getMempoolBoxMapping` returns an empty `Map` so unvoted regular-tree outputs are never prematurely chained across mempool state. |
| **Event Distinguishability** | Supported | Non-malleable `txid = BLAKE-256(TxSerializeNoWitness)` uniquely identifies every lock transaction; `fromAddress` uses `box:<vin0.txId>.<vin0.index>`. |
| **Fee Handling & Dust Policy** | Supported | Standard minimum relay fee `0.0001 DCR/kB` (`10 atoms/byte` floor), dust threshold `MINIMUM_UTXO_VALUE = 10_000n` atoms (above `dcrd`'s `6,030`-atom P2PKH dust rule), and configurable `txFeeSlippage`. |

---

## 3. Hybrid PoW/PoS Consensus & Bridge-Block Convention

### 3.1 Stakeholder Regular-Tree Disapproval (`VoteBits`)

In Decred, every block `B[h]` splits transactions into two Merkle trees:

- **Regular tree (`TxTreeRegular = 0`):** Coinbase and normal payments (including Rosen lock and unlock transactions).
- **Stake tree (`TxTreeStake = 1`):** Tickets (`SStx`), votes (`SSGen`), revocations (`SSRtx`), and decentralized treasury transactions (`TreasuryBase`, `TAdd`, `TSpend`).

When block `B[h+1]` is mined on top of `B[h]`, the 3–5 PoS stakeholder votes included in `B[h+1]` vote on whether `B[h]`'s regular transaction tree is valid, recorded in `B[h+1].header.votebits`:

- `(B[h+1].votebits & 0x0001) === 1`: `B[h]`'s regular tree is **approved**.
- `(B[h+1].votebits & 0x0001) === 0`: `B[h]`'s regular tree is **disapproved** (invalidated). `B[h]` remains in the main chain (its stake tree stands), while every regular transaction in `B[h]` becomes unmined and its outputs cease to exist.

A naive scanner that inspects `B[h]` immediately at the chain tip would observe unapproved lock transactions, and would fail to detect a disapproval fork if `B[h]` itself stays on the main chain while `B[h+1]` changes.

### 3.2 Approval-Bound Bridge-Block Mapping

Every Decred scanner (`DecredRpcScanner`, `DecredDcrdataScanner`) and Guard network adapter (`DecredDcrdataNetwork`) applies a uniform **bridge-block convention** that treats `B[h+1]` as the consensus identity for height `h`:

```mermaid
flowchart LR
    B0["Block B[h] (Regular Tx Tree)"] -->|"Parent Hash"| B1["Voting Block B[h+1] (VoteBits)"]
    B1 -->|"Bit 0 == 1"| Approved["Bridge Block h: hash = hash(B[h+1]), txs = B[h].regular"]
    B1 -->|"Bit 0 == 0"| Disapproved["Bridge Block h: hash = hash(B[h+1]), txs = []"]
```

1. **Reported height:** `getCurrentHeight()` returns `Math.max(0, chainTipHeight - 1)` for scanners. Height `h` is never exposed until voting block `B[h+1]` exists.
2. **Block identity (`BlockInfo`):** For bridge height `h`:
   - `hash = B[h+1].hash` (the voting block hash)
   - `parentHash = B[h+1].previousblockhash` (`= B[h].hash`)
   - `height = h`
   - `timestamp = B[h+1].time`
3. **Block transactions (`getBlockTxs` / `getBlockTransactionIds`):**
   - Look up voting block `B[h+1]` by its hash (`getblockheader(blockHash, true)` on `dcrd`, or `GET /api/block/hash/{blockHash}/verbose` on `dcrdata` — never `/header` by hash, which resolves by height on Go `dcrdata`).
   - **Scanner (`getBlockTxs`):** If `confirmations < 1` (the voting block was orphaned between header and body fetches), throw a retryable error; if `(votebits & 0x0001) === 0`, return `[]`; otherwise return only `B[h]`'s non-coinbase regular-tree transactions (`TxTreeRegular`, excluding coinbase and all `TxTreeStake` transactions).
   - **Guard (`getBlockTransactionIds` / `getTransaction`):** If `B[h+1]` is off the main chain (`confirmations < 1` or HTTP `404`/`422`) or `(votebits & 0x0001) === 0`, `getBlockTransactionIds` returns `[]` and `getTransaction` throws `FailedError`; otherwise `getBlockTransactionIds` returns `B[h]`'s `tx` list (`TxTreeRegular` only) and `getTransaction` rejects non-regular, coinbase, unapproved (`confirmations < 2`), or wrong-block transactions.
4. **Fork & disapproval detection:** Because `GeneralScanner` tracks `hash` per height, a reorg that replaces `B[h+1]` with a sibling voting block carrying a different `votebits` automatically changes `hash` at bridge height `h`, triggering standard scanner fork rollback and re-scan.
5. **Confirmation depth (`getTxConfirmation`):**
   - Unknown or live mempool transaction (`!tx.block || tx.confirmations <= 0`): return `-1`.
   - Transaction in the unvoted tip (`tx.confirmations === 1`, no `nextblockhash`): return `0`.
   - Containing block `C` orphaned (`verbose(C).confirmations < 1`) or child `nextblockhash` disapproves (`(verbose(nextblockhash).votebits & 0x0001) === 0`): return `-1`.
   - Otherwise (approved by child): return `tx.confirmations - 1` (number of blocks confirming the approval, `>= 1`).
6. **UTXO eligibility (`getAddressBoxes`, `getAddressAssets`, `isBoxUnspentAndValid`, `getUtxo`):**
   - Guards select and count UTXOs from `/insight/api/addr/{address}/utxo` with raw `confirmations >= 2` and matching `lockScript` (`data.dcr.pw` and Go `dcrdata` index only version-0 regular scripts under `Ds...` addresses, and `getUtxo` explicitly verifies `tree === 0` and `vout[index].version === 0` against `/api/tx/{txId}`).
   - `isBoxUnspentAndValid(boxId)` returns `true` if and only if `getTxConfirmation(txId) >= 1` and `vout[index].spentTxId === null` (`isInputBoxValidForPayment` additionally admits unspent version-0 outputs of saved signed Guard transactions for pre-approval chaining).
7. **Recommended confirmation threshold (`2` vote-approved confirmations):**
   - Watcher `observation.confirmation` (a required operator config setting, recommended `2`) and Guard `decred.confirmation.{observation,payment,cold,manual,arbitrary}` (defaulting to `2` in `default.yaml`, `test.yaml`, and `GuardsDecredConfigs`) use **`2`** (~15 minutes at Decred's 5-minute block target).
   - Because rule 5 excludes the unvoted tip (`tx.confirmations - 1`) and verifies `B[h+1].votebits & 0x0001 === 1`, `2` Rosen confirmations require **3 raw `dcrd` blocks** on the active main chain (`B[h]`, the approving voting block `B[h+1]` carrying a majority of 3–5 drawn PoS ticket votes, and `B[h+2]` burying `B[h+1]` under an additional PoW+PoS block) — 1 block stricter than `dex.decred.org`'s live 2-block mainnet settlement, protecting against single-block tip orphan races on `B[h+1]`, and sitting within Rosen Bridge's 10–20 minute confirmation window across Bitcoin (`2`), Handshake (`2`), Firo (`8`), Cardano (`40`), and Ethereum (`50`).

---

## 4. Cryptography, Wire Format & `dcr-ts`

Decred diverges from Bitcoin at the wire, hashing, and script-version layers:

- **Hash function:** **BLAKE-256** (14 rounds, 256-bit): single-round BLAKE-256 for transaction IDs and signature hashes, double BLAKE-256 for Base58Check checksums, and `RIPEMD-160(BLAKE-256(pubkey))` for `P2PKH` / `P2SH` hashes.
- **Transaction serialization (`wire.MsgTx`):**
  - `TxSerializeFull` (`version | (0 << 16)`): prefix (inputs without scripts + outputs with per-output `uint16 version` + `lockTime` + `expiry`) followed by witness (per-input `valueIn`, `blockHeight`, `blockIndex`, `signatureScript`).
  - `TxSerializeNoWitness` (`version | (1 << 16)`): prefix only.
  - **`txid = BLAKE-256(TxSerializeNoWitness)`:** Signatures live exclusively in the witness section, so Decred `txid`s are inherently non-malleable (`DecredChain.getActualTxId(txId)` returns `txId` unchanged).
- **Signature hash (`CalcSignatureHash`):** For `SigHashAll` (`0x01`), Decred computes:
  `BLAKE-256(uint32LE(SigHashAll) || prefixHash || witnessHash)`
  where `prefixHash = BLAKE-256(TxSerializeNoWitness)` is cached once across all inputs, and `witnessHash = BLAKE-256(TxSerializeWitnessSigning(inputIdx, lockScript))`.
- **TSS integration:** Rosen's ECDSA secp256k1 TSS signs each 32-byte Decred sighash digest directly and returns a 64-byte compact `r || s` signature. Guard normalizes high-S to low-S, encodes canonical BIP-66 DER, verifies against the aggregated public key, appends `SigHashAll` (`0x01`), and builds the P2PKH `signatureScript` (`<len(sig+1)> <derSig||0x01> <33> <aggPubKey>`).

### Network Parameters & BIP-32 Key Derivation

| Parameter | Mainnet | Testnet3 |
| --- | --- | --- |
| Target block time | `5 minutes` (`300s`) | `2 minutes` (`120s`) |
| P2P / JSON-RPC ports (`dcrd`) | `9108` / `9109` | `19108` / `19109` |
| Native unit | `1 DCR = 10^8 atoms` (`decimals: 8`) | `1 DCR = 10^8 atoms` |
| SLIP-0044 coin type | `42` | `1` |
| TSS BIP-32 derivation path | Non-hardened `[44, 42, 0, 0, 0]` (with unique `decred.tssChainCode`) | Non-hardened `[44, 1, 0, 0, 0]` |
| P2PKH ECDSA secp256k1 prefix | `[0x07, 0x3f]` (`Ds...`) | `[0x0f, 0x21]` (`Ts...`) |
| P2SH prefix | `[0x07, 0x1a]` (`Dc...`) | `[0x0e, 0xfc]` (`Tc...`) |
| Base58Check checksum | Double `BLAKE-256` (`BLAKE256(BLAKE256(prefix \|\| payload))[0..4]`) | Double `BLAKE-256` |
| `DefaultMinRelayTxFee` | `10,000` atoms / `1,000` B (`10` atoms/B) | `10,000` atoms / `1,000` B |
| `MaxStandardTxSize` / `MaxDataCarrierSizeV0` | `100,000` B / `256` B | `100,000` B / `256` B |

### Reference TypeScript Library: `dcr-ts` (`v0.6.1`)

[`dcr-ts`](https://github.com/jzbz/dcr-ts) (`v0.6.1`, ISC license, pure TypeScript over `@noble/curves` and `@noble/hashes`, `"engines": { "node": ">=20.19.0" }`, byte-pinned against `dcrd` via `vectorgen`) provides all Decred primitives required by Rosen packages:

| Rosen Package | `dcr-ts` Primitives |
| --- | --- |
| `@rosen-bridge/address-codec-decred` | `decodeAddress`, `classifyScript`, `payToPubKeyHashScript`, `payToScriptHashScript`, `pubKeyHashAddress`, `scriptHashAddress`, `mainnet` |
| `@rosen-bridge/rosen-extractor` | `extractNullData`, `dcrToAtoms` |
| `@rosen-chains/decred` | `Transaction`, `Transaction.fromBytes`, `outPointFromTxid`, `sigHashPrefixAll`, `calcSignatureHash`, `compactSignatureToDer`, `verifyHash`, `signatureScriptFromCompact`, `addressFromPubKey`, `addressFromPkScript`, `addressToScript`, `classifyScript`, `assertCompressedPubKey`, `dcrToAtoms`, `NULL_BLOCK_HEIGHT`, `NULL_BLOCK_INDEX`, `OP` |
| `@rosen-network/decred` | `Transaction`, `addressToScript`, `outPointFromTxid`, `nullDataScript`, `dcrToAtoms`, `MAX_DATA_CARRIER_SIZE`, `mainnet`, `NULL_BLOCK_HEIGHT`, `NULL_BLOCK_INDEX`, `TxTree` |

> **Audit Note:** `dcr-ts` has not been independently audited (see its `SECURITY.md`). All wire, sighash, script, and address behaviors are cross-checked against `dcrd` test vectors in CI, and the Rosen maintainers should review the dependency before production deployment.

---

## 5. Lock Transaction Specification & Address Policy

### 5.1 Output Script Version Rule (`scriptVersion === 0`)

Every Decred `TxOut` carries a 16-bit `version` field (`scriptVersion`). Consensus treats unknown future script versions as unconditionally valid (anyone-can-spend under soft-fork upgrade rules). Therefore:

- Every Rosen extractor, scanner transaction mapper, and Guard validator **must** require `scriptVersion === 0` on both the lock-address output and the `OP_RETURN` data output.
- Decred data extraction **must** read transactions from `dcrd` `getblock(..., true, true)` (`rawtx`, which separates regular from stake `rawstx` and includes `vout[i].version`) or `dcrdata`'s native `GET /api/tx/{txid}` endpoint (which includes both `vout[i].version` and `tree`), **never** from BitPay Insight's `/insight/api/txs?block=` endpoint (which omits script version and merges trees).
- `@rosen-bridge/address-codec-decred` validates version-0 P2PKH/P2SH scripts via `classifyScript` and encodes mainnet `Ds...`/`Dc...` addresses via `pubKeyHashAddress`/`scriptHashAddress` (equivalent to `addressFromPkScript(pkScript, mainnet, 0)` restricted to ECDSA P2PKH and P2SH).

### 5.2 Destination Address Policy

Decred defines multiple address types (`Ds` P2PKH-ECDSA, `Dc` P2SH, `De` P2PKH-Ed25519, `DS` P2PKH-Schnorr, `Dk` bare P2PK). `@rosen-bridge/address-codec-decred` restricts supported bridge addresses to mainnet:

- **`Ds...`** — Version-0 ECDSA secp256k1 P2PKH (`25`-byte `pkScript`, prefix `0x073f`)
- **`Dc...`** — Version-0 P2SH (`23`-byte `pkScript`, prefix `0x071a`)

Both encode canonically to their `pkScript` hex (23 or 25 bytes, within Rosen's 60-byte codec limit). Testnet prefixes (`Ts`, `Tc`), Ed25519 (`De`), Schnorr (`DS`), bare P2PK (`Dk`), and stake-prefixed scripts are rejected.

### 5.3 Lock Transaction Layout

A valid Decred Rosen lock transaction is a `TxTreeRegular` (`tree === 0`), non-coinbase transaction containing at least two version-0 outputs (order-independent):

```text
MsgTx (version = 1, tree = 0, lockTime = 0, expiry = 0)
├── Inputs (>= 1, non-coinbase)
│   └── Input[0]: Funding UTXO -> fromAddress = "box:<vin0.txId>.<vin0.index>"
└── Outputs (>= 2, all scriptVersion == 0)
    ├── Lock Output:  value = <locked atoms>, version = 0, pkScript = P2PKH(lockAddress)
    ├── Data Output:  value = 0, version = 0, pkScript = OP_RETURN <canonical push(rosenData)>
    └── Change (opt): value = <change atoms>, version = 0, pkScript = user change script
```

- **Rosen `OP_RETURN` encoding:** Standard Rosen binary layout (`toChain` 1B + `bridgeFee` 8B + `networkFee` 8B + `toAddressLen` 1B + `toAddress` N bytes). Maximum standard payload is `256` bytes (`OP_DATA_1..75` for `<= 75B`, `OP_PUSHDATA1` for `76..255B`, `OP_PUSHDATA2` for `256B`).
- **Multiple `OP_RETURN` outputs:** Decred standardness allows up to four null-data outputs. `DecredRosenExtractor` scans version-0 `OP_RETURN` outputs and accepts the first output whose payload parses as valid Rosen data, paired with the first version-0 output matching `lockScriptPubKey`.

---

## 6. Wallet & Lock Transaction UX

Unlike Decrediton (which does not expose arbitrary `OP_RETURN` outputs in its GUI send form), users have two first-class lock paths plus a CLI fallback:

1. **Decred Koban Desktop Wallet ([`jzbz/dcr-koban`](https://github.com/jzbz/dcr-koban)) — Primary GUI Path:**
   - Parses `decred:<lockAddress>?amount=<decimalDCR>&op_return=<hex>` payment URIs via OS `decred:` deep-link launch (including external QR readers invoking the OS `decred:` handler) or clipboard paste.
   - Displays the attached 0-DCR `OP_RETURN` hex payload in an Advanced send field and prominently inside the transaction confirmation modal before signing.
   - Builds a standard version-0 `STNullData` output (`provably_pruneable_script_v0`) alongside the lock payment output using `dcr-purse` (whose dust rules natively exempt version-0 `OP_RETURN`).
   - Supports software wallets **and** hardware signing on **Trezor** (`PAYTOOPRETURN` wire type with `amount = 0`, `script_version = 0`) and **Ledger** (`TxSerializeNoWitness` prefix streaming plus per-input APDU signing).
2. **Rosen UI (`@rosen-network/decred`) Payment URI + `dcr-ts` Lock Transaction Builder:**
   - Unwraps `RosenAmountValue` (`significantDecimals`) to native Decred atoms via `tokenMap.unwrapAmount`, validates the lock address, amount, and canonical version-0 `OP_RETURN` script via `buildUnsignedLockTxHex` (`dcr-ts`), and presents the `decred:<lockAddress>?amount=<decimalDCR>&op_return=<hex>` QR code and payment URI for Decred Koban.
   - Exports `buildUnsignedLockTxHex` as a reusable helper producing 0-input templates (for `dcrwallet` `fundrawtransaction` + `signrawtransaction`) or strictly vote-approved (`typeof confirmations === 'number' && confirmations >= 2`) UTXO-funded unsigned transactions.

---

## 7. Data Sources & Independent Infrastructure

To satisfy RCS-003 Requirement 3 (no single point of failure):

| Backend | Used By | Endpoints / RPCs | Notes |
| --- | --- | --- | --- |
| **`dcrd` JSON-RPC** | Watcher (`DecredRpcScanner`) | `getblockcount`, `getblockhash`, `getblockheader`, `getblock(hash, true, true)` | Requires **no `--txindex`**. Uses TLS with self-signed `rpc.cert` by default; Watcher config supports custom CA `cert`. |
| **Go `decred/dcrdata` (`dcrdata.org` / self-hosted)** | Watcher (`DecredDcrdataScanner`), Guard (`DecredDcrdataNetwork`), Health Check, UI, Minimum-Fee Job | Native `/api/block/best/height`, `/api/block/{idx}/header`, `/api/block/hash/{hash}/verbose`, `/api/block/hash/{hash}/tx`, `/api/tx/{txid}`; Insight `/insight/api/addr/{addr}/{utxo,balance}`, `/insight/api/tx/{txid}`, `/insight/api/rawtx/{txid}`, `POST /insight/api/tx/send`, `/insight/api/utils/estimatefee` | Battle-tested reference explorer; requires `dcrd --txindex` + PostgreSQL (~140–180+ GB mainnet). |
| **Rust `data.dcr.pw` ([`jzbz/data.dcr.pw`](https://github.com/jzbz/data.dcr.pw))** | Drop-in replacement / redundant peer for all `dcrdata` consumers above | Implements identical Go `dcrdata` (`/api/*`) and Insight (`/insight/api/*`) schemas, CORS headers, configurable `--api-rps` / `--broadcast-rps` rate-limit flags (with high-burst defaults for full-block scanning), full UTXO + `dcroxide_txscript` signature verification and synchronous mempool admission on broadcast, and parent regular-tree disapproval handling (`confirmations: -1` for disapproved non-mempool txs; disapproved UTXOs automatically rolled back) | Single static binary syncing directly over Decred P2P (`dcroxide`) into embedded `redb` + LZ4 block blobs (~25–35 GB mainnet, zero `dcrd`/PostgreSQL). |

> **Fee estimation note:** Both Go `dcrdata` and `data.dcr.pw` return the static relay fee (`0.0001 DCR/kB` = `10 atoms/byte`) from `/insight/api/utils/estimatefee`. Guards and `minimum-fee-job` clamp missing or non-positive estimates to `DECRED_MINIMUM_FEE_RATIO = 10` atoms/byte (`0.0001 DCR/kB`) while propagating HTTP/transport errors.

### Approximate Full-Node & Indexer Resource Requirements

| Stack | CPU | RAM | Storage (Mainnet) | Bandwidth |
| --- | --- | --- | --- | --- |
| Standalone `dcrd` (Watcher RPC; no `--txindex`) | 2+ vCPU | 2–4 GB | ~20–25 GB | ~20–30 GB initial sync; low steady-state (~1–2 GB/month) |
| `dcrd --txindex` + Go `decred/dcrdata` + PostgreSQL | 4+ vCPU | 8–16 GB | ~140–180+ GB | ~25–35 GB initial sync; moderate steady-state |
| Pure-Rust `data.dcr.pw` (standalone P2P indexer) | 2+ vCPU | 2–4 GB | ~25–35 GB | ~20–30 GB initial sync; low steady-state (~1–2 GB/month) |

---

## 8. Repository & Package Implementation Map

Following RCS-003's dependency order:

1. **`rosen-bridge/docs`**: `chain-designs/decred/design.md` (this document).
2. **`rosen-bridge/utils`**:
   - `@rosen-bridge/address-codec-decred` (`packages/address-codec-chains/decred`) + registration in `@rosen-bridge/address-codec`.
   - `@rosen-bridge/rosen-extractor` (`lib/getRosenData/decred/`: universal `DecredRosenExtractor`, `DecredRpcRosenExtractor`, `DecredDcrdataRosenExtractor`, plus `DECRED_CHAIN` in `SUPPORTED_CHAINS`).
3. **`rosen-bridge/scanner`**:
   - `@rosen-bridge/decred-scanner` (`DecredRpcNetwork`/`DecredRpcScanner` + `DecredDcrdataNetwork`/`DecredDcrdataScanner`).
   - `@rosen-bridge/decred-observation-extractor` (`DecredRpcObservationExtractor` + `DecredDcrdataObservationExtractor`).
4. **`rosen-bridge/guard-service`**:
   - `@rosen-chains/decred` (`DecredChain`, `DecredTransaction`, `AbstractDecredNetwork`, `dcr-ts` serializer/sighash).
   - `@rosen-chains/decred-dcrdata` (`DecredDcrdataNetwork` implementing vote-aware confirmations and UTXO selection).
   - `services/guard-service` configuration, `chainHandler`, `balanceHandler`, `initScanner`, and TSS mediator wiring.
5. **`rosen-bridge/health-check`**:
   - `DecredDcrdataAssetHealthCheckParam` (`packages/asset-check/lib/decred/dcrdata.ts`).
6. **`rosen-bridge/watcher`**:
   - `DecredConfig` (`rpc` and `dcrdata` modes, `rpc.cert` TLS support), scanner wiring, health checks, and `AddressManager` Decred validation/decoding via `@rosen-bridge/address-codec`.
7. **`rosen-bridge/minimum-fee-job`**:
   - `decredClient.ts`, `DECRED_CONFIRMATION_TARGET = 6`, `DECRED_FALLBACK_FEE_RATE = 0.0001`, `DECRED_MINIMUM_FEE_RATIO = 10`, CoinGecko ID `decred`.
8. **`rosen-bridge/ui`**:
   - `packages/icons` (`decred.svg`), `packages/constants` (`NETWORKS.decred`), `packages/utils` explorer links.
   - `packages/asset-data-adapter` (`DecredExplorerDataAdapter`).
   - `apps/rosen-service` scanner (`rpc` + `dcrdata`) + adapter registration.
   - `networks/decred` (`@rosen-network/decred` lock URI / unsigned tx builder backed by `dcr-ts`), `wallets/decred` (`@rosen-ui/decred-wallet` targeting Decred Koban QR/URI mode with optional `window.decred` hook), and `apps/rosen` integration (inline source-wallet compatibility warning banner and FAQ entries).
9. **`rosen-bridge/operation`**:
   - Watcher (`dcrdata` failover and `dcrd` TLS JSON-RPC with `rpc.cert` / `DECRED_RPC_*` env vars) and Guard (`dcrdata` / `data.dcr.pw` + ECDSA TSS key config) deployment documentation.

---

## 9. Verification Plan & Open Questions for Maintainers

### 9.1 Pre-Mainnet Verification

- **Unit tests (verified locally):** Mocked Vitest/Mocha/Cargo suites across all core libraries, backend services, and UI packages covering direct/PUSHDATA1/PUSHDATA2 `OP_RETURN` extraction, `scriptVersion !== 0` rejection, `Ds`/`Dc` round-trip codec, voting-block disapproval (`votebits & 1 === 0`), `dcr-ts` sighash/compact-sig assembly, and offline BIP-32 non-hardened TSS public key derivation along `[44, 42, 0, 0, 0]`.
- **Live `regnet` stake-disapproval suite (verified locally):** All six live stake-disapproval scenarios executed end-to-end against `dcroxide --regnet` (TLS `rpc.cert`) + pure-Rust `data.dcr.pw` syncing over real Decred TCP P2P with `blockchain/v5/chaingen` casting `votebits = 0x0000` disapprovals and voting-block reorgs — verifying Watcher observation suppression and reorg rollback, single-observation re-mining, Guard payout live P2P broadcast + disapproval recovery (`0 -> -1 -> 1`), chained Guard payout survival across parent disapproval, and orphaned voting-block rejection (`HTTP 404` / `confirmations < 1`).
- **Testnet3 end-to-end sample (remaining pre-launch gate):** Publish a real Decred Testnet3 lock transaction built via Decred Koban's `decred:` URI flow and execute a live Testnet3 TSS spend ceremony prior to mainnet activation.

### 9.2 Maintainer Decisions Requested

1. **`SUPPORTED_CHAINS` index allocation:** Reserve the official integer index for `'decred'` across `rosen-bridge/utils` and `rosen-bridge/ui` (`0`–`9` are currently allocated; confirm the next free index).
2. **`dcr-ts` dependency review:** Confirm acceptance of `dcr-ts` (`v0.6.1`, ISC, pinned against `dcrd` vectors) as the Decred cryptographic/wire dependency across `utils`, `guard-service`, and `ui`.
3. **Watcher Node version:** `dcr-ts` requires Node `>=20.19.0` (matching `@noble/curves@2.4.0`), whereas `rosen-bridge/watcher` currently pins Node `20.11.0`. Confirm timing of the Watcher Node 22 upgrade PR so the Decred Watcher PR targets the updated runtime.
4. **Guard `AssetCheck` registration:** Confirm whether `services/guard-service` should register `DecredDcrdataAssetHealthCheckParam` or follow the current Doge/Firo/Handshake convention of skipping it in `guard/healthCheck.ts`.
