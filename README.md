# Supra Ledger app

A Ledger device app for the [Supra L1](https://supra.com) blockchain, brought up to Ledger's current requirements for a listing in Ledger Live.

> **Unofficial.** This project is not affiliated with or endorsed by Supra or the Entropy Foundation. The Supra name and logo belong to their owners.
>
> **Not audited.** No independent security audit has been done yet, only a first in-house audit with Claude Fable 5.2.

This repository only presents the project. The source code is kept private for now and is available to the Supra team on request.

**Donations** (SUPRA, to support the work): `0x71aefd4fcbbee556b4115232f9cf5d14627c14806a0d7651a3a3f12140e3e2ea`

## Status

| Area | State |
|---|---|
| Devices | Nano S Plus, Nano X, Stax, Flex, Apex P |
| UI | NBGL use-case API on all devices, info and settings pages per Ledger's design guidelines |
| SDK | Ledger SDK v27.1.7, `Makefile.standard_app`, `lib_standard_app` |
| CI | Ledger's mandatory workflows (build, guidelines enforcer), CodeQL, unit tests, lint, spell check, functional tests, host-library tests against the emulated app, checked before every merge (on GitHub or with the same checks in Ledger's dev-tools image): all green except the enforcer's `APP_LOAD_PARAMS` check, which can only pass once the app is registered in Ledger's app database |
| Release | 0.1.0 (tagged, binaries with SHA-256 hashes); work after it on the main branch |
| Tests | Ragger functional tests with snapshots of every review screen on all five devices (592 passing); unit tests covering 92 % of the app's parser and helper code, including every truncated and extended form of each clear-signed transaction |
| Host library | `hw-app-supra` (TypeScript, any Ledger transport), tested end to end against the app in Speculos, with an integration guide for wallet teams |
| Fuzzing | Transaction-parser fuzzer covering every clear-signed function, run with ASan, UBSan and MSan in Ledger's ClusterFuzzLite workflow and with ASan and UBSan before every merge, no findings |
| Security review | First in-house audit of the whole app with Claude Fable 5.2 (November 2026): 2 medium and 5 low findings, all fixed and covered by tests ([details](#in-house-audit)). It does not replace the independent security audit, which is still to come |
| Static analysis | CodeQL `security-and-quality`: 0 results (last GitHub run 2026-11-12); Clang Static Analyzer on all five devices before every merge: no findings |

## Features

- **Clear signing** of the framework functions wallets use, checked against the Supra framework as deployed on mainnet:
  - transfers: `supra_account::transfer`, `transfer_coins`, `coin::transfer`
  - batch transfers: `supra_account::batch_transfer`, `batch_transfer_coins`, with every receiver and amount and the total
  - staking with delegation pools: `pbo_delegation_pool::add_stake`, `unlock`, `reactivate_stake`, `withdraw`
  - fungible assets: `primary_fungible_store::transfer`
  - vesting releases: `vesting_without_staking::vest`, `vest_individual`
  - PoEL rewards and iAsset redemptions of Supra IntraLayer (`poel`, mainnet): `claim_rewards`, `withdraw_rewards`, `update_rewards`, `redeem_request`, `redeem_iasset`
  - multisig accounts (`multisig_account`): approvals, rejections and votes, proposals with the **proposed transaction decoded**, and executions by the multisig account
  - chosen from Suprascan's module ranking, so the functions end users call most are covered; signatures checked against the on-chain ABI
  - all of these also as **fee payer** and **multi-agent** transactions: the review adds the sender, the co-signers and the fee payer
- **Every transaction review** ends with the maximum gas fee, the expiration time in UTC and, unless it is mainnet, the network (testnet or chain ID)
- **Amounts** in `SUPRA` with 8 decimals, for the coin and for the SUPRA fungible asset, and with ticker for the iAssets iETH, iSUPRA, iUSDT, iUSDC and iWBTC (all verified on chain); other coins and assets in base units next to their full type
- **Address verification** on the device, in the long form StarKey and Suprascan use
- **Blind-signing setting**, off by default; with it off, the device explains why and offers to open the settings
- **Message signing**: printable ASCII is shown in full; other UTF-8 text (umlauts, emoji, line breaks) only with blind signing and as a hash, like Ledger's Solana app; data with other control characters is refused
- **Path restriction**: only account paths `m/44'/<coin type>'/<account>'/<change>'/<index>'`, every level hardened (SLIP-10 ed25519)
- **Security fixes** over the upstream app, including stricter detection of the clear-signed framework functions, a length check so no byte is signed without being decoded, key material removed from debug output and checked crypto calls

## In-house audit

A first audit of the whole app, done in-house with Claude Fable 5.2 (an AI model by Anthropic) on 2026-11-14. The fixes were merged on 2026-11-15. **This is not the independent security audit**, which is still to come (see "Road to a listing").

- **Scope:** all of the app's C code (about 4,300 lines), the build configuration, the host library and the CI.
- **Method:** a code review against Ledger's development and security requirements. Four of the seven findings were reproduced in Ledger's Speculos emulator before the fix and checked again after it. The other three were found by reading the code and are covered by new tests.
- **Result:** no finding allowed signing without a review on the device, and none exposed key material.

### Findings

| ID | Severity | Area | Finding | Status |
|---|---|---|---|---|
| M1 | Medium | Display | During clear signing, a very long coin type was shown cut off, so two coins of the same module could not be told apart | Fixed: names are never shown cut; such transactions need blind signing |
| M2 | Medium | Parser, display | Module, function and struct names were shown as sent, so control characters could make the screen differ from the signed data | Fixed: only valid Move names are accepted |
| N1 | Low | Paths | Paths of any depth from 2 to 10 levels were accepted | Fixed: exactly five hardened levels |
| N2 | Low | Request state | Commands arriving during a review were refused by the SDK only | Fixed: the app checks the request itself before signing |
| N3 | Low | Request state | Request data stayed in memory after an answer or an error | Fixed: wiped after every answer and every error |
| N4 | Low | Messages | Messages with control characters could be blind-signed; such data can resemble on-chain structures | Fixed: rejected, except tab and line breaks |
| N5 | Low | Sign command | Found while fixing: a path that could not be read left the request open | Fixed: any path error ends the request |

### Tests and results

| Test | Result |
|---|---|
| Emulator reproduction of each finding, before the fix | 4 of 7 reproduced: M1, M2, N2 and N5 (N1, N3 and N4 were found by reading the code) |
| The same emulator probes, after the fix | long coin type → blind signing; invalid names → rejected; unreadable path → request ended |
| New regression tests | unit tests for names, message text and path depth; functional tests for every rejection and for both blind-signing fallbacks, with new screenshots on all five devices |
| Full test suite after the fixes | 5 builds without warnings, unit tests 11/11, Ragger 592 passed, Ledger guidelines enforcer and Clang Static Analyzer without findings, fuzzer 9.9 million runs without findings, host library 14/14 against the emulator |

**Still open:**
- **Not covered:** physical devices, the Ledger SDK itself, and a new CodeQL run on GitHub.
- **Smaller notes, not fixed yet:**
  - the public-key response still carries a chain code that Ed25519 has no use for
  - the fuzzer does not yet cover the display formatting
  - the CI tools are not pinned to exact versions

The full report is available to the Supra team on request.

## Demo

Verifying the address, sending SUPRA and staking SUPRA, as the app shows them in Ledger's Speculos emulator (frames taken from the functional tests).

| Nano X | Flex |
|---|---|
| <img src="demo/nanox.gif" width="420" alt="Nano X: verify address, send SUPRA, stake SUPRA"> | <img src="demo/flex.gif" width="270" alt="Flex: verify address, send SUPRA, stake SUPRA"> |

## Screenshots

| Device | Home | Transfer review | Staking review | Blind-signing warning |
|---|---|---|---|---|
| Nano S Plus | <img src="screenshots/nanosp/home.png" width="200"> | <img src="screenshots/nanosp/transfer_receiver.png" width="200"> | <img src="screenshots/nanosp/staking_review.png" width="200"> | <img src="screenshots/nanosp/blind_signing_warning.png" width="200"> |
| Nano X | <img src="screenshots/nanox/home.png" width="200"> | <img src="screenshots/nanox/transfer_receiver.png" width="200"> | <img src="screenshots/nanox/staking_review.png" width="200"> | <img src="screenshots/nanox/blind_signing_warning.png" width="200"> |
| Stax | <img src="screenshots/stax/home.png" width="160"> | <img src="screenshots/stax/transfer_receiver.png" width="160"> | <img src="screenshots/stax/staking_review.png" width="160"> | <img src="screenshots/stax/blind_signing_warning.png" width="160"> |
| Flex | <img src="screenshots/flex/home.png" width="160"> | <img src="screenshots/flex/transfer_receiver.png" width="160"> | <img src="screenshots/flex/staking_review.png" width="160"> | <img src="screenshots/flex/blind_signing_warning.png" width="160"> |
| Apex P | <img src="screenshots/apex_p/home.png" width="160"> | <img src="screenshots/apex_p/transfer_receiver.png" width="160"> | <img src="screenshots/apex_p/staking_review.png" width="160"> | <img src="screenshots/apex_p/blind_signing_warning.png" width="160"> |

## For wallets

Wallets talk to the app through `hw-app-supra`:

```ts
const supra = new Supra(transport);
const { address } = await supra.getAddress("m/44'/637'/0'/0'/0'", true);
const { signature } = await supra.signTransaction(path, rawTransactionSigningMessage(bcsRawTransaction));
```

It derives the same addresses as Supra's SDK and StarKey (accounts numbered like StarKey, checked with a test phrase), signs exactly what Supra's SDKs sign, and reports every device status (rejected, blind signing off, wrong app open) as a typed error. The integration guide covers paths, signing formats, what the device shows, limits and a checklist for wallet teams such as StarKey.

## Road to a listing

Done: development basis, Ledger toolchain, security and signing basics, NBGL UI on all current devices, test coverage, clear signing of transfers, batches, staking, fungible assets, vesting, PoEL / iAssets, multisig accounts, fee payer and multi-agent transactions, host library and integration guide.

Next:
1. Wallet integration (StarKey) and publishing the host library
2. Further tokens as they come into common use, each verified on chain
3. Security audit and submission to Ledger

## Proof of state

The work shown here corresponds to commit `40e9e6d3cb69c734ff6bd888908a41056c9fc705` of the private repository.

## Contact

Developer: r3new ([renewid on GitHub](https://github.com/renewid))

© 2026 [r3new](https://t.me/supraofficialceo). Text and screenshots in this repository: all rights reserved.
