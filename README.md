# Smart account relayer proxy

This Cloudflare Worker submits fee-sponsored Stellar testnet transactions for smart account wallets.
It checks each submission and then forwards it to [OpenZeppelin Relayer Channels](https://docs.openzeppelin.com/relayer), so a wallet app needs no Relayer API key.
It is the `relayer-proxy` of the [Stellar smart account kit](https://github.com/stellar/smart-account-kit) at `v0.11.0`, changed by Soneso.
The [`NOTICE`](NOTICE) file lists every change.

The proxy runs on testnet at `https://smart-account-relayer-proxy-next.soneso.workers.dev`.
The smart account demos of the Soneso Stellar SDKs submit their transactions through it: [KMP](https://github.com/Soneso/kmp-stellar-sdk/tree/main/smart-account-demo), [iOS](https://github.com/Soneso/ios-oz-smartaccount-demo), and [Flutter](https://github.com/Soneso/flutter-oz-smartaccount-demo).

> [!CAUTION]
> **Unaudited testnet service.**
> This proxy has not received an independent third-party security audit.
> Defects or bad configuration can spend the relayer balance or interrupt submission.
> Review every allowlist and limit before you deploy a copy.
> Limit the fee balance and spending capacity to an acceptable loss.

## What the proxy sponsors

The configuration in `wrangler.toml` sets these limits:

- Network: Stellar testnet only.
- Wallets: any contract that runs one of three account builds, stellar-accounts v0.8.0 (`c514d35e…`), v0.7.3 (`203e2970…`), or stellar-contracts at commit `1e513890` (`1b5f4534…`).
- Deployments: new wallets of stellar-accounts v0.8.0 only, through an allowed deployer (the shared deployer `GAAH4OT36RRCCAGKARGPN2HLHT2NOBVFHO4GUHA6CF7UKQ4MMV24WQ4N` and the SDK live-test deployer `GDQPJLYUUOATPPYMSLTSTVVW4N3XV73CDY3YH4EPFC34I5EISQYWT5PS`) or a source-signed dedicated deployer.
- Wallet functions: `execute`, `upgrade`, `add_policy`, `remove_policy`, `add_signer`, `remove_signer`, `add_context_rule`, `remove_context_rule`, `batch_add_signer`, `update_context_rule_name`, and `update_context_rule_valid_until`.
- Token transfers and approvals: Stellar Asset Contracts and two DEMO token contracts, `CCKSQZAFOL6ALXMFYXVUN3XRWISPWL35BWNK3EJ3NBPOPW23VQDGVVGY` and `CCUX7JEJBAUCTFWXY5LQ4FOVIXF2ZWBTPXXZQN5CTGMJ7A2LUHYU22MY`.
- Fees: the simulated resource fee of every submission is at most 1,000,000,000 stroops (100 XLM). A signed `xdr` submission also has a total fee of at most 1,010,000,000 stroops (101 XLM). These limits are for testnet, where XLM has no value. They also apply when `NETWORK` is `mainnet`, so set lower limits there.
- Rate limits: 10 submissions per client IP and 100 submissions in total in each 60-second window. A submission over a limit gets HTTP 429 with a `Retry-After` header.
- Browser origins: `https://smart-account-kit.pages.dev`, `http://localhost:9003`, `http://localhost:5173`, and `http://127.0.0.1:5173`. Requests without an `Origin` header, such as those from mobile and desktop apps, pass the origin check.

The proxy mints one Relayer API key for each client IP through the Relayer's public `/gen` endpoint and stores it in the `API_KEYS` KV namespace.
The Relayer resets its usage limits every 24 hours.
If a channel account is missing after a testnet reset, the proxy funds it through Friendbot and retries for up to 5 minutes.

## Differences from the kit's proxy

- Token approvals: the proxy sponsors a wallet's `approve` on an allowed token with the checks of a transfer. The kit's proxy refuses it.
- Delegated signers: transfers, approvals, and wallet invocations may carry auth entries of `G…` accounts rooted at the wallet's `__check_auth`, within the limit of 8 entries. The proxy checks only this shape, not whether an account is one of the wallet's `Delegated(G…)` signers. On chain, the Soroban host verifies only the entries that the wallet consumes. The kit's proxy refuses such entries.
- Fee ceilings: the resource fee ceiling for every submission is 100 XLM, where the kit's is 0.1 XLM. The total fee ceiling for signed `xdr` submissions is 101 XLM, where the kit's is 0.11 XLM. On testnet in December 2026, creating a wallet cost about 10 XLM and the first use of a context rule cost 69 XLM.

## API endpoints

### Health check

```
GET /
```

Returns the status, the service name, and the network.

### Submit a transaction

```
POST /
Body: { "func": "base64-encoded-func", "auth": ["base64-auth-entry", ...] }
Body: { "xdr": "base64-signed-transaction-envelope" }
```

A `func` submission holds an allowlisted wallet invocation or an allowlisted direct token transfer or approval, with at most 8 auth entries.
Wallet auth entries need V1 or V2 address credentials.
Beside the wallet's own entries, both kinds may carry entries of `G…` accounts in any order.
The proxy does not check signer membership or duplicates. On chain, the Soroban host verifies only the entries that the wallet consumes.
A delegated entry needs V1 or V2 address credentials of a `G…` account and the wallet's `__check_auth` as its root, with no sub-invocations.

A `func` submission may also hold one `createContractV2` function with one matching V1 deploy authorization entry.
A deployment must contain one External WebAuthn signer and a credential-derived salt.
Its verifier and every policy-map key must be contract addresses.
The proxy does not check the policy values.

A direct token transfer or approval requires exactly one V1 or V2 address authorization entry from an allowlisted wallet.
Entries of `G…` accounts rooted at the wallet's `__check_auth` may accompany it.
Its `from` address must be a contract, and the wallet must match it.
The wallet entry's authorization root must match the complete call and contain no sub-invocations.
The target must be a Stellar Asset Contract or a custom token in the token allowlist.
To confirm the Stellar Asset Contract executable, the proxy reads the contract instance through RPC.
It rejects the call if this check fails or RPC returns an error.

A signed `xdr` submission holds one source-signed dedicated-deployer `createContractV2` operation.
Its source must equal its preimage deployer, and the shared deployer cannot be the source.
The operation must contain exactly one authorization entry with source-account credentials.
Its root must match the operation's `createContractV2` and contain no sub-invocations.

The proxy simulates every submission before it reads or mints an API key.
It rejects a failed simulation, a simulation that needs a restore, and a resource fee over the ceiling.
For a signed envelope, the declared footprint must contain every simulated key.
A key that the envelope declares as read-write also satisfies a simulated read-only key.
The declared resource fee must be at most `2 * minResourceFee + 10000` stroops, which covers fee drift between the client's and the proxy's simulation.
The proxy does not compare instruction or byte counts, because they drift between two simulations.
An envelope that declares too few resources can still fail on chain after the sponsor pays.
The total fee ceiling, the fee margin, and the rate limits bound that loss for each request.

These checks constrain relayer spending. They do not prove wallet ownership.

### Status

```
GET /status
```

Returns the resolved client IP, the network, and whether the proxy has minted an API key for that IP.

## Deploy a copy

Change the Worker name, the KV namespace ID, the origins, and the allowlists in `wrangler.toml`, then deploy:

```bash
pnpm install
pnpm exec wrangler kv namespace create API_KEYS
# Put the new namespace ID into wrangler.toml.
pnpm exec wrangler deploy
```

The proxy keeps all of its runtime configuration in `wrangler.toml`; it needs no secrets.
`ALLOWED_WALLET_CONTRACT_IDS` admits the listed wallets directly, and any other wallet passes only when it runs a listed account build.
`ALLOWED_DEPLOYER_ADDRESSES` applies to `func` deployments only, and a signed `xdr` deployment must name its own source as the deployer.
`ALLOWED_ACCOUNT_WASM_HASHES` lists the account builds that a sponsored wallet call may run.
`ALLOWED_DEPLOY_WASM_HASHES` lists the account builds that a sponsored deployment may install, and falls back to the wallet list when it is empty.
Keep older builds in the wallet list so that their wallets keep fee sponsorship, and remove them from the deploy list to stop sponsoring new wallets on them.
`ALLOWED_TOKEN_CONTRACT_IDS` lists custom token contracts, separated by commas; an empty value permits only Stellar Asset Contracts.
The proxy skips the Stellar Asset Contract check for listed tokens, so review each token before you add it.

For a local run with `pnpm exec wrangler dev`, copy `.dev.vars.example` to `.dev.vars` to override values from `wrangler.toml`.

The kit's configuration sets `cpu_ms = 300_000` in a `[limits]` block for the testnet retries.
This CPU limit needs the Workers Paid plan, so this configuration has no `[limits]` block.

## Tests

```bash
pnpm install
pnpm test
pnpm exec tsc --noEmit
```

CI runs the same commands on every push and pull request to `main`.

## License

[Apache License 2.0](LICENSE). See [`NOTICE`](NOTICE) for the origin and the changes.
