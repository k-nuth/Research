# Preannounced Mining Template Relay for Bitcoin Cash

| Field | Value |
| --- | --- |
| Owner | Fernando Pelliccioni, Knuth Project |
| Layer | Peer Services (P2P transport) |
| Type | Technical proposal |
| Status | Experimental draft |
| Revision | 0.1 |
| Date | 2026-12-10 |

## Summary

A mining node can offer the exact non-coinbase transaction set of a candidate to a peer while mining is still in progress. A peer that has every transaction prepares the Bitcoin Cash canonical order and the Merkle branch for the coinbase, then acknowledges the offer. If the mined block matches that template, the node sends the normal block header, the actual coinbase transaction, and an eight-byte template ID. The peer reconstructs the block and submits it to its ordinary Bitcoin Cash validation path.

For an acknowledged template and a fixed coinbase size, the size of the solved-block announcement is independent of the number of transactions. The offer and shared inventory consume bandwidth before discovery. Template changes, unavailable transactions, a reconnect, or an absent acknowledgement can leave the ordinary relay path in use. The experiment requires no change to the serialized block, proof of work, or consensus rules.

## Motivation

A pool cares about how soon it can issue work on top of a newly discovered block. BIP152 already avoids resending most transaction bodies. With a matching mempool it still sends six bytes per short ID, and the receiving node has to identify the transactions after discovery. A missing transaction can add a request and response. For two cooperating mining peers, the sender knows its own candidate in advance and can establish which exact selection the receiver can reconstruct. An acknowledgement makes the decision to use the shorter announcement explicit.

This proposal targets the first hop from a template producer to cooperating peers. A downstream node usually cannot refer to the producer's template ID on another connection. Its own peers can still receive BIP152 or an ordinary block announcement. The initial evaluation measures the time to the next mining job on a single receiving node. Measuring when a substantial share of network hash rate has switched requires a separate deployment study.

## Related work

- **BIP152 Compact Block Relay** is the interoperability baseline. Its high-bandwidth mode can announce a block unsolicited. The receiver reconstructs it from short IDs and fetches missing transactions when required. BCH uses the transaction-ID form. [BCH protocol documentation](https://documentation.cash/protocol/forks/bip-0152.html) · [BIP152](https://github.com/bitcoin/bips/blob/master/bip-0152.mediawiki)
- **XThin and Graphene** are earlier approaches to block reconstruction between peers. Graphene uses a Bloom filter and an invertible Bloom lookup table to reconcile the block with a receiver's transaction pool. A 12-node BCH study using Bitcoin Unlimited reported mean Graphene propagation of 190 ms with continuously connected nodes, 29% below Compact Blocks in that experiment. Compact Blocks could do better under high churn. Those results use a different testbed and metric from this draft. [Graphene paper](https://web.cs.umass.edu/publication/docs/2019/UM-CS-2019-001.pdf) · [Empirical Comparison of Block Relay Protocols](https://open.bu.edu/bitstreams/ceb37c98-467a-4d5c-a14f-ce6e87461b6f/download)
- **Xthinner and Blocktorrent** were proposed for BCH by Jonathan Toomim. Xthinner compresses ordered transaction identifiers. Blocktorrent splits blocks into independently verifiable chunks to support earlier forwarding and parallel delivery. [Stress-test report](https://jtoomim.medium.com/block-propagation-data-from-bitcoin-cashs-stress-test-5b1d7d39a234) · [Bitcoin Cash Research discussion](https://bitcoincashresearch.org/t/2021-bch-upgrade-items-brainstorm/130/11)
- **Dino** also targets a solved-block representation whose size does not grow with transaction count. It sends rules for reconstructing a block from the receiver's transaction pool. Its authors evaluated it on BTC and BCH and report a representation of at most 1 KB for a block with 3,000 transactions. The present draft instead identifies one exact acknowledged selection on a connection. [Hu and Xiao, IEEE INFOCOM 2022](https://ir.pku.edu.cn/handle/20.500.11897/665860?mode=full)
- **Anthony Towns's template-sharing proposal** is a close precedent for sharing unsolved templates with full-node peers. Draft BIP153 uses compact-block encoding to give peers access to transactions they may miss because of differences in mempool policy. This draft uses the receiver's acknowledgement of an exact selection to replace its solved-block short-ID list on that connection. [Delving Bitcoin discussion](https://delvingbitcoin.org/t/sharing-block-templates/1906) · [Draft BIP153](https://github.com/bitcoin/bips/blob/58ebdbf3d172df417185f6e32f7535f2d06a20d4/bip-0153.md)
- **Bitcoin Cash Research** has discussed weak blocks and Storm's Graphene-based delta blocks, as well as a regional relay proposal built around Compact Blocks and optional mempool synchronization. Storm uses lower-difficulty proof of work to relay intermediate work. The regional proposal focuses on peer topology. [Weak Blocks discussion](https://bitcoincashresearch.org/t/spearheading-the-future-implementation-of-weak-blocks-intermediate-blocks-for-bch-proof-of-work/1333) · [Storm paper](https://bitcoincashresearch.org/uploads/short-url/wC3oPnGRujHGwpGNQVXE15oHvza.pdf) · [Regional relay discussion](https://bitcoincashresearch.org/t/2027-protocol-upgrade-ideas/1719/61)
- **Teranode** broadcasts reusable transaction subtrees before block discovery and later references them from a block announcement. It is an architectural analogue on BSV. This experiment prepares the entire non-coinbase selection for one candidate and uses the existing BCH transaction order and block Merkle root. [Teranode transaction lifecycle](https://bsv-blockchain.github.io/teranode/topics/transactionLifecycle/)

## Protocol

The wire format below describes the Knuth prototype. It is versioned as an experimental exchange. Wider deployment would require independent implementation review and an agreed capability name.

### Negotiation and state

The prototype runs over native BCH TCP connections with high-bandwidth Compact Block relay available. It uses the `kthinvrelay` command in the normal BCH P2P envelope. A peer enabling templates first sends the two payload bytes `00 01` for shared inventory, then `00 02` for template relay. Template messages are actionable only when local template relay is enabled and the remote sends these announcements in order. The exchange is independent in each direction and state is scoped to the connection. Legacy peers continue to use ordinary relay.

The sender and receiver retain one outstanding outgoing and one prepared incoming template per connection, respectively. A successful new offer supersedes the older outgoing offer and clears the sender's acknowledgement state. The receiver replaces its incoming state only after successfully queuing an acknowledgement for a complete offer. A rejected offer leaves any previous incoming state available. Reconnection starts a new exchange. A change of tip prevents a stale template from being used on the wrong parent.

### Encoding

Fixed-width integers are unsigned and little-endian. Hashes are the 32 bytes used on the BCH wire, in the reverse order of conventional display hex. The bitmap is least-significant-bit first within each byte. Unused high bits in the last byte must be zero. `N` is the number of non-coinbase transactions. No CompactSize prefix is used for the bitmap, the TXID list, or the coinbase in these messages.

| Kind | Message | Payload, after the one-byte kind |
| --- | --- | --- |
| `04` | Template offer | `id:u64`, `parent:hash32`, `N:u32`, `inventory_generation:u64`, `slot_count:u32`, `bitmap[ceil(slot_count/8)]`, then `hash32` repeated `N - popcount(bitmap)` times |
| `05` | Template acknowledgement | `id:u64` |
| `06` | Solved template | `header[80]`, `id:u64`, `coinbase:tx` |

The ID is an opaque connection-local reference chosen by the sender. The prototype samples a 64-bit random value. The ID carries no authority over the header or contents. The solved-template fields after the kind byte occupy `88 + coinbase_bytes`. Including the kind byte, the command payload is `89 + coinbase_bytes`. The complete frame is `113 + coinbase_bytes` with the 24-byte BCH P2P envelope.

For example, the acknowledgement for ID `0x0102030405060708` is `05 08 07 06 05 04 03 02 01`. For an offer with `N = 4` and `slot_count = 10`, bitmap `05 02` selects slots 0, 2, and 9. Exactly one explicit TXID must follow.

The shared inventory extension uses contiguous slots within a sender's generation. Its offer (`01`) is `generation:u64`, `offset:u32`, `count:u32`, then `count` full transaction IDs. Its acknowledgement (`02`) starts with the same three fields followed by a bitmap of the accepted range. Offsets start at zero per generation. A slot can be acknowledged once its body is held by the receiver. Ordinary transaction relay supplies missing bodies. Template offers select only slots the sender knows were acknowledged. With `slot_count = 0`, the template contains only explicit TXIDs and the inventory generation has no reconstruction effect. The shared-inventory solved-block representation (`03`) is a fallback and is specified by the reference implementation.

### Preparation and acknowledgement

1. A template producer offers the transaction selection for its current parent. The Knuth implementation takes selections from `getblocktemplate`, `getblocktemplatelight`, and the Stratum V2 Template Provider. Preparation is queued separately from the mining reply. Filling that queue can cause an offer to be skipped.
2. The receiver checks the parent against its connected tip and verifies the bounds and bitmap. It resolves selected slots from the indicated generation and explicit IDs from its local mempool. A missing body, duplicate TXID, coinbase in the selection, or malformed message makes the offer ineligible for acknowledgement. The protocol does not add a template-specific transaction request.
3. The receiver orders the selection by ascending numeric TXID, the BCH CTOR order for non-coinbase transactions. It retains the transaction references and computes the Merkle branch for index zero with BCH's ordinary double-SHA256 and odd-leaf duplication. The coinbase will occupy index zero and is supplied only once the solution is known. Every sibling is therefore independent of the coinbase.
4. The acknowledgement names the prepared selection. It says that the receiver can reconstruct the transaction list. It conveys no proof of work and does not attest that spending the selected transactions together is valid on the parent. The sender records the acknowledgement only if the ID matches its current offer and the payload ends after the ID.

### Discovery and reconstruction

After the block connects locally, the sender looks for an acknowledged selection with the same parent and transaction count. It hashes the actual coinbase and folds in the prepared right siblings to match the solved header's Merkle root. If these conditions hold, it can send kind `06`. When they fail, or the outbound queue cannot take the message, it uses shared inventory or ordinary relay as available.

The receiver checks header context and proof of work, including that the header extends its connected tip and that it is sufficiently synchronized for this relay path. It looks up the acknowledged template for this connection, parses exactly one coinbase transaction, and folds the coinbase TXID through the prepared branch. It compares the result with the header, assembles the block with the existing ordered transaction references, and submits the block through normal validation. A valid header accompanied by an unusable template can trigger a BIP152 request. The prototype waits up to 750 ms for the compact response before handing the header to normal ingestion. A header failing the fast-path context checks goes to ordinary header ingestion and remains subject to its validation.

The announcement eliminates a round trip for transaction recovery on the prepared path. The current sender still retrieves its connected block for relay. The receiver still materializes and validates a complete block before publishing the next work on that tip.

### Prototype bounds

| Resource | Current limit |
| --- | --- |
| Inventory offer size | 5,000 IDs per offer |
| Inventory window | 200,000 slots per connection and direction |
| Non-coinbase transactions in one offer | 199,999 |
| Explicit TXIDs in one template offer | 8,192 |
| Retained incoming inventory bodies | Equivalent to at most 32 MiB of serialized transactions per peer |
| Retained incoming template bodies | Equivalent to at most another 32 MiB of serialized transactions per peer |
| Minimum time between template offers | 250 ms, per direction and peer |
| Sender retry for an unchanged unacknowledged offer | Eligible after 2 seconds when requested again by the mining interface |
| Experimental payload accepted by decoder | 8 MiB |

The byte limits account for serialized sizes. Live memory also includes transaction objects, indexes, and queue entries. The template and inventory can share ownership of transaction objects. A large template can exceed the configured budget even when its block is valid under the adaptive block size rules. Likewise, a cold peer may need more explicit IDs than the sender allows. Both conditions leave a fallback available.

## Deployment and operational considerations

Knuth builds the experiment with Conan `experimental_block_relay=True`. Both peers must enable `node.experimental_template_relay = true`. The option is off by default. [Reference implementation at the measured revision](https://github.com/k-nuth/kth/tree/0b253091962643611ee3a4b921cba62cb155123d/experiments/block-relay)

An operator opting in discloses the node's candidate selection to eligible peers before mining it. This can reveal transaction selection or fee policy, and explicit IDs may reveal transactions the peer has not seen through normal inventory announcements. Evaluate this with opted-in mining peers before enabling it broadly. Any wider design should budget receive-side work across all peers, bound retention through reorgs and churn, and quantify exposure from divergent and private transaction policies. The ordinary validation path remains responsible for accepting or rejecting reconstructed blocks.

## Evaluation

### Method

The experiment uses two native Knuth processes on one Linux x86-64 host with an AMD Ryzen 9 9950X3D, three chain cores and two network threads configured per process. Each case starts from the same parent for its fixture. An isolated TCP proxy shapes each direction and timestamps BCH message frames. WAN uses 40 ms one-way delay and 20 Mbit/s per direction. The constrained profile uses 75 ms one-way delay and 2 Mbit/s per direction. These are modeled links with no background traffic or induced packet loss, except for specifically dropped protocol messages.

The historical BCH mainnet cases replay exact blocks from snapshots at the preceding height. The controlled regtest cases use mined blocks that spend mature coinbase outputs. The synthetic transactions are 252-byte P2SH spends of a one-opcode redeem script, with a second output providing fixed data padding. They exercise block assembly, PoW, UTXO handling, and script validation with inexpensive scripts. This workload does not model mainnet signature verification costs. In the warm case, the receiver starts with the test transactions and the sender admits them before requesting mining work. The same binary is used for the three paths, with runtime settings selecting the relay strategy. The receiver must connect the exact target hash. A waiting `getblocktemplate` client must receive work on that hash. Each tested fallback is also checked for the expected first block message. Cases run serially and restart both nodes from copied state. Link settings, peer state, block bytes, and the block hash are controlled per comparison. Replicates use different transaction submission orders. The prepared runs and controls were executed in separate batches, and run order between protocols was not randomized. Run counts and ranges are reported alongside the measurements.

Three measurements separate critical-path traffic and user-visible delay:

- **First block frame** measures the first relevant BCH block-relay frame from sender to receiver, including its 24-byte P2P envelope. Preparation, background traffic, and repair frames are accounted for separately.
- **Body delivered** measures from the sender's connected-tip event to the proxy forwarding the last required block body or reconstruction frame to the receiver.
- **Next mining work** measures from the same sender event to the receiving client's template with the new parent. It includes transport, receiving-side processing, and the work notification. It excludes the sender's validation before the connected-tip event. The separate solution-submission clock includes that sender work.

### Historical mainnet replay

These are two examples of current-chain blocks, selected for replayability rather than sampled to represent the mainnet size distribution. Each table entry is one trial per protocol under the WAN profile. Counts exclude the coinbase.

| Height | Transactions | Raw block | First frame, BIP152 / template | Next work, BIP152 / template |
| ---: | ---: | ---: | ---: | ---: |
| 981119 | 259 | 164,068 B | 1,799 / 241 B | 520 / 586 ms |
| 981122 | 1,369 | 679,910 B | 8,458 / 240 B | 369 / 362 ms |

Template offers were 114 B and 3,440 B, respectively, including framing. The second offer included 100 explicit TXIDs alongside the inventory bitmap. These replays exercised mainnet validation without broadcasting any test traffic onto the public network. The timing pairs show little separation at these sizes and cannot establish a latency win.

### Growth scenarios

The 10,000, 50,000, and 100,000-transaction regtest fixtures are approximately 2.52, 12.60, and 25.20 MB. With the fixture coinbase, the prepared first frame was 205 B at all three sizes. The corresponding template offers were 1,331 B, 6,331 B, and 12,581 B when the inventory was warm. At 100,000 transactions, the prior shared inventory required about 3.2 MB of TXID and acknowledgement traffic in this harness. This is separate from transaction bodies and the later template offer. The 205 B announcement measures traffic at discovery. Aggregate network traffic also includes preparation, transaction relay, and recovery.

The expanded comparison reused the same fixtures and knobs. The proxy also recorded when the last required body frame was forwarded. Durations are shown as observed ranges in milliseconds. One trial is shown as one value.

| Non-coinbase transactions | Link | Relay | Runs | First frame | Body delivered | Next work |
| ---: | --- | --- | ---: | ---: | ---: | ---: |
| 10,000 | Constrained | BIP152 | 2 | 60,209 B | 328–329 | 694–701 |
| 10,000 | Constrained | Prepared template | 2 | 205 B | 84–85 | 433–444 |
| 100,000 | WAN | BIP152 | 3 | 600,211 B | 375–391 | 1,856–2,061 |
| 100,000 | WAN | Shared inventory | 3 | 12,718 B | 164–241 | 1,525–2,474 |
| 100,000 | WAN | Prepared template | 3 | 205 B | 110–115 | 1,409–1,505 |
| 100,000 | Constrained | BIP152 | 1 | 600,211 B | 2,626 | 4,342 |
| 100,000 | Constrained | Prepared template | 1 | 205 B | 146 | 1,502 |
| 125,000 | WAN | Prepared template | 1 | 205 B | 127 | 1,643 |

For the three repeated 100,000-transaction WAN cases, the prepared connection took about 2.9–3.1 s from solution submission to the next job, including local sender validation. Preparing the selection took 3.6–4.3 s from the mining RPC call to the acknowledgement check, including template selection, proxy delay, polling, and preparation. The design relies on paying that cost while the candidate is still being mined.

The initial screening runs showed a smaller gap. With the same 100,000-transaction fixture and WAN profile, next work took 1.997 s in one BIP152 trial, 1.476 s in one shared-inventory trial, and 1.383–1.551 s in two prepared trials. The initial shared-inventory result overlaps the prepared range. All timing results describe a single-host testbed with few repetitions. Production latency and tail percentiles remain open measurements.

The historical blocks can be retrieved by the heights above. The large regtest fixture at height 111 has block hash `4ed698718b04489684e1dc312aab6000f83fac35cca4781628041eb34f383311` and raw size 25,200,177 bytes. The parent chain has 110 blocks and the selected transactions spend independently funded outputs, with the same TXID order in every replay. The template-mode repetitions alternated `getblocktemplate` and `getblocktemplatelight`. The 125,000-transaction boundary fixture has raw size 31,500,177 bytes, just below the 32 MB starting block size limit, and hash `19b467f3074561814c8193700e555fe19d408c6eec44b6dde2b0592f07f5efdf`. Its template offer was 15,706 B. An initial boundary fixture was discarded because it spent an immature coinbase. The successful run used only mature inputs.

### Recovery paths exercised

| Case | Expected and observed result |
| --- | --- |
| Template received and acknowledged | A solved-template frame reconstructed the target block and the miner received work on the new tip. |
| Cold inventory, warm mempools | For the 259-transaction historical block, the peers had no acknowledged inventory slots. The 8,369 B offer carried full TXIDs, and the 241 B solved-template frame connected the block. |
| 259 transaction bodies missing in a 10,000-transaction candidate | The proxy withheld the bodies before discovery. The receiver declined to acknowledge the template. The sender used a 66,704 B shared-inventory announcement and the receiver connected the exact block. |
| Acknowledgement dropped by the proxy | Sender used the shared-inventory announcement and the receiver connected the exact block. |
| Solved block differed from the acknowledged selection | Sender used shared inventory, with an inline transaction for the different selection. |
| Receiver given an unknown template ID | Native integration test requested BIP152 and connected the block through that path. |

The native loopback and RPC test selection passed 54 cases. The separate Stratum V2 suite passed 59 cases, and the native executable also built with the experimental compile-time option disabled.

## Conclusions

The prototype demonstrates a solved-block announcement whose size is determined by the coinbase rather than the number of transactions already prepared. The strongest measured benefit is the reduction in bytes sent at discovery. The 100,000-transaction trials show lower latency to the next job than BIP152 in the tested warm conditions. The repeated WAN trials also favor the prepared path over shared inventory. The initial shared-inventory timing overlaps the prepared range, and the magnitude of the latency advantage remains workload-dependent. On the two historical replays most elapsed time was after the body reached the receiver. The design is most relevant to cooperating mining peers that have time to preannounce useful candidates and whose link makes the block-announcement burst costly.

## Future work

A readiness decision should consider the exact-template hit rate under normal mining workloads, bounded peak CPU and memory use, and tail latency across several independently operated nodes. The prototype is suitable for collecting those measurements on opted-in links.

1. Measure the combined cost of inventory exchange, template updates, and fallback over sustained workloads. Include the current ten-minute cadence and the one-minute cadence discussed in [CHIP-2025-03](https://bitcoincashresearch.org/t/chip-2025-03-faster-blocks-for-bitcoin-cash/1513). Report how often the ultimately solved selection was acknowledged in time. Delta updates or set reconciliation could reduce the offer cost when the template changes frequently.
2. Expand to live opt-in Chipnet and mainnet shadow runs across several hosts and regions. Include warm peers, restarts and reconnects, fee-policy divergence, partial and empty receiver mempools, competing templates, reorgs, and transaction bursts near discovery. Record propagation and next-job latency with the same start event and separate display of fallback and failure counts.
3. Test production transaction mixes, blocks above the current retention budget, and multiple mining peers with concurrent requests. Measure CPU, peak RSS, retained bytes, and per-peer work during preparation and recovery. Vary sender and receiver core counts to distinguish network benefits from shared-host validation time. Use repeated randomized paired trials with enough observations to report uncertainty and tail percentiles.
4. Compare equivalent native implementations of Graphene, Dino where available, and BIP152 under the same conditions. The existing studies use different hardware, topology, or latency definitions. Include a baseline that forwards Compact Blocks before full validation where the implementation supports it, and record a common start event. Review whether opportunity remains to shorten sender-side relay and validation while preserving the node's consensus and acceptance behavior.
