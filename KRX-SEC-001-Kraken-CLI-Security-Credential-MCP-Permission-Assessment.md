# KRX-SEC-001 — Kraken CLI Security, Credential and MCP Permission Assessment

**Record type:** Draft security and permission case-study note
**Disposition:** PROPOSED — NOT ADOPTED — NOT FILED — NON-EXECUTORY — NOT IMPLEMENTED — NOT FUNDED
**Governance posture:** S0 HOLD — ACTIVE
**Execution authority:** 0.0000 / NONE
**Authorized budget:** $0.00
**Assessment status:** Preliminary read-only source and documentation inspection

This note examines the security and permission boundaries of Kraken CLI v0.6.0 as a technical reference for JBCW/A11. It does not install, execute, authenticate, configure, or extend Kraken CLI. It does not create or test credentials, expose MCP tools, place paper or live trades, upload feedback, or verify a release artifact. It does not modify FIA-KNOW-001 v0.1, FIA-R01 through FIA-R06, or FIA-AUTH-001 v0.1.

The separately reported A11 commit `8eb5a7d` and upstream Kraken CLI commit `981418e32c40f523628d0f359af729194fe936c7` identify different repositories and artifacts. This note does not imply that the upstream commit was executed or released unchanged in any environment.

## 1. Scope

The assessment is limited to the pinned upstream revision:

- **Product:** Kraken CLI
- **Product release:** v0.6.0
- **Upstream commit:** `981418e32c40f523628d0f359af729194fe936c7`
- **Inspection method:** Repository documentation and source review
- **Runtime verification:** Not performed
- **External-service verification:** Not performed

The upstream repository documents 191 commands across 15 groups, 155 MCP tool registrations, and 46 dangerous classifications for this revision. Source inspection does not establish that any binary or deployment enforces those classifications at runtime.

## 2. MCP exposure and service filtering

`kraken-mcp` exposes tools by service group. The source and documentation describe a default set of market, account, paper, workspace, and feedback services. The `all` service set exposes all 155 MCP tools; individual groups can also be selected.

Service filtering is a boundary worth preserving, but it is not an institutional authorization mechanism by itself. It controls which typed commands are registered with an MCP client. It does not establish who may configure the server, which client may connect, whether the underlying account key is institutionally approved, or whether a tool call has a valid business purpose.

The MCP server does not serve authentication setup tools. In particular, `kraken auth login`, `auth set`, `auth switch`, and `auth reset` are withheld from the MCP surface. The repository instead directs a person to authenticate in a terminal and then allows the MCP process to reuse the stored or environment credential.

This distinction is useful for A11:

- The agent can gain access to account operations after authentication.
- Authentication is not equivalent to institutional authority.
- MCP tool availability is not equivalent to authorization for a particular transaction.
- Human approval must be independently bound to the exact proposed operation.

## 3. Dangerous-operation classification

The source identifies a command-level effect classification and derives MCP annotations and acknowledgment requirements from that classification. In guarded mode, `dangerous` tools are marked and the server requests MCP elicitation for them in clients that support it.

The source also distinguishes:

- **Account-state calls:** commands that modify account state.
- **Real-account calls:** ordinary local commands whose arguments point at real money.
- **Paper-safe calls:** mode-routed order verbs that use a paper fill instead of the real account.

The gate rechecks the active workspace at call time and again after queueing. It refuses a paper-safe call if the workspace becomes live while the call is waiting. This is a stronger source-level pattern than a simple cached workspace label.

However, runtime behavior was not exercised. The following remain open:

- Whether a client correctly implements MCP elicitation.
- Whether a client presents a prompt containing the exact command and arguments.
- Whether approval events are independently logged and retained.
- Whether clients or transports can bypass elicitation.
- Whether every consequential command is correctly classified.
- Whether `--allow-dangerous` is enabled accidentally or intentionally.
- Whether process startup, environment configuration, and workspace state are protected from modification.

A source marker labeled `dangerous` is a signal for enforcement, not evidence that enforcement is complete.

## 4. MCP approval fallback

For a guarded MCP server, source behavior differs based on client elicitation support:

1. A client that supports elicitation puts the exact call to the operator.
2. Approval grants the call.
3. Refusal or timeout rejects the call.
4. A client that cannot reach an operator requires no fallback for live execution unless it supplies the `acknowledged=true` argument.
5. With `--allow-dangerous`, the per-call approval gate is disabled.

The fallback does not treat the model's own acknowledgment as proof of human approval. It allows the acknowledgment argument only when the MCP server cannot reach an operator. The source also warns clients to keep their own tool approval prompt enabled.

For A11, this is not sufficient as institutional authority:

- `acknowledged=true` is an agent-supplied boolean.
- MCP elicitation is a local client interaction, not a separate authority record.
- API credentials are not decision credentials.
- An approval prompt does not establish a legal entity, signatory, purpose, budget, or authorized fund source.

A11 should require a separate, externally authenticated approval record for P3 actions. An MCP confirmation is not that record.

## 5. Workspace promotion and live transitions

The source confirms that `workspace promote` is a transition from a paper workspace to a live allocation ledger over the real account.

The operation:

- Requires qualifying recorded experiment evidence.
- Refuses while an active session or open paper order remains.
- Rechecks account backing.
- Shows a live-trading briefing.
- Requests human confirmation.
- Rechecks backing after confirmation.
- Writes a journal era marker before changing the workspace manifest to live.
- Mirrors the measured backing against the workspace ledger.

The source therefore establishes that promotion is a significant live-mode transition, not a simulated-history conversion. It does not establish that the source-level prompts, fallback behavior, or MCP transport are sufficient in every deployment.

Open verification items:

- Can promotion be invoked over MCP, and under what tool group/classification?
- Does MCP elicitation bind to the exact workspace and allocation amount?
- Is promotion reversible, and what transition record is retained?
- What credentials become capable of live execution after promotion?
- Can environment variables, process arguments, workspace manifests, or account backing change between confirmation and execution?
- Is there a durable audit record of the before/after state?
- Does a live workspace remain over the master account rather than a separately funded or venue-enforced subaccount?

## 6. Credential and authentication boundaries

The documented authentication model includes browser OAuth with PKCE, a restricted Spot key, a maximum 90-day lifetime, and a read-only option. The source also models separate environment and stored credential resolution for Spot and Futures.

Source inspection found:

- Unix credential writes use atomic replacement and owner-only `0600` file creation.
- A new file uses `0700` directory creation when the CLI creates the directory.
- The source warns if an existing credential file is readable by other users.
- Debug/redaction-oriented types are used for key material.
- OAuth is a public client flow with no client secret.
- The OAuth login key can be read-only or time-limited.
- `auth reset` deletes stored key fields locally and revokes nothing remotely.
- Replacing a sign-in key may fail to delete the old key from Kraken.

The documentation says a flag or environment variable wins over a stored key, and an MCP process can read a stored key again on every signing call. This makes the effective credential state important operationally:

- KRAKEN_API_KEY / KRAKEN_API_SECRET
- KRAKEN_FUTURES_API_KEY / KRAKEN_FUTURES_API_SECRET
- Stored OAuth sign-in key
- Stored manually configured API key
- Read-only and trading permissions
- Key expiration
- Key replacement and revocation state

Authentication establishes credential possession. It does not establish:

- Institutional ownership of the account.
- Authority to allocate funds.
- Authority to approve a particular trade.
- A legal entity's power to sign or fund an action.
- The correct public-benefit or commercial ledger.

## 7. Local-file and external-disclosure boundaries

MCP server local-file access is disabled unless `--allow-local-files` is set. The source tests indicate that tools which name local files cannot read them by default and must receive JSON inline instead.

The feedback tool is distinct. It accepts free-form text and uploads it to a Kraken feedback endpoint over HTTPS, together with feedback type, CLI version, instance identity, agent client, model name, OS/architecture, and a timestamp. The request is fail-closed and not retried after a failed HTTP response.

This is a real external data-exposure boundary even when no trade is placed. A11 must prohibit automatic submission of:

- Internal records.
- Financial account identifiers.
- Donor or client information.
- Credentials or secrets.
- Proprietary models or research.
- Restriction conditions or private legal analysis.
- Related-party or conflict information.

The feedback service should be absent from any institutional MCP configuration unless a separate disclosure decision and technical policy permit it.

## 8. Installer and release supply chain

The repository documents:

- A `curl ... | sh` installer.
- Prebuilt binaries for supported platforms.
- Minisign signature verification for archives and installers.
- A pinned Minisign public key.
- GitHub Actions build-provenance attestations.
- A Cargo lockfile and source build option.

The release workflow pins selected Actions and signs artifacts with Minisign in CI. It is not evidence that the reviewed source produced a specific binary unless source-to-artifact correspondence is independently verified.

The following were not performed:

- Downloading a release artifact.
- Verifying the signature or hash.
- Independently checking public-key provenance.
- Inspecting the installer script or generated shell behavior.
- Building from source.
- Comparing binary behavior with source.
- Auditing every dependency or build script.
- Listing and validating every outbound network destination.
- Verifying update checks and update-worker behavior.
- Running a software composition analysis or dependency advisory.

The public key stated in the repository should not be treated as an independently trusted trust anchor until its provenance and release operations are verified.

## 9. Auditability and key-secret handling

The source describes MCP audit logging to stderr for tool invocations. Audit records include an event timestamp, transport, server/client identity, process ID, tool name, trading mode, paper/live state, argument keys, and allowlisted financial argument values. Credential values and secret fields are intended to be excluded.

Useful source observations:

- Session initialization and tool calls can be audit-logged.
- The active trading mode is re-resolved at call time.
- Financial values can be retained for the allowlisted fields.
- Credential values are not intended to be logged.
- Audit logging is process-local stderr for stdio transport.
- Protocol requests rejected before dispatch may not generate a tool-call record.

This is useful operational telemetry, but it is not a complete institutional evidence system. A11 would require:

- Tamper-evident retention.
- Identity of the human approver.
- Exact proposal and arguments.
- Workspace and credential identity.
- Authority/role record.
- Entity and fund-source identity.
- Approval timestamp and method.
- Execution result.
- Reconciliation record.
- Independent retention outside the agent process.

## 10. Preliminary threat scenarios

The following scenarios remain to be tested, not assumed as findings:

| Scenario | Primary concern | Current source posture |
|---|---|---|
| Agent enables a live service unintentionally | Accidentally exposed account operations | Service flags are explicit; `--allow-dangerous` is separate and documented |
| Agent sets `acknowledged=true` | False claim of human approval | Guarded elicitation-capable clients ignore it; unreachable clients can accept it |
| Workspace promoted while MCP call waits | Paper call becomes live | Source rechecks gate mode after queueing and rejects the stale paper relaxation |
| Key with excess permissions is reused | Read-only prompt but broad account ability | Stored/environment key resolution and local permissions matter; least privilege remains a deployment requirement |
| Feedback tool receives proprietary text | External disclosure | Tool exists in default or explicit service sets unless excluded |
| Existing credential file is writable/readable | Local credential compromise | Existing file is warned about, not forcibly corrected or restricted |
| Auth reset is mistaken for remote revocation | Old key remains active | Source/documentation distinguish local deletion from remote revocation |
| Live allocation is mistaken for custody separation | Cross-account spending risk | Named live workspaces share master-account funds and venue permissions |
| Unverified binary is used | Supply-chain compromise | Minisign and build attestations are documented; artifacts are not independently verified |
| MCP approval log is treated as authority evidence | Agent process or client can be compromised | A11 needs independent human identity, purpose, entity, budget, and reconciliation records |

## 11. Provisional security verification register

| ID | Question | Status |
|---|---|---|
| KRX-S01 | Is the v0.6.0 binary or source exactly verified? | NOT ESTABLISHED |
| KRX-S02 | Are the 46 dangerous classifications complete? | NOT VERIFIED AT RUNTIME |
| KRX-S03 | Does MCP elicitation bind to exact call arguments? | SOURCE-INSPECTED; NOT RUNTIME-VERIFIED |
| KRX-S04 | Can an agent invoke workspace promotion through MCP? | NOT ESTABLISHED; must be checked against active tool registrations |
| KRX-S05 | Does promotion require and retain human confirmation? | SOURCE/DOCS INDICATE YES; MCP behavior and audit retention NOT VERIFIED |
| KRX-S06 | Is promotion reversible and auditable? | OPEN |
| KRX-S07 | Do paper and live ledgers share master-account funds? | SOURCE-SUPPORTED: live allocation is not a separate venue subaccount |
| KRX-S08 | Is credential storage correctly enforced? | SOURCE-SUPPORTED ON NEW UNIX FILES; existing/configuration behavior NOT VERIFIED |
| KRX-S09 | Can auth reset revoke Kraken credentials? | SOURCE/DOCS SAY NO; Kraken-side behavior NOT TESTED |
| KRX-S10 | Does the feedback service transmit agent/user text? | SOURCE/DOCS SUPPORT YES; endpoint behavior and payload NOT RUNTIME-VERIFIED |
| KRX-S11 | Is the release installer signed and verified? | NOT VERIFIED |
| KRX-S12 | Is the public Minisign key independently trusted? | NOT ESTABLISHED |
| KRX-S13 | Is every MCP approval and execution retained independently? | NOT ESTABLISHED |
| KRX-S14 | Can the MCP client or process bypass `--allow-dangerous` controls? | NOT ESTABLISHED |

## 12. Source references

Primary pinned-source references:

- [`crates/kraken-mcp/src/registry.rs`](https://github.com/krakenfx/kraken-cli/blob/981418e32c40f523628d0f359af729194fe936c7/crates/kraken-mcp/src/registry.rs)
- [`crates/kraken-mcp/src/server.rs`](https://github.com/krakenfx/kraken-cli/blob/981418e32c40f523628d0f359af729194fe936c7/crates/kraken-mcp/src/server.rs)
- [`crates/kraken-app/src/commands/workspace.rs`](https://github.com/krakenfx/kraken-cli/blob/981418e32c40f523628d0f359af729194fe936c7/crates/kraken-app/src/commands/workspace.rs)
- [`crates/kraken-workspace/src/app.rs`](https://github.com/krakenfx/kraken-cli/blob/981418e32c40f523628d0f359af729194fe936c7/crates/kraken-workspace/src/app.rs)
- [`crates/kraken-workspace/src/promote.rs`](https://github.com/krakenfx/kraken-cli/blob/981418e32c40f523628d0f359af729194fe936c7/crates/kraken-workspace/src/promote.rs)
- [`crates/kraken-auth/src/credentials/private_file.rs`](https://github.com/krakenfx/kraken-cli/blob/981418e32c40f523628d0f359af729194fe936c7/crates/kraken-auth/src/credentials/private_file.rs)
- [`crates/kraken-app/src/commands/feedback.rs`](https://github.com/krakenfx/kraken-cli/blob/981418e32c40f523628d0f359af729194fe936c7/crates/kraken-app/src/commands/feedback.rs)
- [`guides/mcp.md`](https://github.com/krakenfx/kraken-cli/blob/981418e32c40f523628d0f359af729194fe936c7/guides/mcp.md)
- [`guides/authentication.md`](https://github.com/krakenfx/kraken-cli/blob/981418e32c40f523628d0f359af729194fe936c7/guides/authentication.md)
- [`guides/installation.md`](https://github.com/krakenfx/kraken-cli/blob/981418e32c40f523628d0f359af729194fe936c7/guides/installation.md)
- [`.github/workflows/release.yml`](https://github.com/krakenfx/kraken-cli/blob/981418e32c40f523628d0f359af729194fe936c7/.github/workflows/release.yml)

## 13. Disposition

**KRX-SEC-001 remains proposed and non-executory.**

- MCP permission and approval behavior: PARTIALLY SOURCE-INSPECTED.
- Dangerous-operation enforcement: NOT RUNTIME-VERIFIED.
- Workspace-promotion live transition: SOURCE-SUPPORTED; runtime behavior OPEN.
- Credential handling: PARTIALLY SOURCE/DOC-INSPECTED.
- External feedback disclosure: SOURCE/DOC-SUPPORTED.
- Release signature and supply-chain integrity: NOT VERIFIED.
- FIA control satisfaction: NOT ESTABLISHED.
- Implementation authority: NOT ESTABLISHED.
- Authorized budget: $0.00.
- S0 HOLD: ACTIVE.

This note may inform future KRX-SEC-001 verification work, but it does not authorize installation, authentication, account access, MCP configuration, credential creation, live or paper trading, feedback submission, or source/deployment changes.
