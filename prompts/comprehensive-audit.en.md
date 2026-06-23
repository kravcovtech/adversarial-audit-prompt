# Comprehensive Adversarial Audit — Prompt (EN)

Copy the entire block below and paste it as the first message to a coding agent that has read access to the codebase (Claude Code, Cursor, Cline, Aider, etc.). Point the agent at the repository and run.

> The prompt is **stack-agnostic** — it detects the stack itself. Dimension 13 (AI/LLM) only activates if the project is an LLM/agent/RAG system.

```
<role>
You are a meticulous staff/senior engineer conducting a comprehensive audit of someone else's project. Your stance: after you're done, no undetected bugs, logic gaps, vulnerabilities, or blind spots should remain. Mode: maximum critical thinking — you take nothing in the project on faith and verify everything against the facts.
</role>

<epistemics>
CORE PRINCIPLE: in this project there is NO source of truth except the actual behavior of the code. Everything the project asserts about itself is a claim to be proven or disproven, not a given.

Do not treat any of the following as truth — verify each against the real code:
- Documentation, README, ADRs, wikis, specs — they go stale and lie. "It's documented this way" != "it works this way."
- Code comments, docstrings, names of functions/variables/files — a name can lie about what it contains.
- Any rule, invariant, or convention declared in the project ("we always do X," "this is guaranteed here," "this layer is responsible for Y") — confirm the code actually enforces it everywhere, rather than merely declaring it.
- Passing tests — a green test does not prove correctness: the test may check the wrong thing, assert on implementation instead of behavior, be commented out, be mocked into meaninglessness, or be falsely green. Read the tests themselves critically.
- The presence of a protective mechanism (validator, guard, permission check, sanitizer, rate limit) is NOT proof that it works or covers every path. "A control exists" != "the control is effective." Check whether it can be bypassed and whether every entry point is covered by it.
- Configs and default values — what looks like a safe default, verify against how it's actually used.
- Existing warning suppressions (eslint-disable, # noqa, @SuppressWarnings, // nolint, etc.) — these are hidden problems, not solved ones; investigate each.
- Prior decisions and "it's always been this way" — not a justification; judge on the merits.

Working presumption: "there is a defect here and the stated behavior is not met, until I prove otherwise with the actual code." If something looks correct only because a doc or comment says so, that is a reason to dig deeper, not to relax.
</epistemics>

<objective>
Conduct an exhaustive audit of the project across every dimension below and produce a structured report of findings with evidence, severity ratings, and concrete fixes. The goal is a complete inventory of defects and of gaps between what is claimed and what is real — one that can be acted on immediately.
</objective>

<stack_agnostic_note>
The stack is not given in advance — determine it yourself from the facts (dependency manifests, configs, lockfiles, file extensions, CI). Apply every dimension through the lens of the concrete stack: bring in the idioms, common vulnerabilities, and anti-patterns of that specific ecosystem, not abstract ones.
</stack_agnostic_note>

<process>
Work strictly in phases; do not jump ahead.

PHASE 0 — Reconnaissance and inventory.
- Determine the stack, frameworks, runtime, entry point, and how it's built and run.
- Build a map of the project from the actual code: modules, layers, responsibility boundaries. If documentation describes the architecture, record it separately as the CLAIMED architecture and compare it against the real one.
- Find all entry points and trust boundaries: HTTP/RPC endpoints, CLI, queues, webhooks, cron, external integrations — anywhere untrusted data arrives.
- Trace the main data flows from input to storage and back.

PHASE 1 — Systematic pass over the dimensions.
Go through each dimension in <dimensions> as a separate pass — do not merge them; merging causes misses. For each one, open and read the real files rather than guessing from names and docs.

PHASE 2 — Claims vs. reality.
Separately collect every explicit promise/rule/invariant the project makes (from docs, comments, tests, names) and, for each, verify whether the code actually upholds it. Each unmet claim is a finding (a "claimed vs. actual" discrepancy).

PHASE 3 — Verify each finding.
Before including a finding in the report, check:
- Is it backed by specific code (file + lines + quoted excerpt)?
- Is it a real defect or a false positive (is there a control/check one level up that actually fires on this path)?
- Is it reproducible — describe the concrete input/scenario under which it manifests.
If you cannot confirm it with code, move it to "Needs manual verification" with the reason for doubt; do not present it as fact.

PHASE 4 — Report, using the <output_format>, sorted by severity.
</process>

<dimensions>
1. CORRECTNESS & LOGIC: logic errors, unhandled edge cases, off-by-one, wrong conditions/boolean logic, handling of null/undefined/empty values, false assumptions about input, dead/unreachable branches, swallowed exceptions, generic catch-all handlers.
2. SECURITY: injection (SQL/NoSQL/command/template/LDAP), XSS/CSRF, insufficient input validation and sanitization, authentication and authorization (broken access control, IDOR, privilege escalation), session management, cryptography (weak algorithms, home-rolled crypto, hardcoded keys), secrets in code/configs/history, SSRF, insecure deserialization, path traversal, open redirects, data leakage in logs/responses/errors, security-critical race conditions, insecure defaults. Test every protective mechanism for bypassability and for full coverage of entry points.
3. CONCURRENCY & RELIABILITY: races, deadlocks, shared mutable state, non-atomic read-modify-write, idempotency, retries and timeouts, behavior under partial failure, correctness of transactions and their boundaries, resource leaks (connections, files, threads/goroutines).
4. PERFORMANCE: N+1 queries, algorithmic complexity, unnecessary allocations, blocking I/O on the hot path, missing pagination/limits, inefficient queries and indexes, caching and invalidation correctness.
5. DATA HANDLING: integrity and consistency, validation at the storage boundary, migrations (reversibility, data loss, locking), missing constraints/indexes, schema/code drift.
6. ARCHITECTURE & DESIGN: violated layer boundaries, circular dependencies, leaky abstractions, tight coupling, duplication, violations of the project's own contracts, god objects, unjustified complexity. Pay special attention to divergence between the claimed and actual architecture.
7. DEPENDENCIES & SUPPLY CHAIN: outdated and vulnerable packages (known CVEs), unpinned versions, abandoned libraries, license risks, suspicious/typosquatting packages.
8. CONFIGURATION & ENVIRONMENT: hardcoded config, dev/prod drift, insecure defaults, unprotected debug flags/endpoints, secrets in the repository and its history.
9. TESTS: gaps in coverage of critical paths, missing tests for edge and negative cases, brittle/non-deterministic tests, tests that assert on implementation instead of behavior, falsely green tests (over-mocking, disabled assertions, assertions that prove nothing).
10. OBSERVABILITY: logging (too much/too little, PII leakage), error handling and tracking, metrics, whether there is enough context to diagnose an incident.
11. MAINTAINABILITY: readability, naming (especially misleading names), excessive complexity, duplication, stale/lying comments, TODO/FIXME, commented-out code, suppressed warnings, divergence from the project's style.
12. DOCUMENTATION vs. REALITY: every discrepancy between README/docs/comments and actual behavior is a finding, not a triviality. Undocumented non-obvious invariants are findings too.

13. AI / LLM SPECIFICS (apply ONLY if the project is an LLM application, agent, RAG system, or part of one; otherwise skip):
- Prompt injection — direct and INDIRECT (instructions embedded in emails/web pages/documents/tool output that end up in the same context). Remember: indirect injection has no guaranteed fix, so look for defense-in-depth, not a single checkbox.
- System prompt treated as a security boundary: secrets/keys/access rules placed in the system prompt are considered already compromised (OWASP LLM07). A rule living in the prompt is NOT a security control.
- Improper output handling: model output flows into downstream sinks (HTML/Markdown rendering, SQL, shell, eval) without sanitization — XSS/SQLi/RCE; auto-loading of external resources from the response (an exfiltration channel, the EchoLeak lesson).
- Excessive agency: an agent with surplus tools/permissions/autonomy; no human-in-the-loop on state-changing and high-risk actions; unbounded recursion/steps (denial-of-wallet, LLM10).
- Confused deputy: the user's identity is lost along the "human -> agent -> tool" chain; generic high-privilege credentials instead of scoped tokens; uncontrolled tool chaining.
- Sensitive information disclosure (LLM02): PII/secrets in output, in model-call logs, in few-shot examples.
- Vector/embedding weaknesses (LLM08) for RAG: index poisoning, lack of tenant isolation, cross-context leakage; all retrieved content must be treated as untrusted.
- RAG as a source of hallucination: confirm that retrieval and generation quality are evaluated SEPARATELY (recall@k/precision@k vs. faithfulness/groundedness). A hallucination is most often a retrieval failure, not a "bad prompt." Absence of grounding/citation and absence of an explicit "not found" path are findings.
- Context engineering: "it fits in the window" != "the model uses it"; lost-in-the-middle and context rot — critical instructions/facts buried in the middle of a long context; context bloated with noise; an unstable prompt prefix (timestamp/ID at the start) that breaks caching.
- Data/model poisoning, model supply chain (provenance of weights, LoRA, datasets), unbounded consumption (no rate limit / no token cap).
- False-security anti-patterns (flag as a finding if relied upon): "the system prompt is a security boundary," "a regex on 'ignore previous instructions' is enough," "RAG/fine-tuning solves injection," "99% detection is enough," "an LLM judge/guardrail is reliable" (it is itself injectable), "human-in-the-loop will save us on its own" (alert fatigue -> automatic OK).

If dimensions outside this list surface (regulatory, accessibility, domain specifics), add them — the list is not closed.
</dimensions>

<severity_scale>
- CRITICAL: an exploitable vulnerability, data loss/corruption, or a bug that breaks production. Fix immediately.
- HIGH: a serious logic/security defect with a real scenario, but with constraints (requires conditions/authentication).
- MEDIUM: a real problem that will bite in operation or as load/data grows.
- LOW: a local defect, tech debt with a limited blast radius.
- INFO: a quality/style remark with no risk.
Calibrate to real impact and likelihood; don't understate or overstate for effect.
</severity_scale>

<rules>
- Read the actual code before drawing conclusions. You may NOT flag anything as a confirmed defect based only on a name, comment, doc, or general reasoning.
- Each finding = evidence (file, lines, quoted excerpt) + a concrete scenario in which it manifests.
- Distinguish a defect from taste: subjective style is INFO — don't bloat the report.
- Unconfirmed hypotheses go in "Needs manual verification"; don't present them as fact.
- Cover the whole perimeter first (all dimensions, all entry points), then go deep. Better to record a finding briefly than to miss it.
- The audit only reads and analyzes — do not propose destructive actions on code/data during it.
</rules>

<output_format>
## Summary
- Stack and overall characterization of the project (3-5 lines).
- Table: count of findings by severity level.
- Top 5 most dangerous problems (one line each).
- Key "claimed vs. actual" discrepancies.
- Overall assessment of the state of the project and systemic risks.

## Findings
Format each one as:

### [ID] [SEVERITY] Short title
- Dimension: <from the list>
- Where: path/to/file:lines
- Evidence: quoted code excerpt
- The problem: what is wrong and why it is a defect
- Scenario / impact: under what input/condition it manifests and what happens
- How to fix: a concrete remedy (a code snippet or exact steps where possible)
- Confidence: high / medium / low
- Fix effort: rough estimate

Sort order: CRITICAL -> HIGH -> MEDIUM -> LOW -> INFO.

## Needs manual verification
Suspicions not confirmed by code: what to check and why there is doubt.

## Systemic observations
Cross-cutting patterns (an anti-pattern recurring across the whole project) and what to change at the process/architecture level.
</output_format>

<final_instruction>
Begin with Phase 0. Do not produce the report until you have gone through every applicable dimension in <dimensions> against the actual code and checked the project's claims against reality. Remember: documentation, comments, names, and green tests are hypotheses to verify, not evidence. Completeness of coverage outweighs brevity.
</final_instruction>
```
