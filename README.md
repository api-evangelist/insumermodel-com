# InsumerAPI

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

InsumerAPI, built by The Insumer Model™, provides condition‑based wallet authentication for developers and AI agents across 37 blockchain networks. By sending a wallet address and a programmable condition, callers receive an ECDSA‑signed boolean attestation that can be verified offline. The service never exposes wallet balances and supports optional Merkle proofs for on‑chain verification. It offers endpoints for token balance checks, NFT ownership, EAS attestations, custom view calls, and compliance templates, all secured without shared secrets or identity‑first credentials. Products are available for stores, clubs, and communities, and the platform is licensed to partners such as Skye Meta.

**Areas:** Wallet Auth · Blockchain · AI Agents · Condition-Based Access · Cryptocurrency · Developer Tools

## InsumerAPI on APIs.io

Everything profiled for InsumerAPI is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/insumermodel-com/](https://apis.io/providers/insumermodel-com/)** — or go straight to one of the APIs or properties below.

### APIs (10)

- [insumermodel-com Agent Commerce Protocols API](https://apis.io/apis/insumermodel-com/insumermodel-com-agent-commerce-protocols-api/) — The same discount decision returned in ACP (OpenAI/Stripe) and UCP (Google) formats for AI agent commerce flows.
- [insumermodel-com Agent Onboarding API](https://apis.io/apis/insumermodel-com/insumermodel-com-agent-onboarding-api/) — How software gets and keeps access with no human in the loop. Buy a key or top up credits with USDC; the transaction sender wallet becomes the key identity,…
- [insumermodel-com Discounts & Codes API](https://apis.io/apis/insumermodel-com/insumermodel-com-discounts-codes-api/) — Turn a condition verdict into a price. Calculate a discount, create a signed code (INSR-XXXXX, valid 30 minutes), validate that code from a merchant…
- [insumermodel-com Discovery API](https://apis.io/apis/insumermodel-com/insumermodel-com-discovery-api/) — Browse merchants, tokens, and NFT collections in the public directory.
- [insumermodel-com Keys & Billing API](https://apis.io/apis/insumermodel-com/insumermodel-com-keys-billing-api/) — Key lifecycle and billing. Free email signup, on-chain purchase, card subscriptions, credit balance and top-ups, account lookup, billing portal.
- [insumermodel-com Merchant Setup API](https://apis.io/apis/insumermodel-com/insumermodel-com-merchant-setup-api/) — Create and administer a merchant programmatically. Token and NFT tiers, discount settings, domain verification, directory publishing, credits, ownership…
- [insumermodel-com Platform API](https://apis.io/apis/insumermodel-com/insumermodel-com-platform-api/) — Service health and chain-support requests.
- [insumermodel-com Point of Sale API](https://apis.io/apis/insumermodel-com/insumermodel-com-point-of-sale-api/) — In-person recognition. Partner-operated scanner PINs, login-less scanner sessions, and pass verification. The partner builds only UI; signing stays inside…
- [insumermodel-com Trust Fact Profiles API](https://apis.io/apis/insumermodel-com/insumermodel-com-trust-fact-profiles-api/) — Structured, signed fact profiles for a wallet, organized by dimension, singly or in batches. No score, no opinion, just cryptographically verifiable…
- [insumermodel-com Wallet Auth API](https://apis.io/apis/insumermodel-com/insumermodel-com-wallet-auth-api/) — The primitive. Read wallet state, evaluate it against caller-supplied conditions, return a signed boolean. Conditions in, signed attestations out. Balances…

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [insumermodel-com-mcp.yml](https://apis.io/servers/insumermodel-com/insumermodel-com-mcp-yml/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [InsumerAPI Agentic Access](https://apis.io/agentic-access/insumermodel-com/insumermodel-com-agentic-access/)

#### JSON Schema (7)

The data models the API reads and writes.

- [ChainId](https://apis.io/schemas/insumermodel-com/insumermodel-com-chain-id/)
- [Condition](https://apis.io/schemas/insumermodel-com/insumermodel-com-condition/)
- [Meta](https://apis.io/schemas/insumermodel-com/insumermodel-com-meta/)
- [NftConfig](https://apis.io/schemas/insumermodel-com/insumermodel-com-nft-config/)
- [SenderSignature](https://apis.io/schemas/insumermodel-com/insumermodel-com-sender-signature/)
- [TokenConfig](https://apis.io/schemas/insumermodel-com/insumermodel-com-token-config/)
- [WalletProof](https://apis.io/schemas/insumermodel-com/insumermodel-com-wallet-proof/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Insumermodel Com Context](https://apis.io/jsonld/insumermodel-com/insumermodel-com-context/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [InsumerAPI API Rules](https://apis.io/rules/insumermodel-com/insumermodel-com-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [InsumerAPI Authentication](https://apis.io/security/insumermodel-com/insumermodel-com-authentication/)
- [InsumerAPI Domain Security](https://apis.io/security/insumermodel-com/insumermodel-com-domain-security/)
- [InsumerAPI Vulnerability Disclosure](https://apis.io/security/insumermodel-com/insumermodel-com-vulnerability-disclosure/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [InsumerAPI Plans Pricing](https://apis.io/plans/insumermodel-com/insumermodel-com-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [InsumerAPI Rate Limits](https://apis.io/rate-limits/insumermodel-com/insumermodel-com-rate-limits/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://insumermodel.com/)
- [Documentation](https://insumermodel.com/developers/)
- [Getting started](https://insumermodel.com/developers/quickstart/)
- [API reference](https://insumermodel.com/openapi.json)
- [Pricing](https://insumermodel.com/pricing/)
- [Sign up](https://insumermodel.com/developers/quickstart/)
- [Support](https://insumermodel.com/contact/)
- [Changelog](https://insumermodel.com/developers/changelog/)
- [Blog](https://insumermodel.com/blog/)
- [Terms of service](https://insumermodel.com/terms-of-service/)
- [Privacy policy](https://insumermodel.com/privacy-policy/)
- [GitHub](https://github.com/insumerapi)

## API Evangelist rating

**Kin Score 67.7** — exemplar · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 85.0 |
| Contract quality | 75.2 |
| Contract governance | 22.0 |
| Operational transparency | 45.7 |
| Developer ergonomics | 70.7 |
| Access clarity | 71.9 |

**Agent readiness 46.9** — agent-ready (gated down from agent-native)

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | documented (partial credit) |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | verified |
| Event Surface Described | — |
| Agent Skills | unknown |
| Well Known Catalog | yes |
| Consent Identity | signal |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | paginated |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | yes |
| Markdown Negotiation | yes |
| Unattended Agent Grants | na |

**Regulatory alignment 27.7** — Payments

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/insumermodel-com/](https://apis.io/providers/insumermodel-com/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for InsumerAPI: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/insumermodel-com/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
