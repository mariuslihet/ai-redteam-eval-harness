# Sentinel — Agentic Skills Supply-Chain Scanner

Offline inspection and a pre-install policy gate for local agent skills, plugin manifests, scripts, and ZIP/TAR bundles. All dashboard records come from actual scans persisted in SQLite. An empty database produces an empty dashboard. No remote model services, generated scan history, response substitutes, or CPU model inference are implemented.

Version 0.2 adds recursive archive inspection, dependency lock auditing and CycloneDX export, local import/entrypoint graphs, expiring/revocable approvals with a pre-load integrity gate, and SARIF export. See [capabilities and CLI usage](docs/capabilities-v0.2.md). The interface is monochrome and has no logo.

Version 0.3 adds interprocedural Python taint summaries, mandatory operator profiles, an audited upgrade regression gate, and portable evidence packages verified without SQLite or model inference. See [v0.3 capability commands and limits](docs/capabilities-v0.3.md).

Version 0.4 adds audited offline OSV advisory matching and detached Ed25519 bundle signatures with encrypted private keys and independently pinned public keys. See [advisory and signing commands](docs/capabilities-v0.4.md). Neither capability calls a remote API or changes the dashboard.

## Run on this workspace

```powershell
cd D:\PROIECTE\agentic-skills-scanner
.\run.ps1 scan C:\Users\drago\.codex\skills\terminal-ops
.\run.ps1 scan C:\Users\drago\.codex\skills\security-review --rules-only
.\run.ps1 serve --scan-root C:\Users\drago\.codex\skills --scan-root D:\PROIECTE\agentic-skills-scanner\data
```

Open http://127.0.0.1:8777. Model review is required by default; `--rules-only` is an explicit static inspection mode. A GPU error or timeout yields at least QUARANTINE. The launcher uses the existing adjacent Python installation; `.deps` contains project-local, pinned parser and hashing packages. For another installation, use Python 3.11+ and `pip install .`.

Local Qwen2.5-7B GGUF weights and the CUDA runtime are referenced by absolute paths in `models/local-gpu.json`, avoiding another multi-gigabyte copy. Every weight shard and runtime library is SHA-256 verified before loading. Replace that manifest with operator-verified local pins when moving the project. Pins establish integrity relative to local trust, not publisher identity.

## CLI workflows

```powershell
.\run.ps1 discover C:\Users\drago\.codex\skills
.\run.ps1 corpus C:\Users\drago\.codex\skills --rules-only
.\run.ps1 gate C:\path\to\skill --quarantine D:\quarantine
.\run.ps1 gate C:\path\to\skill --install-to D:\reviewed-skills
.\run.ps1 history
.\run.ps1 show SCAN_UUID
.\run.ps1 diff BEFORE_UUID AFTER_UUID
.\run.ps1 metrics
.\run.ps1 verify-audit
.\run.ps1 waive --digest EXACT_SHA256 --rule RULE_ID --expires 2027-01-01T00:00:00+00:00 --justification "Reviewed this exact version and documented the required access"
```

Exit codes: ALLOW `0`, QUARANTINE `2`, BLOCK `3`, execution/integrity error `4`. `--policy policy.example.yaml` configures severity decisions. Critical findings cannot be waived; inspection failures and unsafe paths always block. AI can only maintain or increase the static decision. Waivers require an already observed rule, exact digest, future timezone-aware expiry, and justification, and are bound into the audit chain.

The gate creates a digest-verified snapshot in a unique directory. It preserves the original for evidence. It never overwrites an existing installation. Quarantine is isolation of a copy, not deletion or automatic disabling of a previously installed source. The tool is a pre-install gate: runtimes must call it before loading, and must only load ALLOW snapshots. Archives stay archives; no member is extracted.

## Analysis and real evidence

- Streaming file SHA-256 for model/runtime verification; file SHA-256 and BLAKE3 over bounded bundle reads; canonical bundle digests bind filenames, types, sizes, digests, and inventory issues.
- Safe JSON/YAML/TOML and SKILL.md front matter parsing; declared vs observed capabilities, wildcard and unused permissions, purpose mismatch, package pins and lifecycle hooks.
- Python AST import aliases, execution/network calls, fixed-point assignment propagation, and imported function return-source summaries. JavaScript and Bash use actual tree-sitter syntax trees for calls and assignment-to-sink traces.
- Instruction hierarchy overrides, tool coercion, hidden comments/Unicode, secret-like literals, credential paths, global configuration mutation, encoded Base64/hex/gzip payloads, executable magic and nested archives.
- Local GPU semantic review with fresh generation, bounded context/output, process-killing inference deadline, model provenance, latency, token usage, and confirmed full CUDA layer offload.
- SQLite inventories/findings/permissions/reviews/reports; audit events serialized with an exclusive writer lock; report and waiver hashes verified against a chained JSONL projection.
- Local dashboard with filters, evidence locations, source traces, remediation, permission comparison, version differences, charts, scan jobs and GPU provenance. Assets and fonts are local. Requests are loopback-only; write requests require same origin plus an unpredictable token.

Inventory limits: 4 MiB per file, 64 MiB total, 4,000 files/members, three nested archive levels. Limits, syntax errors, missing metadata, unsupported encodings and unsafe paths block instead of producing a complete-inspection claim. Nested archives are inspected recursively in memory; binaries require review. Contents are never extracted to disk or executed. Symbolic links and Windows reparse points are never followed during inventory.

## Verification

```powershell
& ..\ai-agent-runtime-guard\.tools\python311\python.exe .\test.py -q --basetemp D:\PROIECTE\agentic-skills-scanner\.test-runs\manual
$env:SKILL_SCANNER_GPU='1'
& ..\ai-agent-runtime-guard\.tools\python311\python.exe .\test.py -q -m gpu --basetemp D:\PROIECTE\agentic-skills-scanner\.test-runs\manual-gpu
```

Tests inspect installed skills and their actual helper files; create real archives with those bytes; operate real SQLite, subprocesses, quarantine directories, and HTTP servers; and exercise actual GPU generation and termination. Missing local corpus or an unrequested GPU test is explicitly skipped. No test doubles or invented model output are used. Temporary traversal member names are deliberately adversarial archive metadata, not purported real-world malware samples.

Reproduce the archive attack without executing or extracting it:

```powershell
& ..\ai-agent-runtime-guard\.tools\python311\python.exe .\scripts\demo.py C:\Users\drago\.codex\skills\terminal-ops\SKILL.md D:\PROIECTE\agentic-skills-scanner\data\archive-demo
```

The demonstration packages actual installed instructions with a `../active-skills/SKILL.md` member. A naive ZIP/manifest check passes; Sentinel blocks the traversal, preserves the archive in quarantine, and verifies its audit chain.

## Practical limits

This is a conservative static scanner, not a proof of safety or an antivirus verdict. Educational dangerous examples, URL documentation, and credential examples can trigger review. The corpus has no independently adjudicated malware labels: detection rates and false-positive rates would be unsupported and are not displayed. Measured counts and latencies are in `docs/measurements.json`.

Taint analysis is bounded and conservative, not a sound whole-program analyzer: Python summaries propagate local function parameters and returned sources across resolved modules; JavaScript/Bash traces cover local assignments and direct sinks. Dynamic imports, reflection, complex object fields, arbitrary dynamic dispatch, TypeScript, PowerShell semantics, and arbitrary encodings need deeper review. Instruction/code purpose comparison includes a small lexical heuristic plus AI review; the model reviews documents and static evidence rather than all binary content. Semantic input above 11,000 characters is rejected for review instead of silently truncated. The model's conclusions can be wrong and cannot authorize a deterministic block.

The application makes no external network requests. Loopback HTTP is used between the dashboard, browser and private authenticated CUDA subprocess. A firewall or OS isolation is still needed for a machine-wide network guarantee. Runtime threads/tokenization and static analysis use the host CPU; neural layers require verified GPU execution, with no CPU inference fallback.

Audit integrity detects edits, missing records, and inconsistent SQLite reports/waivers. A crash between database commit and JSONL append fails closed and needs operator recovery. A malicious administrator able to rewrite both stores can rebuild the chain; use an externally retained head for stronger rollback evidence. Concurrent mutation of untrusted trees remains a race boundary: source and staged digests are checked, but hostile writers require filesystem isolation or a read-only snapshot.

See [architecture and threat model](docs/architecture.md).
