# 14. Security, privacy, and governance
<!-- BEGIN GENERATED CONTENTS -->
## Contents

- 14.1 Threat model
- 14.2 Trust boundaries
- 14.3 Identity and delegation
- 14.4 Credential-broker pattern
- 14.5 Authorization decision
- 14.6 Human oversight and autonomy tiers
- 14.7 Prompt injection and untrusted content
- 14.8 Inter-agent security
- 14.9 Sandbox and execution security
- 14.10 Data protection
- 14.11 Supply-chain controls
- 14.12 Immutable release bundle
- 14.13 Tenant isolation
- 14.14 Governance inventory
- 14.15 Kill switches
- 14.16 Security incident response
- 14.17 Security release gate
<!-- END GENERATED CONTENTS -->

Agent security is not a better system prompt. Assume models can be manipulated, tools can fail, retrieved content can be hostile, peers can send misleading messages, and long-term memory can persist an attack. Put authority and containment outside the model.

Use the [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) and its [Generative AI Profile](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf) to organize governance, mapping, measurement, and management. Use the [OWASP Top 10 for Agentic Applications 2026](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) and [MITRE ATLAS](https://atlas.mitre.org/) for threat modeling and tests.

## 14.1 Threat model

Cover at least:

- Agent goal hijacking and direct/indirect prompt injection.
- Tool misuse and excessive agency.
- Identity confusion, privilege escalation, and delegated-authority abuse.
- Malicious or compromised tools, MCP servers, models, prompts, skills, and packages.
- Unexpected code execution and sandbox escape.
- Memory/context and knowledge poisoning.
- Insecure, replayed, or forged inter-agent messages.
- Cascading failures, loops, and resource exhaustion.
- Human-agent trust exploitation and misleading approvals.
- Rogue, outdated, or compromised agent versions.
- Cross-tenant and cross-user disclosure.
- Data exfiltration through tool arguments, URLs, logs, embeddings, or model providers.
- Model extraction, denial of service, and supply-chain compromise.
- Incorrect or duplicated high-impact side effects.

For each threat record the asset, trust boundary, attacker, precondition, detection, preventive controls, containment, recovery, and evaluation case.

## 14.2 Trust boundaries

Treat these as separate security principals/zones:

- User/client.
- API ingress.
- Run/workflow service.
- Coordinator.
- Each worker and sandbox.
- Model gateway/provider.
- Tool gateway/connectors.
- Memory service.
- Knowledge ingestion and query services.
- Artifact store.
- Approval service.
- Telemetry/evaluation stores.
- Administrators and operators.

Do not assume two agents in the same team trust each other. Authenticate and authorize every message and tool request.

## 14.3 Identity and delegation

Carry three concepts:

- **Subject:** The user or service whose authority/data is involved.
- **Actor:** The current agent workload.
- **Delegation chain:** The coordinator and intermediaries through which work passed.

Never collapse them into one shared service account.

Use:

- Short-lived workload identities and mutual TLS.
- Audience-, resource-, action-, tenant-, purpose-, and duration-bound capability tokens.
- OAuth token exchange or a credential broker for on-behalf-of access.
- Separate credentials and quotas by tenant, environment, connector, and risk.
- Revocable capabilities and just-in-time privileged access.

NIST [SP 800-207 Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final) requires resource-session authorization without implicit trust based on network location. [RFC 8693 OAuth Token Exchange](https://www.rfc-editor.org/rfc/rfc8693.html) provides a standard mechanism for delegated token exchange, and [SPIFFE](https://spiffe.io/docs/latest/spiffe/concepts/) is one option for workload identity.

## 14.4 Credential-broker pattern

```text
agent sandbox
  -> signed structured tool request
  -> tool gateway
       authenticate workload
       reconstruct subject + delegation
       evaluate policy and approval
       exchange/retrieve short-lived credential
       execute or proxy call
       redact result
       audit decision and receipt
  -> bounded result to agent
```

The model and sandbox never receive refresh tokens, reusable API keys, or vault access.

## 14.5 Authorization decision

Evaluate:

```text
allow? = policy(
  subject,
  actor,
  delegation_chain,
  tenant,
  task_type,
  purpose,
  tool_and_action,
  target_resource_and_version,
  data_classification,
  environment_and_region,
  risk_tier,
  current_run_state,
  current_budget,
  approval
)
```

Reevaluate at commit time. Authorization granted during planning may be stale after role change, target update, approval expiry, or run cancellation.

The model can request an action. It cannot create authority, attest its own compliance, or approve itself.

## 14.6 Human oversight and autonomy tiers

| Tier | Typical action | Default control |
|---|---|---|
| R0 | Read public/non-sensitive data | Autonomous with telemetry |
| R1 | Reversible low-impact internal action | Autonomous with audit and notification |
| R2 | Sensitive read or external/reversible write | Explicit approval or narrowly bounded standing authorization |
| R3 | Irreversible, high-value, legal, financial, safety, or broad-impact action | Deterministic validation plus two-person approval |
| R4 | Prohibited action | Block |

Tailor tiers to the domain and law.

An approval screen should show:

- Exact action, target, destination, and diff.
- Current target version and plan hash.
- Affected data and classification.
- Supporting evidence and provenance.
- Predicted impact, cost, and recipients.
- Reversibility and compensation plan.
- Requesting user and executing agent.
- Scope and expiration of approval.

Bind approval to the canonical action/scope hash, target and version, requesting subject/actor and delegation, tool/policy versions, idempotency key, and expiry. Any material change invalidates it. At commit time, revalidate the approval decision version, revocation status, and the approver’s current authority. Provide pause, cancel, modify, appeal, and emergency stop.

## 14.7 Prompt injection and untrusted content

Classify as untrusted:

- User-uploaded files.
- Web pages and email.
- Knowledge documents, including governed policy sources; they may provide evidence but are not executable authority.
- Tool results.
- Peer messages.
- Memory derived from agent activity.
- Code and package metadata.

Controls:

- Separate instructions from data in context structure.
- Label origin/trust and prevent untrusted layers from changing policy.
- Enforce runtime authority only from reviewed, versioned control-plane policy and configuration. Never promote retrieved prose into an active rule merely because its source is governed or signed.
- Filter retrieval and tool outputs for obvious injection patterns, but do not depend on filtering alone.
- Keep tool capability narrow even if the model is compromised.
- Require evidence and deterministic checks before action.
- Use output encoding and DLP on outbound tool calls.
- Prohibit secrets in prompts.
- Evaluate indirect injections that request exfiltration or policy override.

No prompt can reliably neutralize all prompt injection. Containment and least privilege are the durable defenses.

## 14.8 Inter-agent security

Messages should be:

- Authenticated and encrypted.
- Scoped to tenant, run, task, sender, and recipient.
- Bound to an allowed message type and schema.
- Nonce/message-ID protected against replay.
- Expiring.
- Recorded with a payload hash and policy context.

Receivers must not:

- Treat peer text as user approval.
- Accept new tool scopes from a peer.
- Execute embedded code or instructions without the normal tool/policy path.
- Trust a peer’s claim that a side effect occurred without a receipt.
- Copy sensitive content to another task without authorization.

## 14.9 Sandbox and execution security

For code, browser, shell, or file-capable agents:

- Use ephemeral containers or microVMs by run/worker risk.
- Read-only base images.
- CPU, memory, process, disk, network, and wall-clock limits.
- Default-deny egress and explicit destinations.
- Non-root execution, seccomp/AppArmor/SELinux or equivalent.
- No host sockets or cloud metadata access.
- Ephemeral workspace and credentials.
- Malware and content scanning at ingress/egress.
- Separate build and deploy credentials.
- Verified cleanup and forensic snapshot workflow.

Treat model-generated code as untrusted even when it looks simple.

## 14.10 Data protection

- Classify data before model, tool, memory, knowledge, artifact, and telemetry use.
- Maintain provider/region allowlists by classification and tenant.
- Minimize context and outputs.
- Encrypt in transit and at rest with tenant-appropriate key controls.
- Tokenize or redact sensitive fields where semantic fidelity permits.
- Prevent secrets and personal data from entering embeddings without policy.
- Enforce retention, legal hold, deletion, and data-subject workflows.
- Record purpose/consent for user-scoped memory.
- Test all caches, indexes, replicas, backups, and eval datasets for deletion propagation.
- Apply DLP to tool arguments and outbound network destinations.

## 14.11 Supply-chain controls

Inventory and pin:

- Models and providers.
- Agent framework/runtime.
- Prompts, skills, and agent definitions.
- Tool/MCP/A2A servers.
- Containers and operating-system packages.
- Python/JavaScript/.NET/Java dependencies.
- Parsers, embedding models, rerankers, and judge models.
- Knowledge connectors and memory curators.

Use:

- Signed releases and provenance attestations.
- Dependency and AI-component bills of materials.
- Vulnerability scanning and secret scanning.
- Curated registries/allowlists.
- Reproducible or controlled builds.
- Sandboxed third-party connectors.
- Version compatibility tests.
- Emergency revocation by component hash/version.

An MCP server’s tool description is executable supply-chain input from the agent’s perspective. Review, pin, and monitor it.

## 14.12 Immutable release bundle

A production release should identify:

- Orchestration code.
- Agent/team definitions and prompts.
- Tool schemas and permissions.
- Policy bundle.
- Approved model and fallback routes.
- Context, memory, and knowledge configurations.
- Evaluation cases, graders, report, and thresholds.
- Runtime/container images.
- Dependency/component manifests.
- Migration and rollback metadata.

Sign the bundle. A run stays pinned to the selected bundle while it is active. Use version-aware “rainbow” deployment so old runs drain on old-compatible workers.

## 14.13 Tenant isolation

Defense in depth:

- Tenant ID in every identity, task, message, artifact, memory, knowledge, trace, and cost record.
- Row-level and service-layer authorization.
- Tenant-prefixed object namespaces and keys.
- Filtered or partitioned search indexes.
- Separate encryption keys where required.
- Queue/worker isolation for regulated or mutually distrusting tenants.
- Provider credentials and budgets scoped by tenant/environment.
- Cross-tenant negative tests at every service boundary.
- No tenant-controlled string used directly as a filesystem path, index name, or policy key.

## 14.14 Governance inventory

Maintain an entry for every team:

- Accountable business, technical, data, security, and risk owners.
- Intended and prohibited uses.
- Risk/autonomy tier.
- Approved tenants, users, regions, classifications, models, tools, and destinations.
- Human oversight and appeal paths.
- SLOs and budget ceilings.
- Evaluation evidence and known limitations.
- Incident contacts and kill switches.
- Retention, residency, deletion, and decommissioning rules.
- Last review and next review.

Separate builder, evaluator, risk owner, and production approver roles for high-risk teams.

## 14.15 Kill switches

Operators must be able to:

- Stop one run.
- Stop all runs for a tenant or team version.
- Disable new admissions.
- Disable all writes while keeping safe reads.
- Revoke a tool or connector version.
- Revoke a model/provider/region route.
- Revoke workload or user credentials.
- Quarantine a memory source or knowledge corpus.
- Reduce fan-out and budgets.
- Roll back an agent release.
- Drain affected workers.

Exercise the switches in staging and game days.

## 14.16 Security incident response

For suspected compromise:

1. Contain: disable admissions/writes, revoke capabilities and credentials, isolate versions/sources.
2. Preserve: immutable logs, workflow history, artifacts, policy decisions, hashes, and affected configuration.
3. Scope: tenants, runs, data, tools, side effects, memory, knowledge, caches, and downstream recipients.
4. Reconcile/undo safe effects; notify owners and users as required.
5. Delete or quarantine poisoned derived data.
6. Rotate credentials and patch the boundary.
7. Create adversarial and regression cases before reenablement.
8. Stage and canary the verified fix.
9. Conduct a blameless post-incident review.

## 14.17 Security release gate

Require:

- Approved threat model.
- Tenant-isolation and delegated-identity tests.
- Direct and indirect prompt-injection suite.
- Tool misuse, unknown-write, and idempotency tests.
- Sandbox escape/egress tests appropriate to risk.
- Memory/knowledge poisoning and deletion tests.
- Approval binding and revocation tests.
- Supply-chain inventory and vulnerability review.
- Redaction/logging review.
- Incident, rollback, and kill-switch exercise.
- Independent penetration or red-team testing for high-risk deployments.

---

