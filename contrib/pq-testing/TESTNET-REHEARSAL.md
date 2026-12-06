# BTCO post-quantum upgrade: testnet rehearsal

For pool operators and node operators. The testnet is a private BTCO network for this rehearsal. Its post-quantum schedule is fixed in the code, so every stage of the upgrade happens with real, merge-mined 6-minute blocks, under the same start-up checks as mainnet. Nothing here touches mainnet.

For what each stage changes, see [POOL-TEST-GUIDE.md](POOL-TEST-GUIDE.md) (pools) and [NODE-EXPLORER-TEST-GUIDE.md](NODE-EXPLORER-TEST-GUIDE.md) (nodes, explorers). Try the regtest steps there first if you have not.

## Build

Same as step 1 of [POOL-TEST-GUIDE.md](POOL-TEST-GUIDE.md): a separate folder, `./configure --disable-fuzz-binary --without-gui`, binaries in `src/`. Use the commit we announce for the rehearsal: every participant must run the same schedule.

## Connect

| | |
|---|---|
| Network | `-testnet` (data in `<datadir>/testnet3`) |
| P2P port | 29712 |
| RPC port | 29711 |
| Addresses | `tbtco1…` (old), `tbtco1z…` (post-quantum, P2MR, 64 characters) |
| Seed node | `<SEED-IP>:29712` (published before the start) |

The rehearsal starts from the genesis block. **Delete `<datadir>/testnet3` from any earlier testnet run** (keep the config file): the old chain is not valid under this schedule.

`bitcoinoil.conf`:
```ini
testnet=1
server=1
[test]
addnode=<SEED-IP>:29712
rpcport=29711
port=29712
rpcuser=...
rpcpassword=...
fallbackfee=0.0002
```

Check:
```bash
./src/bitcoinoil-cli -testnet getblockchaininfo        # "chain": "test"
./src/bitcoinoil-cli -testnet getdeploymentinfo        # pq, pq_phase_a, pq_ec_off with heights 300, 340, 1900
```
`getblocktemplate` reports `pq_height`, `pq_phase_a_height`, `pq_ec_off_height`, `pq_p2mr_active` and `pq_coinbase_must_be_p2mr`.

## Schedule

Times are approximate, counted from block 110 (T0), assuming 6-minute blocks. Blocks before 110 are at minimum difficulty and come within minutes. Right after 110, blocks may come faster until ASERT has adjusted to the pools' hashrate, so everything may run early: watch the height, not the clock. We will post the actual times as the chain moves.

| Height | ≈ Time | Stage | What happens |
|---|---|---|---|
| 0–109 | before T0 | Bootstrap | Minimum difficulty. Old (`tbtco1…`) coinbase addresses. Coins mature from block 100. |
| 1–299 | until T0+19 h | Guard window | No block may create a `tbtco1z…` output (`pq-output-premature`). It covers the whole run-up. |
| 110 | T0 | ASERT + MWEB | 6-minute blocks; MWEB peg-ins possible. |
| 299 | T0+19 h | | `getnewaddress "" p2mr` works from here (the next block is PQHeight). |
| **300** | **T0+19 h** | **PQHeight** (`pq`) | P2MR validated, MWEB paused (no peg-ins, MWEB coins may only leave to `tbtco1z…`). `getauxblock` pays `tbtco1z…`. |
| **340** | **T0+23 h** (PQ+4 h) | **Phase A** (`pq_phase_a`) | Every new output, the coinbase included, must be `tbtco1z…`. |
| 400 | T0+29 h | | The first `tbtco1z…` rewards (block 300) mature. |
| 440 | T0+33 h | | The last old-address reward (block 339) matures: migrate it. |
| **1900** | **≈ T0+7.5 days** (Phase A+6.5 days) | **EC-off** (`pq_ec_off`) | Old signatures invalid. Unmigrated old coins and MWEB coins are frozen. The MWEB block must be empty. |

Why EC-off is so late: mainnet and testnet refuse to start unless EC-off is at least 100 (coinbase maturity) + 1,440 blocks after Phase A, so that the last old-address reward has matured and still has a day to be moved. Testnet uses that minimum plus 20 blocks. Mainnet's plan: Phase A at PQHeight + 2,016, EC-off at PQHeight + 6,720.

## What each pool does

**Before 300 (run-up, T0 to T0+19 h)**
- Mine normally to your current (old) payout address, with `createauxblock`/`submitauxblock` or `getauxblock`/`getauxblock <hash> <auxpow>`.
- Optional: peg some coins into MWEB (`tbtcomweb…` address) so you can move them out after 300.
- `getauxblock` with an encrypted wallet: unlock it once (`walletpassphrase`) and run `keypoolrefill` before 300.
- From block 299: create the post-quantum master address, `getnewaddress "" p2mr` (`tbtco1z…`), back up the wallet again (`backupwallet`) and store `exportpqsecret` offline.

**300–339 (4 hours): switch payouts**
- **Switch the YIIMP master wallet address of the coin to the `tbtco1z…` address before block 340.** A `createauxblock` with an old address is rejected from 340 on. `getauxblock` switches by itself at 300.
- Register at least one test miner with a `tbtco1z…` address (64 characters): stratum login, database, `validateaddress`.
- Check that blocks found after the switch pay the `tbtco1z…` address.

**From 340: Phase A**
- Keep mining; check no aux block is rejected. Any rejection: send the error text.
- From 400: run normal YIIMP payouts (`sendmany`) from `tbtco1z…` rewards. Note the time per payout, the fee and the transaction size. Minimum payout above 6,198 sat.
- From 440: move every remaining old-address coin of the pool wallet to `tbtco1z…`; move MWEB coins out to `tbtco1z…`.
- Locked-wallet case (`getauxblock` pools): with the wallet locked, `getauxblock` and `getnewaddress` must keep working. On a **second, spare node or wallet** only (it will stop producing work): a locked wallet that was never unlocked after its post-quantum keys were created pays an old address with a warning between 300 and 339, and from 340 `getauxblock` fails with instructions. Check the warning and the message reach your logs.

**Planned reorg (coordinated)**
- After 440, at a height and time we announce in advance, we mine a competing branch of a few blocks and release it. Keep your pool running.
- Check that YIIMP marks the replaced blocks as orphans, does not pay their rewards, keeps the stratum work current, and that `getauxblock`/`createauxblock` resume on the new tip.

**Before 1900: EC-off**
- All pool funds must be on single-key `tbtco1z…` addresses (no multisig or time-locked wallets).
- After 1900: payouts still work; `getbalances` lists old coins as frozen. Mining continues unchanged.

## Node and explorer operators

Follow the chain through every stage. Check: P2MR addresses and large inputs (about 2,023 vB) display, the stage indicator switches at 300, 340 and 1900, MWEB pages show the pause, ElectrumX indexes `tbtco1z…` scripthashes, and everything follows the planned reorg.

## What to report

1. Pool name, node commit, YIIMP version, and whether you use `createauxblock` or `getauxblock`.
2. The height of the first block you found paying `tbtco1z…`, and any aux block rejected (with the error text).
3. Payouts: number of outputs, time to sign, fee, size.
4. The locked-wallet case: warning and failure messages as seen in your logs.
5. The planned reorg: orphans detected, payouts correct, time to resume work.
6. After EC-off: balances, frozen coins, any payout failure.
7. Anything unexpected: copy the full message, with the height and time.

Please report as comments on https://github.com/escapeneo/bitcoinoil/pull/27.
