# Yellow Network — Builder Skill Suite

A curated, spec-verified set of Claude Code skills for everyone building on
[Yellow Network](https://yellow.org) / [Nitrolite](https://docs.yellow.org).

Every skill here is cross-checked against `docs.yellow.org/docs/0.5.x/**`,
the `@erc7824/nitrolite@0.5.3` tarball, and the active `@yellow-org/sdk@1.2.0`
package.

**14 skills, zero platform assumptions** — each one describes the
protocol, SDKs, or on-chain contracts in terms a vanilla ClearNode client
can consume directly.

---

## How to use

These are Claude Code skills. Drop them into your project's `.claude/skills/`
directory (or the equivalent on your AI tool) and Claude will surface them
automatically whenever you ask about Yellow Network topics.

```bash
# Clone the repo
git clone https://github.com/<your-org>/yellow-network-skills.git

# Copy all skills into your project
cp -r yellow-network-skills/yellow-* <your-project>/.claude/skills/
```

Or cherry-pick only the ones you need — each skill is standalone.

---

## Start here

**`yellow-network-builder`** — the entry point. Covers what Yellow solves,
the three-layer architecture (on-chain Custody + off-chain Nitro RPC + P2P
YNP), `$YELLOW` tokenomics, how to run a ClearNode locally (Docker compose,
ports, env vars), and a suite index pointing at every specialist skill.

---

## The suite

### Protocol foundations

| Skill | Covers |
| --- | --- |
| **`yellow-nitro-rpc`** | Wire format — the `{req, sig}` envelope, ECDSA secp256k1 signatures over the req-array, Unix-millisecond timestamps, canonical JSON rules, request-ID correlation |
| **`yellow-clearnode-auth`** | 3-step handshake `auth_request → auth_challenge → auth_verify`, EIP-712 `Policy` signing, JWT reuse on reconnect, `application` scope footgun, every error message verbatim |
| **`yellow-session-keys`** | Session-key generation, allowances, scopes, expiry, rotation, `revoke_session_key` RPC, EIP-712 string-amount migration note |
| **`yellow-errors`** | The complete Nitro RPC error model — **no numeric codes**, only descriptive strings — canonical catalog per domain (auth / transfers / channels / app sessions / queries) with recovery playbook |

### Operational primitives

| Skill | Covers |
| --- | --- |
| **`yellow-transfers`** | The `transfer` RPC — instant P2P, multi-asset atomic, `destination` vs `destination_user_tag`, allowances enforcement, idempotency via `get_ledger_transactions` |
| **`yellow-app-sessions`** | Multi-party off-chain accounts — `create_app_session` / `submit_app_state` / `close_app_session`, OPERATE / DEPOSIT / WITHDRAW rules, quorum math, 3 canonical patterns (escrow, stake, turn-based game), v1 signature prefix bytes (`0xA1` / `0xA2`) |
| **`yellow-state-channels`** | Channel lifecycle (RPC + on-chain), v0.5 breaking changes (zero-balance create + resize to fund), `StateIntent` enum, `Status` enum, 5-valued on-chain vs 4-valued SDK, dispute flow |
| **`yellow-deposits-withdrawals`** | On-chain funding — ERC-20 `approve` + `deposit`, native ETH handling, `withdraw`, security-token locking (v1), per-chain addresses from `get_config` |
| **`yellow-queries`** | All 12 read-only RPC methods — `get_config`, `get_assets`, `get_app_definition`, `get_channels`, `get_app_sessions`, `get_ledger_balances`, `get_ledger_entries`, `get_ledger_transactions`, `get_rpc_history`, `get_user_tag`, `get_session_keys`, `ping` — with verbatim response field names |
| **`yellow-notifications`** | The 4 server-push events — `bu` (balance update) / `cu` (channel update) / `tr` (transfer) / `asu` (app session update) — exact payload shapes, routing rule for `requestId = 0`, and the v1 polling caveat |

### On-chain reference

| Skill | Covers |
| --- | --- |
| **`yellow-custody-contract`** | Solidity-level — `IChannel` / `IDeposit` / `IChannelReader` interfaces, `VirtualApp:Custody` v0.3.0 EIP-712 domain, `STATE_TYPEHASH` & `CHALLENGE_STATE_TYPEHASH`, Channel/State/StateAllocation structs, `StateIntent` enum, `Status` enum, events, `MIN_CHALLENGE_PERIOD`, signature formats accepted (raw / EIP-191 / EIP-712 / EIP-1271 / EIP-6492) |

### SDK references

| Skill | Covers |
| --- | --- |
| **`yellow-sdk-v1`** | `@yellow-org/sdk@1.x` — the **active** upstream SDK. `Client.create(wsURL, stateSigner, txSigner, ...opts)`, `createSigners(privateKey)`, signer classes, 5 v1 method namespaces (`channels.v1.*`, `app_sessions.v1.*`, `apps.v1.*`, `user.v1.*`, `node.v1.*`), `@yellow-org/sdk-compat` status |
| **`yellow-sdk-api`** | `@erc7824/nitrolite@0.5.3` — **frozen** legacy SDK. Every exported builder/parser/signer verified against the tarball (e.g. `parseAnyRPCResponse`, not `parseRPCResponse`). Useful when maintaining older integrations |

---

## Quick-start decision tree

- **Starting a brand-new integration?** → `yellow-network-builder` → `yellow-sdk-v1` → `yellow-clearnode-auth`
- **Writing a client in a non-TS language?** → `yellow-nitro-rpc` → `yellow-clearnode-auth` → `yellow-errors`
- **Auth doesn't complete?** → `yellow-clearnode-auth` → `yellow-errors` (the "Auth" table)
- **Funds don't show up?** → `yellow-deposits-withdrawals` → `yellow-queries` (`get_ledger_balances`, `get_ledger_transactions`)
- **Building escrow / staking / a multi-party game?** → `yellow-app-sessions`
- **Writing a custom adjudicator or native on-chain integration?** → `yellow-custody-contract` → `yellow-state-channels`
- **UI needs live balance / transfer / channel updates?** → `yellow-notifications` (v0.5) or `yellow-sdk-v1` polling / `EventPoller`

---

## What's verified

Every claim about:

- RPC method names, params, response shapes
- EIP-712 domain, type hashes, field types
- Notification payloads and routing semantics
- SDK exports (tarball-verified — no guessed names)
- On-chain Solidity interfaces, events, enum values, constants
- Error messages (the full catalog)
- Chain IDs, tokens, decimals

... is backed by either a fetched `docs.yellow.org` page or the actual npm
tarball. Where the docs themselves contradict (e.g. `expires_at` ms-vs-
seconds), the skill documents both options rather than silently choosing.

---

## Versioning

All skills target the **0.5.x** protocol (current mainnet) and are aligned
with the **v1.x SDK line** (`@yellow-org/sdk`). The `@erc7824/nitrolite@0.5.3`
line is documented for legacy compatibility but is frozen upstream.

Breaking changes since v0.3 / early v0.5 are called out inline:

- Channels open **zero-balance** and fund via `resize_channel` (v0.5+)
- EIP-712 amounts are **decimal strings**, not numbers (v0.5+)
- State sig participants moved from session key → wallet (v0.5+)
- `app_name` → `application`, `expire` → `expires_at`, `wallet` → `address`, `participant` → `session_key`
- `parseRPCResponse` → `parseAnyRPCResponse` (SDK rename)
- Channel RESIZE intent → explicit DEPOSIT/WITHDRAW in v1 SDK
- Push `bu` / `cu` / `tr` / `asu` notifications → polling in v1 SDK (compat shim available)

---

## Contributing / feedback

Found an inaccuracy? Test your fix against the ClearNode sandbox first, then
open an issue or PR.

- Spec source: <https://docs.yellow.org>
- SDK sources: [`@erc7824/nitrolite`](https://www.npmjs.com/package/@erc7824/nitrolite) (legacy), [`@yellow-org/sdk`](https://www.npmjs.com/package/@yellow-org/sdk) (active)
- Sandbox ClearNode: `wss://clearnet-sandbox.yellow.com/ws`
- Mainnet ClearNode: `wss://clearnet.yellow.com/ws`

```bash
# Quick reachability check
wscat -c wss://clearnet-sandbox.yellow.com/ws
```

---

## License

MIT — see `LICENSE`. These skills are curated documentation derived from
Yellow Network's open docs and open-source SDK; re-share freely.
