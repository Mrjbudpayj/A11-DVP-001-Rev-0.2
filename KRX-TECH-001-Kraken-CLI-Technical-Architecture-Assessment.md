# KRX-TECH-001 — Kraken CLI Technical Architecture Assessment

**Record type:** Draft technical case-study note
**Disposition:** PROPOSED — NOT ADOPTED — NOT FILED — NON-EXECUTORY — NOT IMPLEMENTED — NOT FUNDED
**Governance posture:** S0 HOLD — ACTIVE
**Execution authority:** 0.0000 / NONE
**Authorized budget:** $0.00
**Assessment status:** Preliminary source inspection; runtime and independent verification remain open

This note treats Kraken CLI as an architectural reference, not as an approved A11 technology, a trading recommendation, or evidence that any A11 control is satisfied. It does not modify FIA-KNOW-001 v0.1, FIA-R01 through FIA-R06, or FIA-AUTH-001 v0.1. References to those items are conceptual only; the baselines and their stated coverage gaps remain unchanged.

## 1. Purpose and scope

Examine the repository structure, operating modes, workspace routing, structured output, recording, and selected permission and supply-chain boundaries in `krakenfx/kraken-cli`. The principal architectural question is how one product can expose observation, simulation, and live account operations without treating capability as authority.

The review was limited to read-only inspection of repository documentation and source at the pinned revision below. No Kraken CLI binary was downloaded or run, no installer was executed, no account was accessed, no credentials were handled, and no market or transaction operation was performed. Tests and release-signature verification were not run. This is not a complete security audit, financial suitability review, legal analysis, or FIA conformance determination.

## 2. Source basis and repository topology

**Pinned source:** [`krakenfx/kraken-cli` v0.6.0, commit `981418e32c40f523628d0f359af729194fe936c7`](https://github.com/krakenfx/kraken-cli/tree/981418e32c40f523628d0f359af729194fe936c7). The GitHub release page identifies v0.6.0 with that target commit. This pins the reviewed source snapshot; it does not establish that a downloaded binary corresponds to it.

The inspected root `Cargo.toml` defines a Rust workspace (`crates/*`). `kraken-app` is shared application logic. The `kraken-cli` package builds three binaries: `kraken`, `kraken-mcp`, and `kraken-shell`; the MCP and shell binaries are adapters over their respective crates. The typed command contract is in `kraken-contract`.

The published catalog and README agree at this pinned revision: 191 commands in 15 groups; 155 entries have MCP tool reach; 46 commands carry the `dangerous` flag. The catalog also identifies two interactive, 31 streaming, and three withheld entries. Its schema version is 2.1.0 and it names CLI version 0.6.0. Source comments describe the catalog as generated from the shared command surface, and a test checks that relationship, but that test was not run for this assessment.

Previously supplied summaries cited ranges of approximately 188–191 commands and 152–155 MCP tools. The pinned catalog resolves the counts for this revision, but the earlier figures do not identify their exact source revisions or retrieval dates; their provenance remains unresolved and they should not be silently treated as counts for v0.6.0.

## 3. Four operating layers

Account observation and financial execution have different consequences and should not be grouped into one layer.

| Layer | Observed/reported capability | A11 architectural relevance |
|---|---|---|
| Public market observation | Market commands and market-data streams are documented as available without account credentials. Streaming entries are distinct from callable MCP tools. | Public information access can be separated from account state and credentials. Freshness, gaps, and upstream revisions still require evaluation. |
| Authenticated account observation | Account and portfolio reads use authenticated account access; the repository describes read-only OAuth permissions. | Read permission is not transaction permission, ownership evidence, or institutional authority. |
| Simulation and research | Spot and futures paper functions, workspaces, sessions, market tapes, lab comparisons, and replay are represented in code and documentation. Paper trading uses live market observations but simulated fills and balances. | Simulated results are a research artifact, not proof of executable performance or profitability. |
| Live financial execution | Orders and other state-changing operations can reach the real account. The same command vocabulary can be mode-routed, and an unset workspace addresses the real account. | Consequential operations require a separate and explicit authorization boundary; prompts and labels alone are not institutional authority. |

This separation is consistent with the proposed A11 distinctions: **Capability != Authority; Output != Evidence; Evidence != Determination; Determination != Execution.**

## 4. Workspace routing and promotion boundary

The application resolves a command's ledger using the explicit workspace setting or `KRAKEN_WORKSPACE`. Source comments and the shared ledger guard show mode-aware behavior: real-account writes are refused when aimed at a named workspace, and simulated spot verbs are refused against a live allocation ledger. An unset workspace routes to the real account for commands that operate on the default account. This is therefore a mode-routing and command-classification boundary, not a guarantee that every command is harmless when a workspace is absent or misconfigured.

A named **live** workspace is not an exchange subaccount. It is an allocation ledger over the same real account; the repository explicitly says that the venue does not enforce the allocation and that other access to the account can spend the same funds. A11 should not treat a workspace label, environment variable, local allocation, or output marker as independent custody or isolation.

Source inspection clarifies `kraken workspace promote`: it promotes a qualified **paper workspace into a live allocation** of the real account. The implementation evaluates a checklist (including a sealed experiment, at least two passing sessions, a passing session on live market data, disclosure of manual trades, no active session, and no open paper orders); checks account backing; asks for confirmation; rechecks backing; writes a journal era marker; and changes the workspace mode to live. This is not simply a replay of paper orders as real orders. It is, however, an explicit transition after which the same mode-routed trading verbs place real orders. The account-level allocation remains locally tracked and is not enforced by Kraken.

The source contains these checks and warnings; their runtime behavior under conflicting settings, malformed workspaces, process interruption, and all entry points was not independently exercised here.

## 5. Structured output, errors, and evidence provenance

The CLI has a JSON output renderer and returns nonzero process status on command errors. The published error contract describes categorized envelopes, retry guidance, and `verify_first` for writes whose outcome may be uncertain. Source code also models partial cancel outcomes rather than treating a partially completed cancel sweep as success. These are useful failure-reporting patterns, but they do not prove every failure mode is surfaced correctly in every runtime path.

The market recorder stores declared market channels (ticker, trade, book, and OHLC), not a complete account or execution record. Capture metadata includes source, symbols, channels, start time, CLI version, and schema version. Finalized capture summaries include end time, dropped-event count, unparsed-frame count, and reconnect count; an unfinalized capture is represented as having unknown completeness. Session metadata separately includes the CLI version, recording references, strategy/parameters where supplied, session window, and replay-source metadata. Replay-source metadata can include a SHA-256 hash of the source tape.

This supports a partial provenance and replay trail. It does not by itself establish complete capture, faithful reconstruction of all external state, authenticity of market data, or independent reproducibility of an analytical conclusion. A recording feature is not proof that any given session can be faithfully reproduced.

For A11, records derived from external information should preserve the source and retrieval identity, instrument and metric definitions, units/currency, observation and retrieval times, raw input or immutable reference, transformations and parameters, software/schema versions, errors and warnings, integrity digests, and an explicit verification status. JSON and hashes support handling and integrity checks; neither alone proves that a source is authentic or complete.

## 6. MCP capability and permission observations

The catalog's 155 callable entries are not all exposed by every MCP server instance: service selection filters the surface. The source declares a default service set, a separate `--allow-dangerous` option, and an `--allow-local-files` option disabled by default. Local-source tests and snapshots pin intended schemas and danger classification, but were not executed as part of this read-only review.

The MCP source re-evaluates the active mode at call time and checks again after queuing, including a refusal if a paper-safe call would become live while waiting. The guarded configuration uses MCP elicitation where a client can reach an operator. The source also has explicit fallback semantics when no operator can be reached: an `acknowledged` argument can satisfy that fallback, and `--allow-dangerous` removes per-call acknowledgment. Consequently, the described approval mechanism is conditional on configuration and client behavior; it is not proof of independent human authorization in every deployment. The CLI's own live-order path is documented as not prompting by default.

The repository's command-level `dangerous` marker and MCP gate are useful classifications and controls to examine, not proof that every host, client, or invocation path is protected. A11 should distinguish at least:

- **P0:** public market observations.
- **P1:** analysis of retrieved records.
- **P2:** simulations and non-executory proposals.
- **P3:** consequential account or financial actions, requiring separately established human authority and execution permission.

These are proposed A11 analytical classes, not classifications adopted by Kraken CLI.

## 7. Security and software supply-chain observations

The repository documents a shell installer fetched from GitHub and piped to a shell, and separately documents Minisign signatures for release artifacts and the installer. The release workflow includes pinned GitHub Action revisions, build-provenance attestations, and Minisign signing steps. These are documented/source-visible mechanisms, not verification that a particular release's signature is valid, that the published public key has independently established provenance, or that a specific artifact matches the reviewed source.

The workspace has a `Cargo.lock` and dependency manifests. This note did not audit the dependency graph, build scripts, update behavior, installer contents, complete outbound network destinations, or binary/source correspondence. No artifact was downloaded or executed.

## 8. Authentication and credential boundaries

The repository describes browser OAuth with PKCE and a maximum key lifetime of 90 days, including a read-only option. Source includes private credential-file writing with owner-only permissions on Unix and tests asserting `0600`; source also models credential secrets with redaction/zeroization helpers. These observations describe implementation intent and selected code paths, not a complete credential-security assessment or proof of remote key revocation behavior.

Authentication establishes which credential is presented. It does not establish account ownership, institutional decision authority, permission for a specific action, or valid attestation. Credential replacement, deletion, recovery, remote revocation, and failure behavior remain outside the findings established here.

## 9. Data flows and external disclosure

The feedback command accepts user-supplied text and uploads it to a Kraken feedback service over HTTPS, along with product/client metadata. The MCP default service configuration includes feedback, so an agent can have that tool unless the service is excluded. Source limits the body size and treats upload failure as a command failure. This is a material external-disclosure path even though it does not place trades.

Do not pass internal A11 records, account identifiers, donor or client information, credentials, or proprietary research to this tool without a separate, authorized disclosure decision. This inspection identified the feedback path but did not exhaustively inventory telemetry, update checks, API hosts, redirects, proxies, or every other network destination.

## 10. Testability, failure handling, and reproducibility

The repository contains unit and integration tests, MCP surface snapshots, catalog consistency checks, error contracts, and recording/replay cases. Source comments and types show explicit handling for some ambiguous writes (`verify_first`), partial cancels, interrupted/unfinalized captures, damaged recordings, event drops, schema parse drops, and reconnects. These are positive design signals to evaluate, not independently run test results.

No tests, builds, CLI commands, replay sessions, network calls, or signature checks were run for this note. Therefore, behavior is **source-inspected**, not runtime-verified. Open failure cases include whether all timeouts, partial responses, duplicate requests, stale feeds, interrupted writes, and recovery/retry paths preserve their uncertainty without success-shaped fallbacks.

## 11. Preliminary A11 relevance

The strongest case-study lesson is: **an integrated interface does not require an integrated authority model.** A shared command tree and multiple front ends can improve consistency, but they also make the execution boundary, environment routing, and per-call authorization semantics critical design questions.

Potential conceptual connections to FIA-R01–R06 include account/environment identity (R01), record provenance and replay metadata (R02), comparison of venue records with local ledgers (R03), separation of authentication from decision authority (R04), preservation of failures and corrections (R05), and independent reproduction/reconciliation (R06). These are research mappings only. They neither establish control satisfaction nor close existing coverage gaps. No FIA conformance determination was performed.

## 12. Provisional verification register

| ID | Verification question | Status from this review |
|---|---|---|
| KRX-E01 | Which repository commit and release are examined? | **PINNED:** v0.6.0 / `981418e32c40f523628d0f359af729194fe936c7`; binary correspondence not checked. |
| KRX-E02 | What is the Cargo workspace and binary structure? | **SOURCE-INSPECTED:** workspace members, shared app, and three binary targets identified. |
| KRX-E03 | What are the command and MCP-tool counts? | **CATALOG-VERIFIED FOR PINNED SOURCE:** 191 / 15 groups / 155 callable tools / 46 dangerous flags; catalog generator test not run. |
| KRX-E04 | What does workspace promotion modify? | **SOURCE-INSPECTED:** paper workspace becomes a live allocation; journal and mode manifest change after checks and confirmation. Runtime behavior not exercised. |
| KRX-E05 | Are paper and live operations technically isolated? | **PARTIALLY SOURCE-INSPECTED:** mode-aware command guards exist; named live workspaces share the real account and local allocation is not venue-enforced. No runtime/misconfiguration testing. |
| KRX-E06 | What provenance fields are emitted? | **PARTIALLY SOURCE-INSPECTED:** market capture/session metadata and integrity fields identified; no exhaustive output-schema/runtime validation. |
| KRX-E07 | How are failed and partial operations represented? | **PARTIALLY SOURCE-INSPECTED:** error envelopes, nonzero CLI status, uncertain-write flags, partial cancellation, and incomplete captures are represented; completeness unverified. |
| KRX-E08 | What external data transfers occur? | **PARTIALLY SOURCE-INSPECTED:** feedback upload identified; full egress and telemetry inventory not performed. |
| KRX-E09 | What prevents unauthorized MCP execution? | **PARTIALLY SOURCE-INSPECTED:** service filtering and mode-aware acknowledgment gates exist, with bypass/fallback configuration; deployment/client authorization not established. |
| KRX-E10 | Can recorded sessions be independently reproduced? | **OPEN:** replay metadata and hashes exist; an independent end-to-end reconstruction was not performed. |

## 13. Source references

All source references below are pinned to commit `981418e32c40f523628d0f359af729194fe936c7`:

- [`Cargo.toml`](https://github.com/krakenfx/kraken-cli/blob/981418e32c40f523628d0f359af729194fe936c7/Cargo.toml) and [`crates/kraken-cli/Cargo.toml`](https://github.com/krakenfx/kraken-cli/blob/981418e32c40f523628d0f359af729194fe936c7/crates/kraken-cli/Cargo.toml) — workspace and binary targets.
- [`README.md`](https://github.com/krakenfx/kraken-cli/blob/981418e32c40f523628d0f359af729194fe936c7/README.md), [`agents/tool-catalog.json`](https://github.com/krakenfx/kraken-cli/blob/981418e32c40f523628d0f359af729194fe936c7/agents/tool-catalog.json), and [`agents/error-catalog.json`](https://github.com/krakenfx/kraken-cli/blob/981418e32c40f523628d0f359af729194fe936c7/agents/error-catalog.json) — documented capabilities and machine-readable contracts.
- [`crates/kraken-app/src/commands/workspace_guard.rs`](https://github.com/krakenfx/kraken-cli/blob/981418e32c40f523628d0f359af729194fe936c7/crates/kraken-app/src/commands/workspace_guard.rs), [`crates/kraken-app/src/commands/workspace.rs`](https://github.com/krakenfx/kraken-cli/blob/981418e32c40f523628d0f359af729194fe936c7/crates/kraken-app/src/commands/workspace.rs), and [`crates/kraken-workspace/src/app.rs`](https://github.com/krakenfx/kraken-cli/blob/981418e32c40f523628d0f359af729194fe936c7/crates/kraken-workspace/src/app.rs) — mode routing and promotion.
- [`crates/kraken-mcp/src/registry.rs`](https://github.com/krakenfx/kraken-cli/blob/981418e32c40f523628d0f359af729194fe936c7/crates/kraken-mcp/src/registry.rs) and [`crates/kraken-mcp/src/server.rs`](https://github.com/krakenfx/kraken-cli/blob/981418e32c40f523628d0f359af729194fe936c7/crates/kraken-mcp/src/server.rs) — service registration, gating, and audit records.
- [`crates/kraken-recording/src/frames/capture.rs`](https://github.com/krakenfx/kraken-cli/blob/981418e32c40f523628d0f359af729194fe936c7/crates/kraken-recording/src/frames/capture.rs) and [`crates/kraken-session/src/manifest.rs`](https://github.com/krakenfx/kraken-cli/blob/981418e32c40f523628d0f359af729194fe936c7/crates/kraken-session/src/manifest.rs) — capture and session provenance.
- [`crates/kraken-app/src/errors.rs`](https://github.com/krakenfx/kraken-cli/blob/981418e32c40f523628d0f359af729194fe936c7/crates/kraken-app/src/errors.rs), [`crates/kraken-app/src/commands/feedback.rs`](https://github.com/krakenfx/kraken-cli/blob/981418e32c40f523628d0f359af729194fe936c7/crates/kraken-app/src/commands/feedback.rs), [`guides/installation.md`](https://github.com/krakenfx/kraken-cli/blob/981418e32c40f523628d0f359af729194fe936c7/guides/installation.md), and [`.github/workflows/release.yml`](https://github.com/krakenfx/kraken-cli/blob/981418e32c40f523628d0f359af729194fe936c7/.github/workflows/release.yml) — errors, external feedback, and documented release controls.

## 14. Disposition and next research boundary

**KRX-TECH-001 remains a proposed, non-binding case-study note.** The pinned-source inspection narrows several questions but does not approve Kraken CLI, establish system-wide A11 controls, or authorize implementation. Security, MCP deployment, data-flow, runtime, financial-risk, jurisdictional, and independent-reproduction assessments remain open. No installation, authentication, trading, funding, FIA baseline change, or A11 implementation is authorized by this note.
