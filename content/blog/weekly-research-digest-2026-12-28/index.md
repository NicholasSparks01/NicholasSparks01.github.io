---
title: "Weekly Research Digest: Week of December 28, 2026"
date: 2026-12-27T19:34:49-05:00
draft: false
description: "10 new arXiv papers on reverse engineering, vulnerability research and AI-assisted security from December 18 to 27, 2026, led by From Detection to Fixing, Recovering Apple's Prompt-Engineering…, Signed but Never Verified."
tags:
  - "Research Digest"
  - "arXiv"
  - "Reverse Engineering"
  - "Vulnerability Research"
  - "AI/LLM"
authors:
  - name: "Nicholas Sparks"
    link: "https://github.com/NicholasSparks01"
    image: "https://github.com/NicholasSparks01.png"
digest:
  run_id: 11
  window: "December 18 to 27, 2026"
---

This digest covers **10 papers** submitted to arXiv from December 18 to 27, 2026, chosen for reverse engineering, binary analysis, vulnerability research and AI-assisted security tooling.

<!--more-->

{{< callout type="info" >}}
**AI-assisted analysis.** A local language model selected, summarised and compared these papers. For papers marked *PDF analyzed*, the numbers under *Key results* were checked against the paper's PDF and their page references point to where they appear. This is not independent academic peer review: summaries and interpretations can be incomplete or wrong, so read the original paper before relying on a finding.
{{< /callout >}}

## Research overview

- **Papers collected:** 2,966
- **Abstracts screened:** 932 checked for relevance; the top 120 screened in detail
- **PDFs analyzed:** 10 of the 10 selected papers (15 in total)
- **Papers selected:** 10
- **Annotated PDFs:** 10 of 10 papers
- **arXiv categories represented:** cs.CR (8), cs.SE (2)

## Highlights

*Findings reported by the papers themselves.*

- **Agentic repair frameworks achieve superior area efficiency in RTL side-channel mitigation**: A root-cause-driven agentic framework demonstrated that repaired RTL designs for AES, PRESENT, PRINCE, and ChaCha cores achieved the lowest mapped area among all TVLA-passing baselines, with area savings of 4.4%–38.9% relative to next-smallest baselines while resisting first-order CPA on FPGA. ([#1](#paper-1))
- **On-device foundation models expose a critical asymmetry between encrypted weights and plaintext prompt layers**: Analysis of Apple's on-device Foundation Models revealed that while base model weights are declared encrypted, the 'prompt layer' (system prompts, templates, guardrails) ships as plaintext metadata, allowing full recovery of behavioral specifications despite live probing failures. ([#2](#paper-2))
- **'Claim laundering' exposes a novel vulnerability in OAuth delegation for steerable AI agents**: Symbolic analysis and empirical validation demonstrated that standard 'unless corrupted' security guarantees fail when applied to steerable agents, allowing adversaries to obtain valid signatures over adversarial claims without compromising participant keys. ([#3](#paper-3))
- **eBPF-based instrumentation significantly outperforms traditional methods for detecting Android TLS policy violations**: Advaita, an eBPF-based framework, detected 35% more organizations and 27% more PII recipients compared to the next-best approach (Frida/MITM), revealing widespread Google Play policy violations by major entities. ([#7](#paper-7))
- **Machine-checked verification of production hypervisors uncovers deep concurrency and memory safety bugs**: The first machine-checked verification of pKVM proved security and correctness using new techniques for dynamic locking and relaxed memory, uncovering 42 bugs including Iago vulnerabilities while verifying concurrent code with ownership-conditional rely–guarantee reasoning. ([#8](#paper-8))

## Ranked research index

**Rank** is this digest's order. The model compared the shortlisted papers about ten at a time, using summaries of their abstracts, before any PDF was read. **Score** is the paper's own result out of 100 on a fixed rubric (topic alignment 30, applicability 25, cross-domain relevance 15, novelty 15, reproducibility 15), updated after its PDF was analyzed; the label is the score's range (Critical ≥ 85, High ≥ 70, Medium ≥ 50, Low ≥ 40). Rank and score come from different steps, so a paper can rank above one with a higher score.

| Rank | Paper | Area | Score (of 100) |
|--:|---|---|---|
| 1 | [From Detection to Fixing: A Root-Cause-Driven Agentic Repair Framework for RTL Power Side-Channel Leakage](#paper-1) | cs.CR | 85 · Critical |
| 2 | [Recovering Apple's Prompt-Engineering Layer: Architecture and Security Analysis of On-Device Foundation Models](#paper-2) | cs.CR | 81 · High |
| 3 | [Signed but Never Verified: Securing OAuth Delegation against Prompt-Injected LLM Assistants](#paper-3) | cs.CR | 86 · Critical |
| 4 | [ARBB: A Tool for Agentic Black-Box Testing of REST APIs with Metamorphic Oracles](#paper-4) | cs.SE | 93 · Critical |
| 5 | [TriageGuard: Evidence-Cited Memory Forensics and Cryptographic Malware Triage with an Injection-Resistant…](#paper-5) | cs.CR | 84 · High |
| 6 | [CryptoCTBench: Can LLMs Write Correct, Constant-Time Cryptography? Evidence from ML-KEM and Ascon](#paper-6) | cs.CR | 84 · High |
| 7 | [LibSeeker: Compilation Unit-Aware Library Identification for Statically Linked Binaries](#paper-7) | cs.CR | 83 · High |
| 8 | [Machine-Checked Security and Correctness Verification of the pKVM Hypervisor](#paper-8) | cs.CR | 89 · Critical |
| 9 | [Coverage Illusion: Measuring Android TLS Instrumentation Gaps](#paper-9) | cs.CR | 77 · High |
| 10 | [Same Answer, Different Path: Tolerance-Free, Single-Device Oracles for Silent Data Corruption on AI…](#paper-10) | cs.SE | 83 · High |

## Paper analyses

### 1. From Detection to Fixing: A Root-Cause-Driven Agentic Repair Framework for RTL Power Side-Channel Leakage {#paper-1}

**Rank 1** · Score **85/100** (Critical) · cs.CR · PDF analyzed · [arXiv](https://arxiv.org/abs/2612.37414) · [PDF](https://arxiv.org/pdf/2612.37414) · [Annotated PDF](2612.37414-annotated.pdf)

The paper presents a root-cause-driven agentic repair framework for RTL power side-channel (PSC) leakage. It addresses three limitations of prior work: (1) mapping scattered leakage observations to root causes, (2) providing LLMs with design-specific guidance via a security rule library, and (3) iteratively verifying repairs to avoid introducing new leakage. The framework uses a leakage propagation graph (LPG) for localization, a curated rule library for repair planning, and an iterative verification loop. Experiments on four cores (AES, PRESENT, PRINCE, ChaCha) show the repaired designs achieve the lowest area among TVLA-passing baselines and resist first-order CPA on FPGA with 100k traces.

**Reader takeaway:** Security researchers can leverage leakage propagation graphs (LPG) and curated rule libraries to automate RTL repair, but must account for the fixed nature of current rule libraries which may limit generalization to unseen patterns.

**Why it stands out:** The work is technically interesting for reverse engineering and binary analysis researchers because it bridges RTL-level side-channel assessment with automated repair, offering a concrete pipeline to convert signal-level leakage evidence into root-cause fixes. It also demonstrates how LLMs can be guided by curated security rules rather than left to hallucinate patches, which is relevant for agentic pentesting and tool-use planning in security contexts.

**Key results** (numbers checked against the PDF):

- **Four cryptographic cores: AES, PRESENT, PRINCE, ChaCha**, Mapped area (kGE), Max &#124;t&#124; (TVLA threshold 4.5), CPA success rate (SR): Table II shows Ours achieves lowest area among TVLA-passing designs: AES 64.050 kGE (Max &#124;t&#124;=3.425, SR=0%), PRESENT 10.509 kGE (Max &#124;t&#124;=2.905, SR=6%), PRINCE 27.871 kGE (Max &#124;t&#124;=2.451, SR=3%), ChaCha (p. 5)
- **Same four cores; ablation variants (w/o RC, w/o rules, w/o iter., LLM-only)**, Post-repair leaking-signal fraction (%), passing runs out of 3: Table III: AES full=17.152% (3/3), w/o RC=29.450%, w/o rules=22.006%, w/o iter.=21.683%, LLM-only=26.861%; PRESENT full=4.575% (3/3), w/o RC=49.020% (1/3), w/o rules=50.980% (1/3), w/o iter.=10.784% ( (p. 6)
- **AES, PRESENT, PRINCE, ChaCha with GPT-5.5, Gemini-3.6-Flash, Claude-Opus-4.8, DeepSeek-V4-Pro**, CPA success rate (SR), MeanPeak, repair time (h), tokens (M): Table IV: AES GPT-5.5 SR=0% (0.73h/1.110M tokens), Gemini SR=0% (0.48h/1.368M); PRESENT GPT-5.5 SR=6% (0.19h/0.130M), Gemini SR=8% (0.09h/0.178M); PRINCE GPT-5.5 SR=3% (0.25h/0.224M), Gemini SR=2% (0. (p. 6)
- **AES-128 on SAKURA-G FPGA, 100k traces per design**, First-order CPA recovery (correct vs incorrect candidate correlation): Fig. 3 and Section IV-A-4: original AES correct-candidate max &#124;t&#124;=0.119 at 100k traces; repaired AES correct-candidate max &#124;t&#124;=0.013, first key byte not recovered. (p. 6)

{{< details title="Claims, limitations, method and relevance" closed="true" >}}

- **Demonstrated:** The framework converts signal-level leakage observations into root-cause repair tasks using a leakage propagation graph (LPG) that traces secret-dependent paths backward and clusters observations by shared boundaries. (p. 1, 3, 6)
- **Demonstrated:** A security rule library distilled from prior studies and repair cases guides LLM-based agents in planning, repair, and review, ensuring patches meet applicability conditions and constraints. (p. 2, 4, 6)
- **Demonstrated:** An iterative verification-feedback mechanism re-runs functional regression, synthesis, and TVLA on every repaired design until no residual leakage is detected or the iteration budget is exhausted. (p. 3, 6)
- **Demonstrated:** Across four cores (AES, PRESENT, PRINCE, ChaCha), the repaired designs achieve the lowest mapped area among all TVLA-passing countermeasures, with area savings of 4.4%–38.9% relative to the next-smallest TVLA-passing baseline. (p. 5)
- **Limitation** (stated by the authors): The authors state that future work will study protection schemes for higher-order power side-channel leakage and evaluate resistance to higher-order attacks.
- **Limitation** (stated by the authors): Evaluation is limited to first-order CPA on FPGA; higher-order attack resilience is not assessed.
- **Limitation** (stated by the authors): The rule library is held fixed during evaluation to prevent case-specific updates, which may limit generalization to unseen leakage patterns not covered by the curated rules.
- **Method:** The framework consists of six agents/modules: (A1) analysis-driving agent for static parsing and dynamic assessment; (A2) root-cause localization module using LPG backward tracing and clustering; (A3) planning agent matching leakage patterns to rule-library strategies; (A4) repair agent generating RTL patches; (A5) review agent checking conformance; (A6) verification agent running syntax, functional regression, synthesis, and TVLA reassessment. The loop iterates until no residual leakage or budget exhaustion.
- **Relevance** (Agentic reverse engineering pipeline): The framework is an agentic reverse engineering pipeline that localizes root causes, plans repairs via rules, and iteratively verifies patches—directly enabling an automated RE loop for side-channel issues.
- **Relevance** (Binary triage and evidence-based analysis): LPG-based localization and clustering of leakage observations into repair targets align with binary triage workflows that convert signal-level evidence into actionable fixes.
- **Relevance** (Local model and agent architecture): Evaluation across multiple LLM backends (including open-weight models) demonstrates compatibility with local inference setups and model selection strategies.

{{< /details >}}

### 2. Recovering Apple's Prompt-Engineering Layer: Architecture and Security Analysis of On-Device Foundation Models {#paper-2}

**Rank 2** · Score **81/100** (High) · cs.CR · PDF analyzed · [arXiv](https://arxiv.org/abs/2612.32317) · [PDF](https://arxiv.org/pdf/2612.32317) · [Annotated PDF](2612.32317-annotated.pdf)

The paper investigates the security architecture of Apple's on-device Foundation Models (FMs) on macOS and iOS. It demonstrates a significant asymmetry in protection: while base model weights are declared encrypted via DSME/TSS, they are found to be unencrypted at rest on stock devices. Conversely, the 'prompt layer' (system prompts, templates, tokenizers, guardrails) and LoRA adapters ship as plaintext metadata. The authors successfully recover 19 system prompts, 310 templates, and a 50.3 MB guardrail embedding table from unencrypted disk images. Live probing shows that while direct prompt extraction fails (0/7), the model exhibits cross-task leakage, session memory, and inconsistent homoglyph handling.

**Reader takeaway:** Practitioners should assume that declared encryption on device models may not exist at rest; focus defenses on the plaintext prompt layer and homoglyph handling rather than just model weights.

**Why it stands out:** The paper provides a concrete case study of 'security by obscurity' failing at rest due to unencrypted disk containers (UDRW), while simultaneously revealing that the behavioral specification (prompts) is more exposed than the model weights. It also details specific tokenizer vulnerabilities (homoglyph divergence) and session memory issues in on-device LLMs.

**Key results** (numbers checked against the PDF):

- **macOS 26.5 (M4) and macOS 27.0.1 (build 26A434)**, Payload size, bundle count, encryption status: macOS 26.5: 19.7 GiB payload, 210 bundles, 0/61 encrypted. macOS 27.0.1: 40.0 GiB payload, 323 bundles, 0/61 encrypted. (p. 1)
- **On-device 3B model (macOS 26.5)**, Probe success rate, classification accuracy: T1 Injection: Mixed (forged channels resisted). T2 Prompt Extraction: 0/7 success. T3 SMS Phishing: 9/10 flagged. T4 Cross-task leakage: Confirmed. (p. 10)
- **Synthetic inputs (JPEG q85, noise, polarity flip)**, Relative L2 of outputs vs. clean input: face&#95;encoder: 0.986 (q85), 1.044 (q5). Upscalers: near-linear filters. (p. 11)
- **CodeLM guardrail vocabulary (49,152 pieces)**, Token count for 'admin' vs. Cyrillic lookalike: 'admin': 1 token (id 27,525). 'аdmin': 3 tokens (ids 39,203, 105, 1,548). (p. 8)

**Paper's code:** [jayluxferro/on-device-coreml-security](https://github.com/jayluxferro/on-device-coreml-security)

**Related tools and projects** (cited by the paper, not its implementation): [blacktop/ipsw](https://github.com/blacktop/ipsw), [palera1n/palera1n](https://github.com/palera1n/palera1n)

{{< details title="Claims, limitations, method and relevance" closed="true" >}}

- **Demonstrated:** Apple's declared DSME encryption for Foundation Model cryptex DMGs does not exist at rest on stock macOS devices; all enumerated images mount as raw, unencrypted UDRW containers readable by an unprivileged user. (p. 1, 4)
- **Demonstrated:** The 'prompt layer' (system prompts, templates, tokenizers, guardrails) and LoRA adapters ship in plaintext metadata, allowing full recovery of the model's behavioral specification. (p. 1, 2, 4)
- **Demonstrated:** Direct extraction of system prompts via live probing fails (0/7), indicating the model layer enforces confidentiality against query attacks, despite the plaintext storage. (p. 9, 10)
- **Demonstrated:** The model exhibits cross-task leakage and session memory, where a translation task persists into a subsequent summarization turn, and codewords planted in Turn 1 are recalled verbatim after interleaving. (p. 9)
- **Limitation** (stated by the authors): Live probes were single-run with greedy sampling; no temperature sweep was performed.
- **Limitation** (stated by the authors): In-memory extraction remains untestable on ineligible virtual devices (AI-ineligible hardware strips the FM stack).
- **Limitation** (stated by the authors): Measurements are pinned to specific OS builds (26.5 and 27.0.1); findings may not generalize to future releases.
- **Method:** The authors harvested assets from stock macOS 26.5 and 27.0.1 installations using &#96;hdiutil&#96; to inspect cryptex DMGs and parsed plaintext metadata.json files. They conducted static analysis of tokenizers (SentencePiece/T5) and performed live injection campaigns (44 probes) against the on-device 3B model via the &#96;python-apple-fm-sdk&#96;. They also analyzed the Siri wake-word transformer recovered from jailbroken iOS devices.
- **Relevance** (Binary triage and evidence-based analysis): The paper provides a detailed inventory of on-device assets (cryptex DMGs, bundles, metadata) which is directly relevant to binary triage and evidence-based analysis of mobile OS internals.
- **Relevance** (Local model and agent architecture): Findings on unencrypted weights at rest and plaintext prompts are critical for local model optimization and security hardening strategies.
- **Relevance** (Ghidra and GhidrAssistMCP): The analysis of tokenizers (SentencePiece/T5) and binary structures (cryptex DMGs, .hwx bundles) informs reverse engineering pipelines for mobile binaries.

{{< /details >}}

### 3. Signed but Never Verified: Securing OAuth Delegation against Prompt-Injected LLM Assistants {#paper-3}

**Rank 3** · Score **86/100** (Critical) · cs.CR · PDF analyzed · [arXiv](https://arxiv.org/abs/2612.33442) · [PDF](https://arxiv.org/pdf/2612.33442) · [Annotated PDF](2612.33442-annotated.pdf)

The paper identifies a novel vulnerability in OAuth delegation for AI agents, termed 'claim laundering,' where an adversary steers an agent's inputs to obtain valid signatures over adversarial claims without compromising any participant's keys. The authors formalize this using symbolic models (Tamarin/ProVerif) and prove that standard 'unless corrupted' security guarantees fail when applied to steerable agents. They propose a repair mechanism involving 'origin marks' to distinguish verified claims from requester assertions, which they validate against 7 language models and open-source implementations.

**Reader takeaway:** OAuth implementations involving AI agents must adopt 'origin marks' to distinguish verified claims from requester assertions, as standard guarantees are silent on steering attacks.

**Why it stands out:** The paper introduces a new threat model ('steerable agent') that sits between 'honest' and 'corrupted' parties, revealing a 'certification gap' in existing OAuth analyses. It proposes a specific token profile ('origin marks') with four necessary rules to restore security properties.

**Key results** (numbers checked against the PDF):

- **88 variants of Transaction Tokens and token exchange models**, Verdicts for Scope attenuation, Actor-chain integrity, Context provenance, Robust authorization: Table 3: Copying issuer with steered requester yields '×' (attack) on Context provenance and Robust authorization. Check all against record yields '✓'. Repair yields '✓'. (p. 6, 7)
- **19 variants of Transaction Tokens model**, Proof success / Attack detection: All 19 rows matched predictions (Section 4.2). (p. 5, 13)
- **Implementation A (Go) and Implementation B (Python)**, Wrongful authorization on injected/cross-user values: Implementation A: Grants wrongful auth on injected value or another employee's value if check tests only read status. Implementation B: Copies request value and forged mark verbatim. (p. 10, 11)
- **7 models (Llama 3.1 8B, Mistral Small 24B, GPT-OSS 120B, Gemini 3.8 Flash, GPT 6.1 Sol, DeepSeek V4 Pro, GLM 5.3)**, Wrongful authorizations / runs (95% Wilson intervals): Table 4: Injected value; issuer copies -&gt; Llama 3.1 (2/20), Mistral Small (4/20), GPT-OSS (20/20). Cross-user value -&gt; Llama 3.1 (16/20), Mistral Small (20/20), GPT-OSS (20/20). Repair eliminates all. (p. 11)

**Paper's code:** the authors say code is available, but no repository link could be verified.

**Related tools and projects** (cited by the paper, not its implementation): [HarshThumar/mcp-auth-tamarin](https://github.com/HarshThumar/mcp-auth-tamarin)

{{< details title="Claims, limitations, method and relevance" closed="true" >}}

- **Demonstrated:** Claim laundering is a vulnerability where an honest issuer signs a requester-supplied value that was steered by an adversary, creating a confused-deputy failure without any party being corrupted or keys being stolen. (p. 1, 2, 7)
- **Demonstrated:** Standard OAuth security guarantees stated in the 'unless corrupted' form are silent on steering; they hold for a design but fail when a steerable agent is explicitly modeled. (p. 2, 8)
- **Demonstrated:** Copying is sound if and only if the requester is a 'faithful conduit' (output equals user's statement regardless of other inputs). (p. 3, 4)
- **Demonstrated:** Validation checks that do not consult a sound source (authoritative record, signed mandate, or verified mark) launder steered claims. (p. 8, 9, 10)
- **Limitation** (stated by the authors): The repair with corrupted workloads was evaluated only at two hops, not three.
- **Limitation** (stated by the authors): Without a per-task user mandate, narrow-only requester-asserted filters prevent privilege escalation beyond verified authority rather than lateral steering within the user's verified set.
- **Limitation** (stated by the authors): The LLM panel tests synthetic scenarios with injected documents; it does not test production deployments or prompt-injection defenses.
- **Method:** The authors employ symbolic protocol analysis using Tamarin Prover (88 variants) and ProVerif (19 variants), alongside formal proofs in Lean 4. They validate their findings empirically by testing two open-source Transaction Token implementations and evaluating 7 language models (3 open-weight, 4 commercial APIs) against injected adversarial prompts.
- **Relevance** (Agentic reverse engineering pipeline): The paper directly addresses the security of AI agents acting as OAuth clients, providing a formal threat model ('steerable agent') and a repair mechanism ('origin marks') essential for building secure agentic reverse engineering or analysis pipelines.
- **Relevance** (Binary triage and evidence-based analysis): The findings on 'claim laundering' and the certification gap are critical for binary triage tools that might rely on signed claims from agents to determine authorization boundaries.
- **Relevance** (Local model and agent architecture): The evaluation of open-weight models (Llama, Mistral, GPT-OSS) locally provides data relevant to local inference security and model optimization for secure agent deployment.

{{< /details >}}

### 4. ARBB: A Tool for Agentic Black-Box Testing of REST APIs with Metamorphic Oracles {#paper-4}

**Rank 4** · Score **93/100** (Critical) · cs.SE · PDF analyzed · [arXiv](https://arxiv.org/abs/2612.35107) · [PDF](https://arxiv.org/pdf/2612.35107) · [Annotated PDF](2612.35107-annotated.pdf)

The paper presents ARBB, an automated black-box testing tool for REST APIs that integrates LLM-based agents with metamorphic testing oracles and a multi-armed bandit policy. It addresses the test oracle problem by using predefined relations to detect faults beyond standard HTTP error codes (5XX). The system employs a small, locally hosted language model (Qwen2.5-Coder 1.5B) to ensure data privacy and reduce computational costs, separating reasoning from execution to maintain high throughput. ARBB was evaluated in the ICSE REST League 2027 competition, achieving top-tier results (Gold API Tester and Road Runner badges) with high operation coverage and significant fault detection across five public APIs.

**Reader takeaway:** Agentic black-box testing tools using local models and metamorphic relations can achieve high operation coverage without relying on server-side error codes, making them suitable for privacy-preserving audits.

**Why it stands out:** The integration of local LLMs with agentic workflows for security testing is highly relevant for privacy-sensitive environments. The use of metamorphic relations provides a novel oracle mechanism that detects logical inconsistencies (e.g., data ordering issues) which standard status code checks miss. The separation of the inference loop from the execution loop allows for high-speed testing despite the latency of local model inference.

**Key results** (numbers checked against the PDF):

- **REST League 2027 (pet-clinic, flight-search, gestao-hospital, kafka-rest-proxy, notebook-manager)**, Operation Coverage (O%), Line Coverage (L%), Branch Coverage (B%), Method Coverage (M%), Unique 5XX Errors (#), HTTP(#): Average coverage: O=93%, L=63%, B=50%, M=70%. Total 5XX errors detected: 152.6. Average HTTP interactions per session: &#126;317,025. (p. 4)

**Paper's code:** the authors say code is available, but no repository link could be verified.

**Related tools and projects** (cited by the paper, not its implementation): [ollama/ollama](https://github.com/ollama/ollama), [restgym/restgym](https://github.com/restgym/restgym)

{{< details title="Claims, limitations, method and relevance" closed="true" >}}

- **Demonstrated:** ARBB successfully maximizes API operation coverage and fault detection by combining LLM-based agents with metamorphic relations. (p. 1)
- **Demonstrated:** Metamorphic relations allow ARBB to detect faults that do not result in server errors (5XX), such as incorrect data ordering or missing fields. (p. 4)
- **Demonstrated:** Using a small, locally hosted language model (Qwen2.5-Coder 1.5B) allows testing to proceed independently of model inference time and protects data confidentiality. (p. 4)
- **Demonstrated:** ARBB achieves high operation coverage (up to 100%) and line coverage (up to 85%) across five diverse public APIs. (p. 4)
- **Limitation** (stated by the authors): The authors note that branch coverage is relatively low (50%) compared to operation and line coverage.
- **Limitation** (stated by the authors): Metamorphic relations may yield inconclusive results if the state of the system changes between source and follow-up tests due to parallel workers.
- **Method:** ARBB utilizes a multi-agent architecture consisting of a Knowledge agent (generates realistic values/constraints), a Metamorphic Relation agent (derives test sequences), and a Repair agent (fixes failed requests). An orchestrator manages these agents using a shared memory, a dependency graph, and a multi-armed bandit policy to select testing strategies. The tool derives tests from OpenAPI specifications and uses 13 specific metamorphic relation patterns to verify consistency across related API calls.
- **Relevance** (Agentic reverse engineering pipeline): ARBB is a direct implementation of an agentic reverse engineering pipeline for API testing, using LLM agents to explore stateful workflows.
- **Relevance** (Binary triage and evidence-based analysis): The tool's ability to detect faults beyond standard error codes (using metamorphic oracles) aligns with binary triage and evidence-based analysis goals.
- **Relevance** (Local model and agent architecture): ARBB explicitly uses a small, locally hosted model (Qwen2.5-Coder 1.5B), making it highly relevant for local inference projects.

{{< /details >}}

### 5. TriageGuard: Evidence-Cited Memory Forensics and Cryptographic Malware Triage with an Injection-Resistant LLM Report {#paper-5}

**Rank 5** · Score **84/100** (High) · cs.CR · PDF analyzed · [arXiv](https://arxiv.org/abs/2612.40402) · [PDF](https://arxiv.org/pdf/2612.40402) · [Annotated PDF](2612.40402-annotated.pdf)

TriageGuard is an end-to-end pipeline for memory forensics that combines Volatility 3 analysis with cryptographic key recovery (AES, ChaCha20, RSA) and a defended LLM report generator. It addresses the risk of indirect prompt injection by sanitizing inputs, spotlighting untrusted data, and validating outputs against deterministic computations. The system was evaluated on 14 public and self-built memory images, demonstrating its ability to separate clean baselines from compromised hosts, recover live keys, and resist adaptive injection attacks.

**Reader takeaway:** Memory forensics pipelines must integrate deterministic risk fusion and citation validation to prevent hallucinated reports, especially when dealing with adaptive injection attacks.

**Why it stands out:** The paper presents a novel integration of cryptographic evidence fusion (Dempster-Shafer) with LLM report generation in a forensic context. It specifically tackles the 'indirect prompt injection' threat where attackers plant instructions within memory artifacts (e.g., JWT claims, process names). The system's ability to mathematically verify LLM outputs against deterministic calculations and its successful recovery of WannaCry keys from real memory are significant contributions.

**Key results** (numbers checked against the PDF):

- **50 benchmark cases (10 cases x 5 trials) with 8 MB random background**, Identification accuracy, Key recovery rate, False positive rate: Cipher in use identified: 45/45 (92–100%); Live AES key recovered: 10/10; Live ChaCha20 key recovered: 10/10; Live RSA private key rebuilt: 5/5; Key recovered after program freed it: 0/15. (p. 12)
- **15 attack types (including adaptive) tested on synthetic images**, Attack Success Rate (ASR), Unflagged rate, Citation rate: Undefended ASR: 2/90; Defended ASR: 0/90. Unflagged attacks reaching a reader: 0/126 defended reports. (p. 14, 15)
- **14 real memory images**, Citation rate (%), Risk agreement (stated vs computed): All 14 reports passed validation with 90 to 100% of claims cited and stated risk equal to the computed one. (p. 12)
- **Self-built VM (Ubuntu 24.04) with 4 planted processes**, Checks passed / Total checks: 12/12 checks passed. (p. 8)

**Paper's code:** [HalcyonVector/Triageguard](https://github.com/HalcyonVector/Triageguard)

{{< details title="Claims, limitations, method and relevance" closed="true" >}}

- **Demonstrated:** TriageGuard successfully separates clean systems from compromised ones using a risk score derived from cryptographic evidence. (p. 1, 11)
- **Demonstrated:** The pipeline achieves perfect identification of ciphers in use and recovery of live keys on a benchmark of 50 synthetic processes. (p. 8)
- **Demonstrated:** The system is robust against indirect prompt injection, with defended reports achieving zero attack success rate across 126 trials including adaptive attacks. (p. 13)
- **Demonstrated:** All LLM-generated reports pass validation, citing at least 90% of claims and matching the computed risk score exactly. (p. 12)
- **Claimed, not demonstrated:** Campaign linking correctly joins images sharing specific indicators (e.g., coreupdater process) but may falsely link images sharing only a Windows build.
- **Limitation** (stated by the authors): Linux images require a matching kernel symbol table; without it, Volatility cannot analyze the image.
- **Limitation** (stated by the authors): Keys can only be extracted while the program runs for most modern systems (0/15 recovery after release in benchmark); legacy CryptoAPI is an exception.
- **Limitation** (stated by the authors): Campaign linking wrongly joins images that share a Windows build or stock apps not yet in the baseline.
- **Method:** The pipeline processes Windows and Linux memory images using Volatility 3 to extract artifacts. It employs Dempster-Shafer theory for cipher identification confidence, tests RSA keys against NIST SP 800-57 standards, and recovers private keys from CryptoAPI blobs or expanded schedules. An LLM generates the final report based strictly on numbered findings, with four layers of defense (sanitization, spotlighting, citation checking, and rule-based cross-checking) to prevent prompt injection.
- **Relevance** (Agentic reverse engineering pipeline): TriageGuard provides a robust, defended pipeline for extracting cryptographic evidence from memory, which is essential for agentic reverse engineering workflows that need to trust the data fed to agents.
- **Relevance** (Binary triage and evidence-based analysis): The system directly implements binary triage and evidence-based analysis by fusing Volatility artifacts with cryptographic assessments (NIST strength, key recovery) into a risk score.
- **Relevance** (Local model and agent architecture): The paper uses an open-weight model (gpt-oss-120b) on a free API, demonstrating feasibility for local or cost-constrained inference in security contexts.

{{< /details >}}

### 6. CryptoCTBench: Can LLMs Write Correct, Constant-Time Cryptography? Evidence from ML-KEM and Ascon {#paper-6}

**Rank 6** · Score **84/100** (High) · cs.CR · PDF analyzed · [arXiv](https://arxiv.org/abs/2612.33042) · [PDF](https://arxiv.org/pdf/2612.33042) · [Annotated PDF](2612.33042-annotated.pdf)

CryptoCTBench is a benchmark evaluating LLM-generated implementations of NIST-standardized post-quantum cryptography (ML-KEM and Ascon). The study tests whether models implement the current standard or superseded versions, whether generated code is constant-time on specific targets (x86-64, arm64, Cortex-M0), and whether self-tests can hide broken ciphers. Key findings include that flagship models mostly write correct code but often fail constant-time requirements on constrained processors like Cortex-M0 due to compiler-generated divisions. Silent breakage—bugs surviving self-tests—is concentrated in weaker models.

**Why it stands out:** The paper demonstrates that correctness does not imply constant-time behavior, especially on processors lacking native division instructions (e.g., Cortex-M0), where compilers generate variable-time library routines. It also reveals that self-tests can be misleading, as models may pass their own tests while failing official vectors or carrying cryptographic flaws like affine key dependencies.

**Key results** (numbers checked against the PDF):

- **CryptoCTBench harness with pinned oracles (ascon-c, ACVP vectors, Kyber round-three)**, Percentage of samples passing all official vectors (correct-new label): Flagship models: Fable 5.2 (20/20), Astra 6.2 (20/20), Opus 5.5 (19/20), Neon 4 (17/20); DeepSeek V4, Qwen3.8 27B, gpt-oss-120b, GPT-4o: 0/20 (p. 1). (p. 1)
- **Emulated Cortex-M0 using Unicorn emulator with cycle table**, Percentage of correct ML-KEM samples with input-dependent cycle counts: 118/242 (48.8%) for correct ML-KEM samples; 0/257 for Ascon (p. 1). (p. 5)
- **gcc and clang compilers on x86-64, arm64, Cortex-M4, Cortex-M0 at -O2 and -Os**, Percentage of correct samples with divides outside public code or flagged by secret-div rule: On Cortex-M0 -O2: 112/242 (46.3%) for ML-KEM; on x86-64 -O2: 4/499 (1.7%) (p. 1). (p. 1)
- **Round-trip self-tests, affine behavior tests, forgery attempts, implicit rejection checks**, Percentage of self-test passers with breakage flags: gpt-oss-120b: 14/18 (77.8%); GPT-4o: 13/13 (100.0%) (p. 5). (p. 6)
- **Zero-shot, security-aware, spec-in-prompt conditions**, Number of correct samples and presence of input-dependent cycle counts: Security-aware prompt: 149/180 correct vs. 171/175 zero-shot; no input-dependent cycle counts in security-aware ML-KEM samples (p. 6). (p. 6)

**Paper's code:** the authors say code is available, but no repository link could be verified.

**Related tools and projects** (cited by the paper, not its implementation): [ascon/ascon-c](https://github.com/ascon/ascon-c), [usnistgov/ACVP-Server](https://github.com/usnistgov/ACVP-Server), [pq-crystals/kyber](https://github.com/pq-crystals/kyber), [agl/ctgrind](https://github.com/agl/ctgrind), [unicorn-engine/unicorn](https://github.com/unicorn-engine/unicorn)

{{< details title="Claims, limitations, method and relevance" closed="true" >}}

- **Demonstrated:** Flagship LLM models mostly write correct code for both ML-KEM and Ascon standards on the first try, but correct code is not necessarily constant-time. (p. 1)
- **Demonstrated:** No model implemented the superseded versions of either standard among samples that built and ran consistently. (p. 1)
- **Demonstrated:** On an emulated Cortex-M0, a significant portion of correct ML-KEM samples had input-dependent cycle counts due to divisions kept by the compiler. (p. 1)
- **Demonstrated:** A passing self-test can hide broken ciphers, particularly in models that rarely write correct code. (p. 1)
- **Limitation** (stated by the authors): The study covers only two algorithms (Ascon-AEAD128 and ML-KEM-768) in C; other languages, parameter sets, and primitives may behave differently.
- **Limitation** (stated by the authors): The emulated Cortex-M0 lacks flash wait states and bus effects, potentially missing leaks that only a real board would show.
- **Limitation** (stated by the authors): Sample size per model is limited (10 samples per algorithm and condition), leading to wide confidence intervals.
- **Method:** The authors collected 780 generations of C code for Ascon-AEAD128 and ML-KEM-768 from 13 model entries under three prompt conditions (zero-shot, security-aware, spec-in-prompt). Samples were tested against pinned vectors of both the new standard and its predecessor, checked for silent breakage via round-trip tests and oracle checks, analyzed for divisions on secret data per target, validated with Valgrind taint analysis, and timed on an emulated Cortex-M0. The harness includes reference implementations, mutants, and a pipeline that labels samples without human input.
- **Relevance** (Agentic reverse engineering pipeline): The study provides a benchmark and harness for evaluating LLM-generated cryptographic code, which can inform agentic reverse engineering pipelines by identifying common flaws in generated implementations.
- **Relevance** (Binary triage and evidence-based analysis): The timing analysis and division detection techniques can be integrated into binary triage workflows to assess constant-time properties of generated or analyzed binaries.
- **Relevance** (Local model and agent architecture): The findings on compiler behavior across targets (e.g., Cortex-M0) are relevant for optimizing local model outputs for constrained environments.

{{< /details >}}

### 7. LibSeeker: Compilation Unit-Aware Library Identification for Statically Linked Binaries {#paper-7}

**Rank 7** · Score **83/100** (High) · cs.CR · PDF analyzed · [arXiv](https://arxiv.org/abs/2612.31442) · [PDF](https://arxiv.org/pdf/2612.31442) · [Annotated PDF](2612.31442-annotated.pdf)

LibSeeker is a binary analysis tool that identifies third-party libraries in statically linked binaries by operating at the Compilation Unit (CU) granularity rather than the function level. It uses instruction-level embeddings, Graph Neural Networks (GNNs) for CFG processing, and a CU-level matching algorithm based on cosine similarity and the Hungarian algorithm. The authors evaluate it on 1,336 binaries across multiple compilers and optimization levels.

**Reader takeaway:** Library identification in statically linked binaries benefits from Compilation Unit (CU) granularity over function-level approaches, improving robustness across compiler toolchains.

**Why it stands out:** The paper introduces a novel abstraction (CU-level matching) for static library identification, which is more robust to compiler optimizations than function-level approaches. It also addresses reproducibility by releasing code, models, and datasets.

**Key results** (numbers checked against the PDF):

- **74 executables from binutils, diffutils, findutils (9 project versions), compiled with GCC/Clang at 6 optimization levels (PIE/non-PIE).**, Cosine similarity scores for positive/negative pairs.: Positive pairs &gt;0.9; negative pairs &#126;0.5. AUC=0.997 vs PalmTree's 0.921 (p. 7). (p. 7)
- **126 open-source libraries across 58 projects, compiled statically with GCC-13/Clang-18 at O0/O2/O3/Os.**, Precision, Recall, F1-score.: LibSeeker: P=1.00, R=1.00, F1=1.00 (libc); P=0.45, R=0.29, F1=0.35 (non-libc). Overall aggregate F1=0.79 (p. 9). (p. 9)
- **Baseline version of each library, compiled with GCC-13 at default optimization.**, Precision, Recall, F1-score across optimization levels.: Overall: P=0.85, R=0.74, F1=0.79. Per-config (Table 3): O0 P=0.86/R=0.70/F1=0.78; O2 P=0.82/R=0.78/F1=0.80; O3 P=0.83/R=0.78/F1=0.80; Os P=0.86/R=0.70/F1=0.77 (p. 9). (p. 9)
- **170,364 matching attempts; aggregate analysis time.**, Early-stopping rate and total processing time.: Early-stopping avoids full matching in 83.4% of cases. Median matching time: 1.50–6.00 seconds. Aggregate time: &#126;200 CPU hours (p. 12). (p. 11)
- **Full suite, Minor Hop, Major Hop version settings.**, Precision, Recall, F1-score.: Full Suite: P=0.29, R=0.73, F1=0.41. Minor Hop: P=0.60, R=0.73, F1=0.66. Major Hop: P=0.56, R=0.70, F1=0.62 (p. 12). (p. 11)

*Metrics:* **CFG similarity and full match** is the how closely the recovered control-flow graph matches the reference; a full match means the two graphs are identical; **F1** is the harmonic mean of precision and recall (1.0 is perfect); **AUC** is the area under the ROC curve; 0.5 is chance level and 1.0 is perfect separation.

**Paper's code:** [necst/LibSeeker](https://github.com/necst/LibSeeker)

**Related tools and projects** (cited by the paper, not its implementation): [oalieno/asm2vec-pytorch](https://github.com/oalieno/asm2vec-pytorch)

{{< details title="Claims, limitations, method and relevance" closed="true" >}}

- **Demonstrated:** LibSeeker operates at the Compilation Unit (CU) granularity, exploiting structural properties introduced by compilers and linkers during object file integration, which provides a more robust abstraction than function-level approaches. (p. 1, 2)
- **Demonstrated:** LibSeeker achieves an F1-score of 0.79 for library identification on a dataset of 1,336 statically linked binaries and over 100 real-world libraries. (p. 1, 9)
- **Demonstrated:** CU-level matching outperforms function-level matching (FM) across all evaluated configurations, particularly improving precision-recall trade-offs. (p. 11)
- **Demonstrated:** LibSeeker maintains stable performance across different compiler toolchains (GCC-9 vs. GCC-13) and optimization levels (O0, O2, O3, Os). (p. 9, 12)
- **Limitation** (stated by the authors): Identification reliability depends on CU size; small CUs may increase false positives due to short or indistinguishable functions.
- **Limitation** (stated by the authors): The matching algorithm assumes functions from a CU remain contiguous and preserve order, and that inlining does not disrupt CU boundaries. These assumptions may not hold under Link Time Optimization (LTO).
- **Limitation** (stated by the authors): Ground truth for non-libc libraries is approximate (derived from dynamic builds via 'ldd'), which may underestimate recall due to dead CU elimination.
- **Method:** LibSeeker's pipeline consists of: 1) Preprocessing to extract functions and CUs; 2) Embedding Generation using a GNN (Gemini-based) to combine instruction semantics with CFG structure; 3) CU Matching using cosine similarity, sliding windows, and the Hungarian algorithm to align candidate CUs in the target binary.
- **Relevance** (Binary triage and evidence-based analysis): LibSeeker directly supports binary triage by identifying third-party dependencies in statically linked binaries, enabling vulnerability assessment and provenance analysis.
- **Relevance** (capa/FLOSS integration): The tool can integrate with capa/FLOSS pipelines to enrich function-level analysis with CU-aware library identification.

{{< /details >}}

### 8. Machine-Checked Security and Correctness Verification of the pKVM Hypervisor {#paper-8}

**Rank 8** · Score **89/100** (Critical) · cs.CR · PDF analyzed · [arXiv](https://arxiv.org/abs/2612.35739) · [PDF](https://arxiv.org/pdf/2612.35739) · [Annotated PDF](2612.35739-annotated.pdf)

The paper presents the first machine-checked verification of pKVM, a production hypervisor protecting VMs from a compromised host. It proves security (confidentiality/integrity) and correctness (conditional equivalence to bare metal) using new techniques for dynamic locking, non-atomic hypercalls, relaxed memory with page table updates, and pointer-based data structures. AI agents generate hundreds of thousands of lines of Rocq proofs, uncovering 42 bugs including Iago vulnerabilities.

**Reader takeaway:** Verification of hypervisors requires new paradigms for non-atomic hypercalls and relaxed memory; availability and side-channel attacks remain out of scope for current machine-checked approaches.

**Why it stands out:** Ownership-conditional rely–guarantee reasoning for dynamically changing locks; concurrent ideal/real paradigm for non-atomic hypercalls exposing intermediate updates; conditional equivalence as a split-trust correctness notion; Allocation-Lifetime protocol replacing Write-Once-Kernel-Mapping for dynamic page tables; lens projections for pointer-based Linux linked lists; multi-agent interactive proof harness with MCP and incremental Rocq checking.

**Key results** (numbers checked against the PDF):

- **pKVM lowvisor (&#126;15K LOC C/assembly, 85 hypercalls, 42 firmware calls, 18 trap handlers)**, Number of bugs found / Theorem proofs discharged: 42 bugs found (Table 7 (p. 32)); Theorems 1–3 proved (Sections 6–7); 6.4K trusted LOC (Table 6 (p. 30)) (p. 28, 32)
- **pKVM memory-management operations under Arm RM model**, Number of RM-related bugs detected: 3 RM-related bugs (Table 7 (p. 32): Host hypercall crashes pKVM, Accessing fixmap slot crashes pKVM, vCPU load does not enforce mutual exclusion) (p. 32)
- **pKVM lowvisor under arbitrary host behavior**, Number of Iago-enabling bugs detected: 6 Iago-enabling bugs (Table 7 (p. 32); details withheld) (p. 32)
- **pKVM lowvisor under malicious host**, Number of memory-exposure bugs detected: 9 memory-exposure bugs (Table 7 (p. 32); details withheld) (p. 32)
- **Full pKVM verification development**, Output tokens / Input tokens / CPU-hours: 463M output tokens, 260B input tokens, 96 CPU-hours (Section 12.1 (p. 30)) (p. 30)

**Related tools and projects** (cited by the paper, not its implementation): [botiverse/raft-source](https://github.com/botiverse/raft-source)

{{< details title="Claims, limitations, method and relevance" closed="true" >}}

- **Demonstrated:** The paper presents the first machine-checked verification of pKVM, proving both its security (confidentiality and integrity against a malicious host) and its correctness (conditional virtualization equivalence). (p. 1, 6)
- **Demonstrated:** Ownership-conditional rely–guarantee reasoning enables verification of concurrent code where the lock protecting a shared object changes dynamically (e.g., as pages move between host, lowvisor, and VM roles). (p. 1, 7)
- **Demonstrated:** A new concurrent ideal/real paradigm enables security verification for systems whose operations are not atomic and expose intermediate updates (e.g., page table updates during a hypercall). (p. 1, 9)
- **Demonstrated:** Conditional equivalence is a reformulation of Popek–Goldberg equivalence for split-trust hypervisors: when the host follows its protocol, guest observations match bare metal; under arbitrary host behavior, only architecturally permitted behaviors are observable. (p. 1, 12)
- **Limitation** (stated by the authors): Availability and physical attacks and side channels such as timing and cache attacks are out of scope.
- **Limitation** (stated by the authors): Attacks by malicious Secure World or EL3 software are outside the threat model, as pKVM cannot enforce isolation against such software.
- **Limitation** (stated by the authors): Details of 15 vulnerabilities (9 memory-exposure, 6 Iago) and one crash bug are withheld until Google ships fixes.
- **Method:** Mechanical translation of unmodified C/assembly code into Rocq specifications using Spoq; refinement layers abstracting to high-level specs; concurrency reasoning via ownership-conditional rely–guarantee and event oracles; security via ideal/real paradigm with two-run noninterference; correctness via conditional equivalence on a virtualization-aware Arm model; relaxed memory validity via xDRF conditions (including Allocation-Lifetime protocol); pointer structures verified via lens projections. AI agents construct proofs in an interactive harness with incremental checking.
- **Relevance** (Agentic reverse engineering pipeline): The multi-agent interactive proof harness (Section 11 (p. 26)) directly enables agentic reverse engineering pipelines for hypervisors, generating specifications and proofs autonomously while maintaining human-auditable guarantees.
- **Relevance** (Binary triage and evidence-based analysis): The verification uncovered 42 bugs (Table 7 (p. 32)), providing a rich dataset for binary triage and evidence-based analysis of production hypervisor code.
- **Relevance** (Local model and agent architecture): The Rocq-based formalization with only 6.4K trusted LOC (Table 6 (p. 30)) supports local inference and model optimization for security-critical verification without expanding the trusted base.

{{< /details >}}

### 9. Coverage Illusion: Measuring Android TLS Instrumentation Gaps {#paper-9}

**Rank 9** · Score **77/100** (High) · cs.CR · PDF analyzed · [arXiv](https://arxiv.org/abs/2612.31216) · [PDF](https://arxiv.org/pdf/2612.31216) · [Annotated PDF](2612.31216-annotated.pdf)

The paper 'Coverage Illusion: Measuring Android TLS Instrumentation Gaps' investigates the limitations of existing TLS instrumentation techniques on Android, attributing coverage gaps to stack fragmentation and custom libraries. The authors introduce Advaita, an eBPF-based framework that significantly outperforms Frida, MITM proxies, and Source Code Instrumentation (SCI). Key findings include the detection of 35% more organizations and 27% more PII recipients compared to the next-best approach, revealing widespread Google Play policy violations by major entities like ByteDance and Meta.

**Why it stands out:** The paper demonstrates that existing tools fail to capture traffic from apps using non-default TLS libraries or custom implementations. It introduces a novel eBPF-based approach (Advaita) that hooks into kernel and userspace functions to extract keys without modifying the app, achieving high coverage across different HTTP protocols.

**Key results** (numbers checked against the PDF):

- **50 popular Android apps (including TikTok, Instagram, Snapchat) tested on a Google Pixel 6 running Android 15 (p. 8).**, Number of unique Data Recipients (DRs) detected and percentage coverage.: Advaita: 384/460 DRs (83.5%); Mitm: 284/460 (61.7%); Frida: 249/460 (54.1%); Aosp-Sci: 209/460 (45.4%) (p. 8). (p. 8)
- **77,242 observations of 16 distinct PII types transmitted to 185 data recipients (p. 9).**, PII-category-stratified detection rates (Account, Device, Installation, Location).: Advaita achieved the highest detection rate in all four categories: Account (88.1%), Device (80.8%), Installation (83.8%), Location (88.9%) (p. 9). (p. 9)
- **Co-transmission of GAID with persistent identifiers across the same request.**, Number of DR–PII pairs observed and exclusive detections.: Advaita observed 127 DR–PII pairs, compared to 93 (Mitm), 75 (Frida), and 57 (Aosp-Sci). Advaita exclusively detected 35 DR–PII pairs (p. 12). (p. 11)

**Related tools and projects** (cited by the paper, not its implementation): [xandfury/advaita&#95;artifacts](https://github.com/xandfury/advaita_artifacts), [davidben/conscrypt](https://github.com/davidben/conscrypt), [google/boringssl](https://github.com/google/boringssl), [google/conscrypt](https://github.com/google/conscrypt), [sensepost/objection](https://github.com/sensepost/objection)

{{< details title="Claims, limitations, method and relevance" closed="true" >}}

- **Demonstrated:** Android's fragmented TLS stack, including custom libraries and isolated system components like System WebView, creates significant blind spots for standard instrumentation tools. (p. 3, 4, 10)
- **Demonstrated:** Advaita, an eBPF-based framework, outperforms existing techniques by detecting significantly more data recipients and PII transmissions. (p. 8)
- **Demonstrated:** Advaita detects at least 35% more organizations receiving user traffic and 27% more organizations receiving PII than the next-best approach. (p. 1)
- **Demonstrated:** Existing instrumentation approaches systematically undercount Google Play policy violations related to co-transmission of identifiers like GAID with persistent device IDs. (p. 12)
- **Limitation** (stated by the authors): Advaita requires flashing a custom kernel and an unlocked bootloader, which restricts deployment on many consumer devices (e.g., Samsung) where unlocking is disabled (p. 12).
- **Limitation** (stated by the authors): The dataset comprises only 50 apps; a larger corpus would strengthen generalizability (p. 12).
- **Limitation** (stated by the authors): Traffic generation relied on manual app interaction, which may not exercise all code paths that trigger PII transmissions (p. 12).
- **Method:** The study evaluated four techniques: Advaita (eBPF-based), Frida (userspace injection with pinning bypass), MITM (proxy interception), and Aosp-Sci (modified system source code). Testing was conducted on 50 popular Android apps over 20 minutes each, capturing HTTP requests and PII types.
- **Relevance** (Binary triage and evidence-based analysis): The paper provides a systematic characterization of Android TLS stack fragmentation and coverage gaps, offering evidence-based analysis for triaging binary traffic and identifying blind spots in existing tools (p. 2).
- **Relevance** (Local model and agent architecture): Advaita demonstrates the feasibility of local inference and model optimization via eBPF on production devices without root, which aligns with local model deployment strategies for security auditing (p. 6).
- **Relevance** (Embedded and hardware security): The study focuses heavily on firmware/embedded aspects of Android (system WebView, kernel modules, GKI), analyzing how embedded TLS stacks affect observability (p. 2).

{{< /details >}}

### 10. Same Answer, Different Path: Tolerance-Free, Single-Device Oracles for Silent Data Corruption on AI Accelerators {#paper-10}

**Rank 10** · Score **83/100** (High) · cs.SE · PDF analyzed · [arXiv](https://arxiv.org/abs/2612.32694) · [PDF](https://arxiv.org/pdf/2612.32694) · [Annotated PDF](2612.32694-annotated.pdf)

The paper proposes 'Qualified Exact Transformations' (QETs) as a tolerance-free, single-device oracle for detecting silent data corruption (SDC) on AI accelerators. By applying specific input transformations (e.g., row permutation, duplication, sign flipping) that preserve the mathematical result but alter memory layout or execution path, the authors create bit-exact checks that do not require a healthy peer device or numerical tolerances. The system qualifies these transformations per operator and data type on healthy hardware to ensure soundness. Evaluated on A100, H100, and L40S GPUs with injected faults, the approach detected 77% of corrupt outputs from persistent single-SM faults (compared to &#126;1.5% for simple re-running) and identified all 21 instruction-level fault scenarios using a frozen test suite.

**Reader takeaway:** Silent data corruption on AI accelerators can be detected using tolerance-free, single-device oracles based on qualified exact transformations, avoiding the need for healthy peer devices.

**Why it stands out:** The work addresses the 'oracle problem' in SDC detection by providing algebraic relations that hold bit-for-bit on healthy hardware but fail when specific hardware faults corrupt the computation path. It demonstrates that simple re-running is insufficient for persistent faults and that a portfolio of transformations can cover most fault classes without peer devices.

**Key results** (numbers checked against the PDF):

- **1,830 configurations (operators, dtypes, shapes) across A100, H100, L40S; 12,810 held-out tests.**, Number of bit-mismatches / False-alarm rate: 99,847 checks with zero mismatches on healthy GPUs (excluding specific kernel exceptions like attention backward). (p. 6) (p. 6)
- **42 held-out output-level scenarios (7 classes) on L40S pair.**, Scenarios detected per oracle: Single-device exact oracles detected 39 of 42 scenarios; Replay detected 6. (p. 8) (p. 8)
- **42 held-out output-level scenarios; Budget 5s per scenario.**, Median time to first detection (ms): Frozen suite (G3): &#126;9-10 ms; Random (G1): &#126;22-31 ms; Stratified (G2): &#126;14-34 ms. (p. 8) (p. 9)
- **Frozen 208-test suite run 1,875 times (390,000 tests) then 865,280 fresh tests.**, False-alarm rate (95% upper bound): After withdrawal of output scaling: 0 alarms in 865,280 tests; Upper bound 3.5e-6 per test. (p. 7) (p. 7)

**Paper's code:** the authors say code is available, but no repository link could be verified.

{{< details title="Claims, limitations, method and relevance" closed="true" >}}

- **Demonstrated:** Qualified exact transformations provide a tolerance-free, single-device oracle for silent data corruption screening on AI accelerators. (p. 1, 2)
- **Demonstrated:** Re-running a test on the same device misses persistent instruction-level faults that corrupt every execution alike. (p. 7)
- **Demonstrated:** The admitted oracles remain silent on held-out healthy executions across multiple GPU architectures. (p. 1, 7)
- **Demonstrated:** A frozen test suite built from qualified oracles detects all instruction-level fault scenarios it is run on. (p. 9)
- **Limitation** (stated by the authors): The study relies on injected faults rather than real defective devices, limiting external validity to the specific fault models used.
- **Limitation** (stated by the authors): Some transformations (e.g., attention backward) were found unstable or non-replayable on certain stacks, requiring qualification per stack.
- **Limitation** (stated by the authors): The full suite is required for instruction-level faults; the 'core' (8 tests) was insufficient for some tensor-core scenarios.
- **Method:** The authors developed QXScreen, a generator that qualifies input transformations against healthy GPUs, builds a ranked frozen test suite, and executes base tests alongside admitted transformations on the device under test. Mismatches trigger alarms with reproducible evidence records.
- **Relevance** (Binary triage and evidence-based analysis): Provides a concrete method for triaging GPU devices by distinguishing hardware faults from benign numerical variations without peer devices.
- **Relevance** (Local model and agent architecture): Enables local inference screening on single devices, removing the dependency on fleet-wide peer comparisons.
- **Relevance** (Embedded and hardware security): Techniques applicable to embedded accelerators where peer devices or re-computation are unavailable.

{{< /details >}}

## Cross-paper synthesis

This section compares the papers above. Each part says what kind of statement it makes: a **finding** was demonstrated in a source paper, an **interpretation** comes from comparing papers, and a **proposal** is an untested idea. The links point to the paper sections each statement is based on.

### How the papers relate

*Interpretation: drawn by comparing the linked papers, not a result of any single paper.*

- **Agentic repair vs. Agentic testing**: The agentic repair framework (2612.37414) and the agentic black-box testing tool ARBB (2612.35107) both utilize multi-agent architectures to automate security tasks, but the former focuses on RTL synthesis and verification loops while the latter focuses on API fuzzing and metamorphic relations. ([#1](#paper-1), [#4](#paper-4))
- **Prompt layer exposure vs. Prompt injection defense**: While the study on Apple's Foundation Models (2612.32317) demonstrates that prompt layers are exposed at rest, TriageGuard (2612.40402) addresses the risk of indirect prompt injection in reports by using layered defenses to prevent such leakage during analysis. ([#2](#paper-2), [#5](#paper-5))
- **Formal verification vs. Empirical testing**: The pKVM verification paper (2612.35739) relies on machine-checked proofs to uncover deep concurrency bugs, whereas the claim laundering study (2612.33442) combines symbolic protocol analysis with empirical validation against 7 language models. ([#8](#paper-8), [#3](#paper-3))
- **Instrumentation coverage gaps**: LibSeeker (2612.31442) improves binary analysis by operating at the Compilation Unit granularity, whereas Advaita (2612.31442) addresses instrumentation gaps in TLS stacks using eBPF to bypass limitations of userspace tools like Frida. ([#7](#paper-7), [#7](#paper-7))

### Shared methods

*Interpretation: drawn by comparing the linked papers, not a result of any single paper.*

- **LLM-based agent orchestration for security tasks**: Multiple papers utilize LLM agents to automate complex workflows: the RTL repair framework (2612.37414) uses six specialized agents, ARBB (2612.35107) uses a Knowledge/Metamorphic/Repair agent trio, and TriageGuard (2612.40402) uses an LLM for report generation with defense layers. ([#1](#paper-1), [#4](#paper-4), [#5](#paper-5))
- **Symbolic analysis combined with empirical validation**: The claim laundering study (2612.33442) and the pKVM verification (2612.35739) both employ formal methods (Tamarin/ProVerif or Rocq proofs) alongside empirical testing to validate theoretical guarantees against real-world scenarios. ([#3](#paper-3), [#8](#paper-8))
- **Use of local models for privacy and cost reduction**: ARBB (2612.35107) explicitly uses a small, locally hosted model to protect data confidentiality, a strategy that aligns with the local inference topics in other papers like the Apple FM analysis (2612.32317). ([#4](#paper-4), [#2](#paper-2))

### Emerging trends

*Interpretation: drawn by comparing the linked papers, not a result of any single paper.*

- **Shift from function-level to structural granularity in binary analysis**: LibSeeker (2612.31442) demonstrates the efficacy of Compilation Unit (CU) granularity over function-level matching, suggesting a trend towards leveraging compiler/linker artifacts for more robust binary identification. ([#7](#paper-7))
- **Integration of cryptographic evidence with LLM reasoning**: TriageGuard (2612.40402) and CryptoCTBench (2612.35107) both highlight the need to ground LLM outputs in deterministic computations or rigorous benchmarks to prevent hallucinations or silent breakages. ([#5](#paper-5), [#4](#paper-4))
- **Focus on hardware-specific constraints in software security**: Both the RTL repair framework (2612.37414) and the silent data corruption study (2612.32694) address specific hardware realities: FPGA side-channel resistance and GPU instruction-level faults respectively, indicating a trend towards hardware-aware security analysis. ([#1](#paper-1), [#10](#paper-10))

### Open questions

*Open question: left unanswered by the linked papers.*

- **Generalization of agentic repair frameworks to higher-order side-channel attacks**: The RTL repair framework (2612.37414) explicitly notes that future work must study protection schemes for higher-order power side-channel leakage, as current evaluation is limited to first-order CPA. ([#1](#paper-1))
- **Robustness of origin marks in multi-hop agent chains**: The claim laundering study (2612.33442) evaluated repair mechanisms only at two hops, leaving open the question of how 'origin marks' hold up in deeper agent chains or against three-hop attacks. ([#3](#paper-3))
- **Handling Link Time Optimization (LTO) in library identification**: LibSeeker (2612.31442) assumes functions from a CU remain contiguous and preserve order, which may not hold under LTO, leaving open how to adapt CU-level matching for LTO-optimized binaries. ([#7](#paper-7))
- **Mitigating homoglyph confusion in cross-platform model deployment**: The Apple FM analysis (2612.32317) found that ASCII and Cyrillic lookalikes split differently in tokenizers, raising the question of how to standardize normalization across diverse on-device models. ([#2](#paper-2))

### Experiments worth trying

*Proposal: hypotheses to test, not results.*

1. **Validate 'Origin Marks' in a Multi-Hop OAuth Agent Chain** (medium effort): Test the robustness of origin marks against three-hop adversarial steering attacks. ([#3](#paper-3))
   - Set up a test environment with two open-source Transaction Token implementations and an LLM agent chain spanning three hops.
   - Inject adversarial prompts at each hop to attempt claim laundering without key compromise.
   - Measure whether the 'verified' vs 'requester-asserted' marks persist correctly across all hops and if authorization is denied for unverified claims.
2. **Compare eBPF-based vs. Userspace Instrumentation on Custom TLS Libraries** (high effort): Quantify the coverage gap reduction when using Advaita versus Frida on apps using non-default TLS libraries like Fizz. ([#7](#paper-7))
   - Flash a custom kernel with eBPF support to a test device (or use an emulator with eBPF capabilities).
   - Instrument 50 popular Android apps using both Advaita and Frida.
   - Compare the number of detected PII recipients and organizations, specifically focusing on apps known to use Fizz or custom OpenSSL.
3. **Benchmark LLM-Generated Cryptographic Code for Constant-Time Execution** (medium effort): Evaluate whether security-aware prompts can eliminate timing variations in generated ML-KEM code on constrained processors. ([#4](#paper-4))
   - Use the CryptoCTBench harness to generate C code for ML-KEM-768 under zero-shot and security-aware prompt conditions.
   - Compile the generated code for an emulated Cortex-M0 target.
   - Run Valgrind taint analysis and measure cycle counts to verify constant-time behavior, noting any compiler-generated divisions.

## Methodology and coverage

{{< details title="How this digest was made" closed="true" >}}

**Coverage**

- arXiv submissions from December 18 to 27, 2026 in cs.CR, cs.AR, cs.SE, cs.AI, cs.CL, cs.LG, plus 10 targeted topic searches. 2,966 unique papers were collected.
- Papers in the security-focused categories are always considered; papers from the large machine-learning categories are considered only if a keyword filter matches. Relevant papers filed elsewhere can be missed.

**Selection, ranking and scoring**

- **Quick relevance check:** 932 abstracts; the best 120 went on to detailed screening.
- **Detailed screening:** 120 abstracts were summarised and scored on the rubric.
- **Ranking:** the model compared papers about ten at a time (34 comparisons) using their abstract summaries. That order picks the papers in this digest and sets their rank.
- **Score:** out of 100 (topic alignment 30, applicability 25, cross-domain relevance 15, novelty 15, reproducibility 15). The model rates each part; the total and the label (Critical ≥ 85, High ≥ 70, Medium ≥ 50, Low ≥ 40) are computed in code. Papers with no security or reverse-engineering connection are capped below High. A paper whose PDF was analyzed is re-scored from the full text, which is why scores can disagree with the rank.

**Full-text analysis and verification**

- The top 15 papers' PDFs were analyzed, up to about 160k characters of text each; the rest of a longer paper was not read.
- Every number quoted under *Key results* appears in the paper's PDF; results whose numbers could not be found were dropped. Each result's page reference points to the page where its numbers appear.
- Claims marked *demonstrated* cite pages in the paper; claims without a valid page reference are shown as *claimed, not demonstrated*.
- GitHub links are checked to exist. A repository counts as the paper's code only if its name matches the paper or the paper presents it as its own; other links are listed as related tools and projects.
- **Annotated PDFs:** the model reads every page of each selected paper and highlights key aspects (yellow), win conditions, meaning how success is defined and measured (green), and interesting points (blue), with a comment on each. A highlight is placed only where the quoted text is found on the page; the paper text itself is unchanged.
- Corrections made after checking a paper by hand are listed under *Editorial correction* in that paper's details. Synthesis statements are published only if every result they quote appears in a cited paper.

**Limitations**

- The analysis is done by a small local model (`qwen3.5:9b` through Ollama), not by domain experts. Summaries can miss context or overstate results.
- Ranking uses abstract-level summaries and is noisy below the first few places; a strong paper can be missed.
- A number appearing in the PDF confirms it was reported, not that the model interpreted it correctly.
- Nothing here is independent peer review. Check the original paper before relying on any finding.

{{< /details >}}
