# Giovanny Amador (`Eras256`)

Co-founder of [Nirium](https://nirium.xyz). I build payment and verification
infrastructure for AI agents: how an
agent pays for a service, how it checks who it is paying, and how it proves
what it did. Mostly TypeScript, Rust and Soroban.

Based in Mexico.

## What I'm building

**[Nirium](https://nirium.xyz):** signed receipts for what the ledger can't
show: what a payment was for, the payments a policy refused, and who stands
behind each record. Plus x402 payments: charge or pay per request in USDC, with
an optional policy that can refuse a payment before it is signed. For apps,
backends and AI agents. Open source and non-custodial: the user's own key signs
every payment. I co-founded it with
[Monserrat Mendoza](https://github.com/M0nsxx).

- Networks: live on Stellar mainnet, with first versions on Solana, Avalanche,
  Base and Arbitrum. [What works where](https://nirium.xyz/chains).
- Check any receipt, no account needed:
  [nirium.xyz/verify](https://nirium.xyz/verify).
- Receipts can carry a second, post-quantum signature (ML-DSA-65, NIST FIPS
  204). Our own test receipts, on mainnet, are in
  [EVIDENCE.md](https://github.com/nirium-protocol/nirium/blob/main/EVIDENCE.md).
- Stellar packages: [`nirium`](https://www.npmjs.com/package/nirium) (npm and
  [PyPI](https://pypi.org/project/nirium/)),
  [`nirium-cli`](https://www.npmjs.com/package/nirium-cli),
  [`nirium-mcp`](https://www.npmjs.com/package/nirium-mcp) and
  [`nirium-pollar-adapter`](https://www.npmjs.com/package/nirium-pollar-adapter).
- Other networks: [`nirium-solana`](https://www.npmjs.com/package/nirium-solana),
  [`nirium-avalanche`](https://www.npmjs.com/package/nirium-avalanche),
  [`nirium-base`](https://www.npmjs.com/package/nirium-base) and
  [`nirium-arbitrum`](https://www.npmjs.com/package/nirium-arbitrum).
- Code: [github.com/nirium-protocol](https://github.com/nirium-protocol).
- Two Stellar Community Fund Instawards, both paid on-chain
  ([May](https://stellar.expert/explorer/public/tx/fd0f7469ae78b76ca5c4186cd7e1b24c081c407758a92cff3a56f376d01e91d1),
  [July](https://stellar.expert/explorer/public/tx/7784ad6eb2b27ace75ce2fe4b7290fb1b8241da425331bfbda2e939b47759b7e)).
- Every claim, with its transaction hash:
  [EVIDENCE.md](https://github.com/nirium-protocol/nirium/blob/main/EVIDENCE.md).
- Open to outside contributors: 46 pull requests from people outside the
  team merged so far, through Stellar Wave (Drips) and GrantFox
  ([live list](https://nirium.xyz/stats)).

## Open source, with links you can check

**35 pull requests merged into projects I don't maintain**:
[see them all](https://github.com/search?q=author%3AEras256%20is%3Apr%20is%3Amerged%20repo%3Ax402-foundation/x402%20repo%3Astellar/stellar-dev-skill%20repo%3Astellar/stellar-mpp-sdk%20repo%3Aotter-sec/anchor%20repo%3Awevm/viem%20repo%3ATrustless-Work/agentic-escrow-research%20repo%3ASorobanAgents/agentrail%20repo%3Apollar-xyz/pollar-apps%20repo%3Aava-labs/libevm%20repo%3AShamba-Records-Limited/microvault%20repo%3AEdgadafi/remesa-liquidez%20repo%3Asafetrustcr/dApp-SafeTrust%20repo%3AHaustorium12/gold-402&type=pullrequests).

- **x402 (the HTTP payments protocol), 6 merged:** closed a gap that let
  settlement amounts exceed their authorized cap
  ([#3338](https://github.com/x402-foundation/x402/pull/3338)), fixed
  network matching for facilitators that serve several chains
  ([#3215](https://github.com/x402-foundation/x402/pull/3215)), fixed broken
  discovery URLs for MCP tools
  ([#3138](https://github.com/x402-foundation/x402/pull/3138)), fixed a crash
  in the official e2e conformance suite
  ([#3228](https://github.com/x402-foundation/x402/pull/3228)), added a
  missing check in the Stellar facilitator safety checks
  ([#3336](https://github.com/x402-foundation/x402/pull/3336)) and documented
  an unsupported Stellar setting where it is configured
  ([#3339](https://github.com/x402-foundation/x402/pull/3339)).
- **Stellar, 9 merged:** production patterns for x402 and MPP in the official
  Stellar dev skill ([#97](https://github.com/stellar/stellar-dev-skill/pull/97),
  merged after about 16 review rounds), a correction to its own MPP
  production claim ([#150](https://github.com/stellar/stellar-dev-skill/pull/150)),
  and a fix for two invalid mainnet constants in the MPP SDK
  ([#69](https://github.com/stellar/stellar-mpp-sdk/pull/69)).
- **Ava Labs libevm:** ML-DSA-65 test vectors from a second, independent
  implementation, merged into the branch of their proposed post-quantum
  signature precompile, which is not active on any network
  ([#335](https://github.com/ava-labs/libevm/pull/335)).
- **Anchor, 4 merged by the maintainer,** starting with
  [#4960](https://github.com/otter-sec/anchor/pull/4960), which removed a
  dependency that could break builds.
- **viem:** retry on QuickNode's rate-limit error code
  ([#5083](https://github.com/wevm/viem/pull/5083)).
- **Trustless Work, 6 merged:** use cases and research notes on agent-driven
  escrow in their
  [agentic-escrow-research](https://github.com/Trustless-Work/agentic-escrow-research) repo.
- **Pollar, 2 merged:** a demo app for paying x402 APIs from a Pollar
  social-login wallet ([#30](https://github.com/pollar-xyz/pollar-apps/pull/30))
  and its follow-up fixes ([#37](https://github.com/pollar-xyz/pollar-apps/pull/37)).
- **AgentRail, 2 merged:** optional public receipts for agent spends and
  proof-of-task ([#68](https://github.com/SorobanAgents/agentrail/pull/68)), and an
  opt-in `--receipt` flag in their demo ([#70](https://github.com/SorobanAgents/agentrail/pull/70)).
- **Shamba Records:** optional signed records of the loan terms a borrower
  accepted, merged into their testnet branch
  ([microvault#261](https://github.com/Shamba-Records-Limited/microvault/pull/261)).
- **TIA:** receipts for the verification, cash-out and dispute steps of a
  remittance
  ([remesa-liquidez#50](https://github.com/Edgadafi/remesa-liquidez/pull/50)).
- **SafeTrust:** optional reason and evidence on escrow disputes and resolutions
  ([dApp-SafeTrust#622](https://github.com/safetrustcr/dApp-SafeTrust/pull/622)).
- **gold-402:** a directory entry for Nirium on Base
  ([#568](https://github.com/Haustorium12/gold-402/pull/568)).
- **OpenZeppelin:** a shared mainnet facilitator was down for 32 days. I
  reported it and confirmed the fix with a real payment, not just a 200
  response
  ([relayer-plugin-x402-facilitator#47](https://github.com/OpenZeppelin/relayer-plugin-x402-facilitator/issues/47)).
- **Ethereum Attestation Service:** reported a security bug in
  `getUIDsFromAttestReceipt`, fixed in eas-sdk 2.10.0
  ([#132](https://github.com/ethereum-attestation-service/eas-sdk/issues/132)).

When I'm wrong, I say so: I closed my own
[OpenZeppelin/stellar-contracts#839](https://github.com/OpenZeppelin/stellar-contracts/issues/839)
after finding the bug was in how I built the auth entries, not in the
library.

Everything I ship is non-custodial: the user's own wallet signs, or a role
that can't move funds by design.

## Hackathons

Weekend builds. Two wins were announced by the
event itself and one was reported by the press. The last one only has my own
tweet, so take it as that.

- **ActivaChain:** 1st place, ETH Uruguay 2025
  hackathon, in a team of six with Monserrat; prize included the trip to Devconnect.
  [Announced](https://x.com/EthereumUruguay/status/1968730843498610713)
  by the event.
- **[CreatorChain](https://creatorchain-mx.vercel.app/):** 1st and 3rd
  place at ETH Mexico Monterrey 2025.
  [Announced](https://x.com/ethereum_mexico/status/1989005140838265067). Built with two
  other teammates.
- **Sui Loop:** 3rd place at the FinTech World Cup México 2026 national
  qualifiers (March 2026), behind Linko and Network Bank, with Monserrat.
  [Reported](https://ecosistemastartup.com/?p=69334) by the press. The project
  has been paused since March 2026.
- **[BioShield Insurance](https://bioshield-insurance.vercel.app/):** won
  the FDA Track at DeSci Builders Hackathon 2025, with Monserrat. Source: [my own tweet](https://x.com/vaiossx/status/1972064428091924681).

---

## Check it yourself

[All my PRs](https://github.com/search?q=author%3AEras256+is%3Apr&type=pullrequests)
·
[all my issues](https://github.com/search?q=author%3AEras256+is%3Aissue&type=issues)

**Contact:** X [@vaiossx](https://x.com/vaiossx) · Discord: `vaiossx`
