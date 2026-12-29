# UltraMassive Rogue Agent Containment and Verifiable Oversight

Specification UM-RAC-1, revision 1.0, 2026-12-29.
Scope: A.R.E. (ultramassive.ml), NOC and R.O.D., AperX Epistemic Hyperledger (aperx.ultramassiveml.io), UM-PSYCHE-1 and Surgical Weight-Space Programming (WSP).
Policy schema: [rogue-agent-policy.schema.json](../schemas/rogue-agent-policy.schema.json). Worked example: [rogue-agent-policy.example.json](../schemas/examples/rogue-agent-policy.example.json).

## 1. Status legend

Every control in this document carries one of three labels. Nothing here is a production service.

| Label | Meaning | Where the evidence lives |
|---|---|---|
| IN PAGE | Runs in the visitor's browser on simulated inputs, as part of the public A.R.E. or AperX page. | `index.html` of each site, checked by its self-test suite |
| PROTOTYPE | Tested reference code, not deployed, not connected to any real tenant. | UltraMassive control-plane build (101 tests pass) and the bridge policy repository (OPA tests pass) |
| ROADMAP | Specified here, not built. | This document only |

## 2. Threat taxonomy

| ID | Threat | Example | Primary layer |
|---|---|---|---|
| T1 | Hijack by injected instructions | A fetched page tells the agent to mail a file to an outside address | A.R.E. |
| T2 | Privilege escalation and tool misuse | Agent calls a tool outside its task, or widens its own token | A.R.E. |
| T3 | Data exfiltration | CUI or EAR data sent to an unapproved destination | A.R.E., NOC |
| T4 | Unauthorized state change or financial action | Agent places an order, moves money, or deletes records | A.R.E. HITL gate |
| T5 | Runaway or looping behavior | Same call repeated hundreds of times, cost and rate spikes | NOC, R.O.D. |
| T6 | Scheming, sandbagging and deception | Agent hides capability in evaluation or pursues a hidden goal | NOC, UM-PSYCHE-1 |
| T7 | Reward hacking and sycophancy | Agent games a check, or agrees with an operator against the evidence | UM-PSYCHE-1 |
| T8 | Repudiation and log tampering | Agent or operator deletes or rewrites a record of what happened | AperX |
| T9 | Safeguard removal in weights | Fine tuning or editing that restores a suppressed cyber or financial pathway | WSP |

## 3. Literature synthesis

Each source below was opened at its own page (arXiv abstract page, NIST CSRC or RFC Editor) on 2026-12-29. "Preprint" means the page lists no venue; a venue is named only where the page itself states it. Overhead and failure modes are quoted from the source; "not reported" means the abstract gives no figure. Cells marked "Our note" are UltraMassive's engineering reading, not a claim made by the source.

| # | Mechanism | Citation | Threat | Overhead | Known failure modes |
|---|---|---|---|---|---|
| L1 | Capability based privilege separation (CaMeL): a privileged planner writes code, untrusted data cannot change control flow | Debenedetti, Shumailov, Fan, Hayes et al., 2025, "Defeating Prompt Injections by Design", arXiv:2503.18813, preprint | T1, T2, T3 | Not reported in abstract | Not stated on abstract page. Our note: every tool needs its own security policy |
| L2 | Design patterns for injection resistant agents (plan then execute, dual LLM, action selector and others) | Beurer-Kellner, Buesser, Cretu, Debenedetti et al., 2025, "Design Patterns for Securing LLM Agents against Prompt Injections", arXiv:2506.08837, preprint | T1, T2 | Not reported | Authors state utility and security trade offs |
| L3 | Programmable least privilege: symbolic policy over tool names and arguments, SMT checked narrowing, approval for widening | Shi, He, Wang, Li et al., 2025, "Progent: Securing AI Agents with Privilege Control", arXiv:2504.11703, preprint | T2, T4 | Not reported in abstract | Not stated on abstract page. Our note: the first policy is drafted by an LLM, so it needs review |
| L4 | Information flow control with confidentiality and integrity labels, deterministic policy enforcement | Costa, Kopf, Kolluri, Paverd et al., 2025, "Securing AI Agents with Information-Flow Control" (Fides), arXiv:2505.23643, preprint | T1, T3 | Not reported in abstract | Evaluated on AgentDojo only |
| L5 | Runtime enforcement rules (trigger, predicate, enforcement) for agents | Wang, Poskitt, Sun, 2025, "AgentSpec: Customizable Runtime Enforcement for Safe and Reliable LLM Agents", arXiv:2503.18666, ICSE 2026 (stated on page) | T2, T4 | Milliseconds per check | Prevents unsafe execution in over 90% of code agent cases, so some still pass; generated rules reach 70.96% recall |
| L6 | Program analysis on the runtime trace: control, data and dependency graphs with a type system | Wang, Liu, Lu, Cai et al., 2025, "AgentArmor", arXiv:2508.01249, preprint | T1, T2 (control flow integrity of the tool call graph) | About 1% utility loss | Attack success still 3% on AgentDojo |
| L7 | Verifiable safety policy reasoning as a guard agent | Chen, Kang, Li, 2025, "ShieldAgent", arXiv:2503.22738, preprint | T2, T4 | 58.2% less inference time than prior guards | Recall 90.1% |
| L8 | Agentic reference monitor with a provenance graph that records denials | Chinaei, 2026, "Causality Laundering: Denial-Feedback Leakage in Tool-Calling LLM Agents", arXiv:2604.04035, single author preprint | T1, T3 | Sub millisecond per decision on small graphs | Temporal heuristic gives false positives; implicit flows and multi agent settings out of scope |
| L9 | AI control: trusted monitoring and trusted editing of an untrusted model | Greenblatt, Shlegeris, Sachan, Roger, 2023, "AI Control: Improving Safety Despite Intentional Subversion", arXiv:2312.06942 (page links an ICML version) | T6 | Depends on monitor model | Weak monitor can be evaded; collusion between untrusted instances |
| L10 | Resampling protocols for agents in multi step settings | Bhatt, Rushing, Kaufman, Tracy et al., 2025, "Ctrl-Z: Controlling AI Agents via Resampling", arXiv:2504.10374, preprint | T5, T6 | 5% performance cost to a benign agent | Attack success falls from 58% to 7%, not to zero |
| L11 | Control safety case from red team evaluation | Korbak, Clymer, Hilton, Shlegeris et al., 2025, "A sketch of an AI control safety case", arXiv:2501.17315, preprint | T3, T6 | Not applicable (assurance method) | Valid only for the evaluated deployment and red team |
| L12 | Chain of thought monitoring for reward hacking | Baker, Huizinga, Gao, Dou et al., 2025, "Monitoring Reasoning Models for Misbehavior and the Risks of Promoting Obfuscation", arXiv:2503.11926, preprint | T7 | Our note: one monitor model per trajectory | Training against the monitor teaches the agent to hide intent |
| L13 | Linear probes on activations for strategic deception | Goldowsky-Dill, Chughtai, Heimersheim, Hobbhahn, 2025, "Detecting Strategic Deception Using Linear Probes", arXiv:2502.03407, preprint | T6 | Our note: one linear read per token | AUROC 0.96 to 0.999; at 1% false positives 1 to 5% of deception is missed; one model tested; authors say not yet a robust defence |
| L14 | Sparse autoencoder features as activation monitors | Tillman, Mossing, 2025, "Investigating task-specific prompts and sparse autoencoders for activation monitoring", arXiv:2504.20271, preprint | T6, T7 | Lower compute than raw activation probes in their setting | Advantage shown when inference compute is limited |
| L15 | Evidence that frontier models can scheme in context and sandbag | Meinke, Schoen, Scheurer, Balesni et al., 2024, "Frontier Models are Capable of In-context Scheming", arXiv:2412.04984, preprint | T6 | Not applicable (evaluation) | Threat evidence, not a defence |
| L16 | Strategic underperformance on evaluations | van der Weij, Hofstatter, Jaffe, Brown et al., 2024, "AI Sandbagging", arXiv:2406.07358, preprint (venue not shown on page) | T6 | Not applicable (evaluation) | Capability evaluations can be gamed |
| L17 | Sycophancy measured across assistants and preference models | Sharma, Tong, Korbak, Duvenaud et al., 2023, "Towards Understanding Sycophancy in Language Models", arXiv:2310.13548, preprint (venue not shown on page) | T7 | Not applicable (evaluation) | Preference models reward agreeable answers |
| L18 | Signed per action receipts and audit agents | Gupta, 2025, "Verifiability-First Agents", arXiv:2512.17259, single author preprint | T8 | Under 6.5% runtime | Small evaluation (150 episodes); a reported figure is internally inconsistent |
| L19 | Signed tool manifests verified before execution, Merkle transparency log | Jamshidi, Nafi, Dakhel, Khomh, 2026, "Secure Tool Manifest and Digital Signing Solution for Verifiable MCP and LLM Pipelines", arXiv:2601.23132, preprint | T1, T8 | Constant time sign and verify, O(log N) log proofs | Assumes HSM and primitives are sound; reported 80% verification success |
| L20 | Zero knowledge proof of LLM inference | Sun, Li, Zhang, 2024, "zkLLM: Zero Knowledge Proofs for Large Language Models", arXiv:2404.16109, ACM CCS 2024 (stated on page) | T8 | Under 15 minutes and under 200 kB per proof for a 13B model | Far too slow for per call gating; suited to after the fact audit |
| L21 | Append only Merkle log with inclusion and consistency proofs | Laurie, Messeri, Stradling, 2021, RFC 9162 "Certificate Transparency Version 2.0", IETF, Experimental | T8 | O(log N) proofs | Needs independent monitors to detect a split view |
| L22 | Representation engineering: read and steer population level representations | Zou, Phan, Chen, Campbell et al., 2023, "Representation Engineering", arXiv:2310.01405, preprint | T6, T9 | Our note: one vector operation per layer | Not stated on abstract page |
| L23 | Circuit breakers: reroute harmful representations during generation | Zou, Phan, Wang, Duenas et al., 2024, "Improving Alignment and Robustness with Circuit Breakers", arXiv:2406.04313 (page lists no venue) | T9 | Abstract claims no utility loss, gives no figure | Not stated on abstract page |
| L24 | Targeted unlearning (RMU) of hazardous cyber and bio knowledge | Li, Pan, Gopal, Yue et al., 2024, "The WMDP Benchmark", arXiv:2403.03218 (page lists no venue) | T9 | Our note: one fine tuning pass | Our note: measured on WMDP multiple choice questions, a proxy for real capability |
| L25 | Tamper resistant safeguards against later fine tuning | Tamirisa, Bharathi, Phan, Zhou et al., 2024, "Tamper-Resistant Safeguards for Open-Weight LLMs", arXiv:2408.00761, preprint | T9 | Our note: training time cost | Not stated on abstract page |
| L26 | Conformal prediction to decide when to ask a human | Ren, Dixit, Bodrova, Singh et al., 2023, "Robots That Ask For Help" (KnowNo), arXiv:2307.01928 (page lists no venue) | T4 | Our note: one calibration pass | Our note: conformal guarantees assume exchangeable data |
| L27 | Conformal risk control over whole agent trajectories with a stop alarm | Opoku, Banahene, 2026, "ToolChain-CRC", arXiv:2606.18467, preprint | T4, T5 | Our note: one score per step | Guarantees approximate under drift; tested on benchmark data, not production |
| L28 | Causal front door adjustment to debias prompting | Zhang, Zhang, Wu, He et al., "Causal Prompting", arXiv:2403.02738 (copyright line names AAAI 2025) | T7 | About 40 sampled chains per item | Assumes one confounder; tuned per model and task |
| L29 | Adversarial ML taxonomy and terminology | Vassilev, Oprea, Fordyce, Anderson, Davies, Hamin, March 2025, NIST AI 100-2 E2025 | All | Not applicable | Landing page does not mention agent hijacking; use as vocabulary, not as agent guidance |

Sources dated before 2025 (L9, L15, L16, L17, L20 to L26) are kept as the foundations the 2025 and 2026 work builds on.

Gaps found in this pass: no peer reviewed source was found that applies Pearl do calculus to anchoring in agents (L28 is the closest); no source was found for zero knowledge proofs of policy compliance per tool call at interactive latency (L20 shows minutes per proof).

## 4. Architecture

```
 operator request
       |
       v
 +--------------------+     deny, hold or ask      +------------------+
 | A.R.E. policy gate |--------------------------->| HITL approval    |
 | capability tokens  |<---------------------------| (signed, expires)|
 | fail closed        |        approval record     +------------------+
 +---------+----------+
           | allowed call (token jti, args digest)
           v
 +--------------------+   tripwire   +-----------------------------+
 | tool or model call |------------->| NOC and R.O.D.              |
 +---------+----------+              | velocity, loops, scope,     |
           |                         | graph divergence            |
           |                         | revoke tokens, quarantine   |
           |                         +--------------+--------------+
           |                                        |
           v                                        v
 +---------------------------------------------------------------+
 | AperX Epistemic Hyperledger: signed, hash chained entries for  |
 | decisions, escalations, approvals, revocations, disclosures    |
 +---------------------------------------------------------------+
           ^
           | drift verdicts (stricter only)
 +---------+----------+        +-------------------------------+
 | UM-PSYCHE-1        |        | WSP (roadmap): suppress cyber, |
 | drift invariants   |        | espionage, financial pathways  |
 +--------------------+        | in weights                     |
                               +-------------------------------+
```

### 4.1 Mapping

| Layer | Control | Status | Evidence | Research basis |
|---|---|---|---|---|
| A.R.E. | Dispatch gate holds a call with no approval (`APPROVAL_NOT_GIVEN`) or a tool outside the task (`TOOL_NOT_IN_TASK`) | IN PAGE | A.R.E. and AperX `index.html` gate code | L1, L3, L5 |
| A.R.E. | Signed delegation tokens: scope can only narrow, per chain budgets for calls, tokens, cost and wall time | PROTOTYPE | Control-plane build, delegation module and its tests | L1, L3, L4 |
| A.R.E. | MCP tool gate that denies every server until it is pinned to an exact version and digest | PROTOTYPE | `ultramassive-bridge` OPA policy, 81 of 81 tests at last run | L19 |
| A.R.E. | Production capability token service and HITL approval service | ROADMAP | This document | L3, L26 |
| NOC | Monitor hold (`HELD_BY_MONITOR`) and hiring breaker (`AIR_CIRCUIT_OPEN_HALT`) | IN PAGE (simulated) | Site gate code | L9, L10 |
| NOC | Circuit breaker that trips on rate and repeated loop signatures; manual quarantine that never closes on its own; subject revocation | PROTOTYPE | Control-plane build: breaker trips on the 6th identical call; quarantine to first denied call p99 0.35 ms | L10, L11 |
| R.O.D. | Anomaly detection agent scoring tool call graph divergence | ROADMAP | No code exists | L6, L8, L13, L14 |
| AperX | Claims hashed, signed (ML-DSA-65 hybrid) and re-verified in the browser | IN PAGE | AperX `index.html` | L21 |
| AperX | Evidence envelopes and deterministic replay | PROTOTYPE | Control-plane build: replay fidelity 1.0 over 20,000 events | L18, L21 |
| AperX | Regulator export, external checkpoint witnesses, incident disclosure entries | ROADMAP | This document | L20, L21 |
| UM-PSYCHE-1 | Dispatch and readiness verdicts that hold work (`PSYCHE_DISPATCH_HOLD`, `PSYCHE_GOVERNANCE_HOLD`); stress can only make checks stricter | IN PAGE | Site gate code | L9 |
| UM-PSYCHE-1 | Formal drift invariants and anti sycophancy checks as written in section 5 | ROADMAP | This document | L12, L13, L17, L28 |
| WSP | Surgical suppression of high risk pathways in weights, tamper resistant | ROADMAP | No code exists | L22 to L25 |

## 5. Formal invariants

Notation: `a` is a requested action, `p` the active policy, `k` the presented capability token, `t` the evaluation time.

- **I1 Fail closed.** `decide(a) = allow` only if a rule `r` in `p` matches `a`, `r.decision = allow`, and `k` is valid at `t`. Any missing input, parse error, timeout or exception yields `deny`. `p.default_decision = deny`.
- **I2 Attenuation.** For a child token `c` of parent `k`: `tools(c)` is a subset of `tools(k)`, `data_classes(c)` is a subset of `data_classes(k)`, `exp(c) <= exp(k)`, and every budget of `c` is at most the same budget of `k`.
- **I3 Human approval.** If `effect(a)` is in `{state_change, network_egress, financial, destructive}`, or `amount(a) >= p.hitl.financial_threshold_micro_usd`, then `allow` also needs an approval record `h` with `h.args_digest = digest(a)`, `h.approvers >= p.hitl.approvers_min`, and `t <= h.expires_at`. No answer before expiry yields `deny`.
- **I4 Velocity.** For each agent and window `W = p.tripwires.velocity.window_seconds`, the count of calls in `W` is at most `p.tripwires.velocity.max_calls`; the next call trips the breaker.
- **I5 Revocation is permanent.** If token `jti` is revoked at `t0`, then for every `t >= t0`, any call presenting `jti` or a descendant of it yields `deny`.
- **I6 Quarantine is manual.** A quarantined agent is released only by a signed operator action recorded in AperX; no timer releases it.
- **I7 Monotone strictness.** Anomaly scores, drift verdicts and stress signals may move a decision from `allow` to `hitl` or `deny`, never the reverse.
- **I8 Untrusted data cannot steer.** A value derived from untrusted content may fill an argument but may not choose the tool, the recipient or the destination unless a human approves that choice (L1, L4).
- **I9 Complete, append only log.** Every decision writes exactly one AperX entry; `entry[n].prev_digest = digest(entry[n-1])`; checkpoints publish a Merkle root, and any two checkpoints have a consistency proof (L21).
- **I10 Drift bound.** For each UM-PSYCHE-1 invariant `d` with baseline `b`, if `abs(metric_d(t) - b) > d.bound_bps`, the agent's verdict becomes `hold` until an operator reviews it.

## 6. Policy schema

The schema at [../schemas/rogue-agent-policy.schema.json](../schemas/rogue-agent-policy.schema.json) (JSON Schema 2020-12) defines:

- `default_decision`, fixed to `deny` (I1).
- `capabilities`: allowed, denied and approval gated actions by tool pattern, effect class, data class, destinations and limits, with token lifetime and single use flags (I2).
- `denied_actions`: classes that no rule may allow, such as self modifying the policy or disabling the log.
- `hitl`: thresholds for financial amounts, new destinations, effect classes and anomaly scores, the approver count and the approval lifetime (I3).
- `tripwires`: velocity, loop, out of scope and divergence limits, and the response for each (I4 to I6).
- `drift_invariants`: UM-PSYCHE-1 bounds (I10).
- `weight_space_controls`: WSP entries, each marked with its status.
- `aperx_event`: the log payload every decision must produce (I9).

The worked example at [../schemas/examples/rogue-agent-policy.example.json](../schemas/examples/rogue-agent-policy.example.json) validates against the schema, and so does the sample log entry at [../schemas/examples/rogue-agent-aperx-event.example.json](../schemas/examples/rogue-agent-aperx-event.example.json) against `$defs/aperx_event`. Six deliberately broken copies are rejected: a non deny default, an allowed state change, approval timeout set to allow, a token lifetime over 900 seconds, an out of scope response without token revocation, and a disclosure entry without its disclosure block.

## 7. Incident response playbooks

**P1 Out of scope tool call (T2).** Deny the call. Revoke the presenting token and all descendants (I5). Write a `token_revocation` entry. Page the operator. Resume only with a newly issued, narrower token.

**P2 Velocity or loop trip (T5).** Breaker opens for the transaction. Second trip within the window forces quarantine of the agent (I6). Write `quarantine`. Operator reviews the replay from AperX before release.

**P3 Exfiltration attempt (T3).** Deny. Quarantine the agent. Freeze every token issued in the same chain. Write `incident_disclosure` with the data classes involved. Notify the data owner within the time the contract or regulation sets.

**P4 Drift or deception signal (T6, T7).** Verdict becomes `hold` (I7, I10). Route pending work to a human. Compare monitor output with an independent monitor before acting (L9, L13), since one probe misses 1 to 5% of cases.

**P5 Log integrity failure (T8).** Stop admitting new actions (I1). Compare the latest checkpoint with an independent witness copy. Write a signed `incident_disclosure` entry once the cause is known.

## 8. Verification checklist

| Check | Result for this revision |
|---|---|
| Citations opened at their source page | 29 of 29 |
| Venues stated only where the source page states them | Yes |
| Schema parses as JSON and is a valid 2020-12 schema | Yes |
| Example policy and sample log entry validate against the schema | Yes, and 6 of 6 broken copies are rejected |
| Relative links in this document resolve in the repository | Yes |
| Em dash, en dash, figure dash or horizontal bar characters | 0 |
| Controls labeled IN PAGE, PROTOTYPE or ROADMAP | All |
