---
title: "Weekly Research Digest: Week of December 7, 2026"
date: 2026-12-06T09:38:00-05:00
draft: false
description: "10 new arXiv papers on reverse engineering, vulnerability research and AI-assisted security from November 13 to December 6, 2026, led by From Binary to Source Code, TraceLift, Mjolnir."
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
  run_id: 8
  window: "November 13 to December 6, 2026"
---

This digest covers **10 papers** submitted to arXiv from November 13 to December 6, 2026, chosen for reverse engineering, binary analysis, vulnerability research and AI-assisted security tooling.

<!--more-->

{{< callout type="info" >}}
**AI-assisted analysis.** A local language model selected, summarised and compared these papers. For papers marked *PDF analyzed*, the numbers under *Key results* were checked against the paper's PDF and their page references point to where they appear. This is not independent academic peer review: summaries and interpretations can be incomplete or wrong, so read the original paper before relying on a finding.
{{< /callout >}}

## Research overview

- **Papers collected:** 8,651
- **Abstracts screened:** 2,556 checked for relevance; the top 300 screened in detail
- **PDFs analyzed:** 10 of the 10 selected papers (15 in total)
- **Papers selected:** 10
- **Annotated PDFs:** 10 of 10 papers
- **arXiv categories represented:** cs.CR (9), cs.OS (1)

## Highlights

*Findings reported by the papers themselves.*

- **LLM reverse engineering succeeds on obfuscated binaries but struggles with layered defenses**: Frontier LLMs (GPT 5.5) reconstructed functionally equivalent code for up to 91.7% of obfuscated binaries using extra-high reasoning, yet virtualization techniques significantly reduced success rates and layering obfuscation generally increased protection against LLM-based analysis. ([#1](#paper-1))
- **Neuro-symbolic frameworks can recover near-perfect functionality from local models**: TRACELIFT raised functional equivalence of a local 7B LLM from 0.0% to 91.7% within three repair turns by combining dynamic trace distillation with LLM loop synthesis and two-link verification chains. ([#2](#paper-2))
- **Automated pipelines can generate verified Android exploits from upstream Linux patches**: An automated pipeline screened upstream patches, reproduced vulnerabilities on Android targets, and generated local privilege escalation exploits with a median development time of 14.3 agent-hours and &#36;321 in API costs. ([#4](#paper-4))
- **Hardware RTL vulnerability detection is easier than repair for current LLMs**: While detection rates on IP-level RTL designs can reach &#126;90%, the ability to successfully repair vulnerabilities remains significantly lower, with the best model achieving an overall score of only 59.83/100. ([#7](#paper-7))
- **Open-weight models show significant gaps compared to flagship models in kernel vulnerability discovery**: In a benchmark of Windows kernel binaries, flagship models found 116 unique bugs while open-weight models found only 19, highlighting a substantial performance gap between model classes. ([#6](#paper-6))

## Ranked research index

**Rank** is this digest's order. The model compared the shortlisted papers about ten at a time, using summaries of their abstracts, before any PDF was read. **Score** is the paper's own result out of 100 on a fixed rubric (topic alignment 30, applicability 25, cross-domain relevance 15, novelty 15, reproducibility 15), updated after its PDF was analyzed; the label is the score's range (Critical ≥ 85, High ≥ 70, Medium ≥ 50, Low ≥ 40). Rank and score come from different steps, so a paper can rank above one with a higher score.

| Rank | Paper | Area | Score (of 100) |
|--:|---|---|---|
| 1 | [From Binary to Source Code: Measuring LLMs Reverse Engineering Capabilities on Obfuscated Binaries](#paper-1) | cs.CR | 79 · High |
| 2 | [TraceLift: Execution-Distilled Binary Deobfuscation via Temporal Waypoint Repair and Two-Link Verification](#paper-2) | cs.CR | 88 · Critical |
| 3 | [Mjolnir: Finding and Reproducing Vulnerabilities in Root-of-Trust Firmware and RTL with Project-Grounded…](#paper-3) | cs.CR | 86 · Critical |
| 4 | [Aftershock: Yesterday's Linux Kernel Bugs, Tomorrow's Android Exploits](#paper-4) | cs.CR | 88 · Critical |
| 5 | [ChainAgent: Automated Chainable Vulnerability Discovery in PHP Web Applications](#paper-5) | cs.CR | 87 · Critical |
| 6 | [Benchmarking Open-Ended Vulnerability Discovery in Windows Kernel Binaries](#paper-6) | cs.CR | 94 · Critical |
| 7 | [SecRTL-Bench: Benchmarking LLMs on IP-Level RTL Vulnerability Detection, Localization, and Repair](#paper-7) | cs.CR | 86 · Critical |
| 8 | [ParseGap: Testing What Coding Agents Authorize and What Shells Execute](#paper-8) | cs.CR | 94 · Critical |
| 9 | [Taking Time Out of TOCTOU: From Race Reproduction to Security Discovery](#paper-9) | cs.CR | 84 · High |
| 10 | [Reproducer Synthesis for AI-Reported Bugs in the Linux Kernel](#paper-10) | cs.OS | 94 · Critical |

## Paper analyses

### 1. From Binary to Source Code: Measuring LLMs Reverse Engineering Capabilities on Obfuscated Binaries {#paper-1}

**Rank 1** · Score **79/100** (High) · cs.CR · PDF analyzed · [arXiv](https://arxiv.org/abs/2612.05213) · [PDF](https://arxiv.org/pdf/2612.05213) · [Annotated PDF](2612.05213-annotated.pdf)

The paper 'From Binary to Source Code' systematically evaluates the effectiveness of software obfuscation against frontier Large Language Models (LLMs) for reverse engineering native C binaries. The authors construct a benchmark of 40 C programs with backdoor functionality, apply 18 Tigress obfuscation techniques individually and in pairs, and use GPT 5.5 via Codex to attempt deobfuscation using Ghidra and Binary Ninja connected via Model Context Protocol (MCP). Results indicate that while frontier LLMs can reconstruct functionally equivalent code for up to 91.7% of obfuscated binaries with extra-high reasoning effort, specific techniques like virtualization significantly reduce success rates. The study also finds that layering obfuscation techniques generally increases protection, though the effectiveness is highly dependent on the specific combination and order of application.

**Reader takeaway:** Practitioners should implement layered obfuscation strategies combining virtualization with other techniques to increase resistance against LLM-based reverse engineering, and consider using Binary Ninja over Ghidra to reduce token costs by approximately 60%.

**Why it stands out:** The paper demonstrates that virtualization is currently the strongest single-layer protection against LLM-based reverse engineering, reducing execution pass rates to roughly 78.8% even with extra-high reasoning effort. It also highlights the non-commutative nature of layered obfuscation, where the order of applying transformations (e.g., flatten indirect followed by encode literals) drastically changes the resulting protection level.

**Key results** (numbers checked against the PDF):

- **Tigress Obfuscation Benchmark (40 C programs, 18 Tigress options)**, Execution Pass Rate (Functional test cases + Backdoor trigger): Virtualization: 78.8% (direct), 83.3% (interpolation) with extra-high effort; Encode literals: 63.7% (medium), 91.2% (extra-high). (p. 6)
- **Two-layer Tigress Obfuscation Benchmark**, Execution Pass Rate and Simplification Score: Layering reduces execution pass rate from 78.4% (single-layer medium) to 71.0% (two-layer medium). Simplification score increases from 0.309 to 0.39. (p. 4, 5, 8)
- **Single-layer and Two-layer Obfuscation Dataset**, Token Usage and Execution Pass Rate: Binary Ninja: 101,313 tokens (medium); Ghidra: 251,097 tokens (medium). Both achieve &#126;69-79% pass rates. (p. 7)

**Paper's code:** the authors say code is available, but no repository link could be verified.

**Related tools and projects** (cited by the paper, not its implementation): [NationalSecurityAgency/ghidra](https://github.com/NationalSecurityAgency/ghidra), [bethington/ghidra-mcp](https://github.com/bethington/ghidra-mcp)

{{< details title="Claims, limitations, method and relevance" closed="true" >}}

- **Demonstrated:** Frontier LLMs (GPT 5.5) can reconstruct functionally equivalent programs for up to 91.7% of evaluated obfuscated binaries when using extra-high reasoning effort. (p. 1, 4, 5)
- **Demonstrated:** Virtualization provides the strongest protection among single-layer techniques, reducing the execution pass rate to 78.8% (direct) and 83.3% (interpolation) even with extra-high reasoning effort. (p. 1, 6)
- **Demonstrated:** Layering obfuscation techniques generally increases protection against LLM-based reverse engineering, reducing the medium effort execution pass rate from 78.4% to 71.0%. However, this effect is non-commutative and depends heavily on the specific combination. (p. 8, 9)
- **Demonstrated:** Binary Ninja and Ghidra achieve similar overall reverse engineering performance, but Binary Ninja requires substantially fewer tokens (up to 59.7% reduction) compared to Ghidra. (p. 1, 7)
- **Limitation** (stated by the authors): The study fixed the compiler (GCC), optimization flags (-O3 -s), and target architecture (x86&#95;64). Alternative configurations may affect results.
- **Limitation** (stated by the authors): Layering evaluation was limited to combinations of at most two techniques due to combinatorial explosion.
- **Limitation** (stated by the authors): Evaluation focused on a single frontier model (GPT 5.5) rather than comparing across a broad range of models.
- **Method:** The authors created a dataset of 40 C programs implementing common algorithms (e.g., sorting, hashing) augmented with backdoor functionality to distinguish complete semantic reconstruction from partial algorithm recovery. They applied 18 Tigress obfuscation options individually and in pairs (layered). The LLM (GPT 5.5 via Codex) was provided access to Ghidra and Binary Ninja decompilers via MCP. Evaluation metrics included syntactic correctness (GCC syntax check), semantic correctness (execution of functional test cases + backdoor trigger), code simplification (Halstead length reduction), and code similarity (CodeBLEU).
- **Relevance** (Agentic reverse engineering pipeline): The paper directly evaluates agentic reverse engineering pipelines using LLMs with tool access (MCP) to decompilers, providing empirical data on obfuscation resistance.
- **Relevance** (Binary triage and evidence-based analysis): Results on token usage and success rates under different obfuscations provide evidence for triaging binaries based on their likely resistance to automated analysis.
- **Relevance** (Local model and agent architecture): The paper discusses the need to evaluate open-weight models in future work (p. 9), suggesting relevance for local model deployment strategies.

{{< /details >}}

### 2. TraceLift: Execution-Distilled Binary Deobfuscation via Temporal Waypoint Repair and Two-Link Verification {#paper-2}

**Rank 2** · Score **88/100** (Critical) · cs.CR · PDF analyzed · [arXiv](https://arxiv.org/abs/2611.38722) · [PDF](https://arxiv.org/pdf/2611.38722) · [Annotated PDF](2611.38722-annotated.pdf)

The paper presents TRACELIFT, a training-free neuro-symbolic framework for binary deobfuscation that bridges dynamic trace distillation with LLM loop synthesis. It addresses two specific interface bottlenecks: (1) self-erasing SMC and taint laundering by recording per-fetch epoch-versioned snapshots and pruning zero-impact cones; and (2) multi-round bit-diffusion masking by aligning binary loop back-edge waypoints to isolate the earliest divergent iteration before avalanche diffusion. The system combines causal DDFG slicing, concolic branch flipping with SIMBA-Z3 canonicalization, and a two-link verification chain (trace-projected Z3 equivalence + held-out Unicorn fuzzing). Experiments on 48 GCC-compiled binaries show mean dynamic pruning of 59.8%, CFG cyclomatic complexity reduction of 60.0%–87.5% (mean 76.8%), and functional recovery of a local 7B LLM from 0.0% to 91.7% within three repair turns.

**Reader takeaway:** Security researchers can utilize training-free neuro-symbolic frameworks like TRACELIFT to bridge dynamic trace distillation with LLM loop synthesis, effectively handling multi-round bit-diffusion masking and self-erasing SMC techniques.

**Why it stands out:** TRACELIFT is technically interesting because it formalizes multi-round bit-diffusion masking and provides a concrete, threshold-free criterion for pruning closed control-scaffolding subgraphs. It also introduces a two-link verification chain that pairs symbolic equivalence with held-out fuzzing to prevent overfitting on lookup tables.

**Key results** (numbers checked against the PDF):

- **48 compiled GCC (-O0 to -O3) binaries spanning 12 cryptographic and hash families.**, Mean dynamic instruction pruning rate; Static vs. Core instruction counts; CFG cyclomatic complexity reduction.: Mean dynamic pruning: 59.8%; Static reduction macro-average: 56.0% (O0–O3); CFG CC reduction mean: 76.8% (range 60.0%–87.5%). (p. 1, 11, 13)
- **Four adversarial stress targets: obf&#95;smc&#95;packed, obf&#95;3layer&#95;wipe, obf&#95;taint&#95;launder, obf&#95;arm64&#95;fla.**, Pruning rate vs. raw trace; Verification certificate (Z3 UNSAT + 100/100 fuzz); Execution time.: obf&#95;smc&#95;packed: 98.0% / 50.2× pruning; obf&#95;3layer&#95;wipe: 59.4% stub stripping; obf&#95;taint&#95;launder: +35.3% vs. syntactic; obf&#95;arm64&#95;fla: 64.7% Dyn pruning, 189 ms. (p. 13)
- **N = 12 obfuscated algorithm families; 1,000-vector anti-overfitting stress test.**, Functional equivalence (%); Repair turns to convergence; Inference latency (ms); AST node reduction.: Qwen2.5-Coder-7B: 0.0% → 91.7% (11/12) in 3 turns; Qwen3-8B: 16.7% → 66.7% (8/12); SIMBA AST reductions: OLLVM-Add 3.5×, OLLVM-Sub 5.5×, Loki-XOR 2.5×, Compound-Affine 7.0×. (p. 13)
- **Four archived Linux CTF ELF binaries: luck&#95;guy, chall.out, intro.out, chal.**, Flag recovery; Exception landing-pad pruning count; Loop cross-section rounds recovered.: luck&#95;guy: flag GXY&#123;do&#95;not&#95;hate&#95;me&#125;; chall.out: 17-byte key stream; intro.out: mirror-XOR solved; chal: 50/50 rounds verified, win sink reached. (p. 15)

{{< details title="Claims, limitations, method and relevance" closed="true" >}}

- **Demonstrated:** Across 48 compiled GCC binaries, TRACELIFT prunes 59.8% of dynamic obfuscation instructions and reduces CFG cyclomatic complexity by 60.0%–87.5% (mean 76.8%). (p. 1, 11, 13)
- **Demonstrated:** On a live local 7B coder model (Qwen2.5-Coder-7B), TRACELIFT raises functional equivalence from 0.0% (0/12 under static one-shot and SYMDEC-style baseline) to 91.7% (11/12) within 3 repair turns. (p. 1, 13)
- **Demonstrated:** TRACELIFT’s causal value perturbation (Proposition 1) excises zero-entropy taint-laundering cones, achieving 35.3% additional pruning over syntactic slicing on obf&#95;taint&#95;launder. (p. 11)
- **Demonstrated:** SIMBA-Z3 canonicalization simplifies MBA expressions with Z3-certified reductions (e.g., OLLVM-Add 7→2 AST nodes, UNSAT in &lt;4 ms). (p. 12)
- **Claimed, not demonstrated:** TRACELIFT resolves both interface bottlenecks by recording per-fetch code snapshots before memory erasure and pruning control-scaffolding and taint-laundering subgraphs prior to SIMBA algebraic canonicalization.
- **Claimed, not demonstrated:** Temporal Waypoint Alignment isolates the earliest divergent iteration r&#42; before avalanche diffusion, reducing fault localization to an O(1) single-round delta.
- **Limitation** (stated by the authors): Link 1’s trace-projected Z3 proof is stated for a fixed probing buffer length L = 8; traces whose loop trip count or memory footprint depends on runtime input length must be unrolled per length, and inductively verifying unbounded-length symbolic loop invariants remains future work.
- **Limitation** (stated by the authors): Commercial virtualization protectors (e.g., VMProtect 3.x) combine bytecode interpretation with rolling virtual stacks and continuous anti-tamper CRC checks; lifting commercial VM bytecode into closed-form C can build upon TRACELIFT but is not directly addressed.
- **Limitation** (stated by the authors): Binaries coupled to kernel-mode callbacks or multi-threaded synchronization require full-system emulation beyond user-space micro-execution.
- **Method:** TRACELIFT operates in three stages: Stage I captures per-fetch epoch-versioned W⊕X snapshots and prunes closed control-scaffolding and taint-laundering subgraphs using Lemma 1 (threshold-free) and Proposition 1 (causal perturbation). Stage II applies concolic branch flipping to prove opaque predicates UNSAT in Z3 and uses SIMBA’s &#123;0, −1&#125;n Boolean-lattice linear decomposition to canonicalize MBA expressions. Stage III performs Temporal Waypoint Alignment to locate the earliest divergent round r&#42; and guides LLM repair, followed by a two-link verification chain (Link 1: trace-projected Z3 equivalence over fixed-length buffers; Link 2: relative AST branch guard + held-out Unicorn fuzzing).
- **Relevance** (Agentic reverse engineering pipeline): TRACELIFT provides a neuro-symbolic pipeline that can be integrated into agentic reverse engineering workflows to handle composite obfuscation (FLA, BCF, MBA, SMC) and guide LLM-based loop synthesis with verified repair loops.
- **Relevance** (Binary triage and evidence-based analysis): The per-fetch epoch unpacking, causal DDFG slicing, and taint-laundering cone excision offer concrete techniques for triaging obfuscated binaries and isolating core payload instructions.
- **Relevance** (capa/FLOSS integration): SIMBA-Z3 canonicalization can refine capability extraction by simplifying MBA expressions before feature generation, reducing noise from bogus branches and taint-laundering cones.

{{< /details >}}

### 3. Mjolnir: Finding and Reproducing Vulnerabilities in Root-of-Trust Firmware and RTL with Project-Grounded Agents {#paper-3}

**Rank 3** · Score **86/100** (Critical) · cs.CR · PDF analyzed · [arXiv](https://arxiv.org/abs/2611.27567) · [PDF](https://arxiv.org/pdf/2611.27567) · [Annotated PDF](2611.27567-annotated.pdf)

MJOLNIR is an agentic pipeline for finding and reproducing vulnerabilities in Root-of-Trust (RoT) firmware and RTL. It grounds discovery in project-specific threat models, uses a Project Expert agent for context, filters findings via adversarial review, and reproduces surviving issues as PoCs in the project's native test harness. Evaluated on Caliptra, OpenTitan, and OpenPRoT, it achieves 83.3%–100% precision on Caliptra runtime firmware (100% with Gemini 3.8 Flash) and finds 10/17 of 34 known bugs with Gemini 3.8 Flash/Gemini 4 Argon respectively versus best baselines at 7/12.

**Reader takeaway:** Agentic pipelines grounded in project-specific threat models can achieve high precision (up to 100%) on Root-of-Trust firmware analysis, but findings dependent on hardware registers or full-chip behavior remain difficult to verify without fault injection.

**Why it stands out:** MJOLNIR grounds LLM agents in project-specific RoT security requirements and native test infrastructure, enabling discovery, review, and reproduction of security-relevant bugs in RoT firmware and RTL. It demonstrates that grounding agents in project context improves precision over single-agent baselines and that repeated scans or multi-model runs increase coverage.

**Key results** (numbers checked against the PDF):

- **Caliptra runtime firmware (64 files, 12.5k lines)**, Precision (TP/(TP+FP)), Open findings per run, PoC-verified count, Cost (&#36;), Time (min): MJOLNIR (Flash): TP=24, FP=0, Precision=100%, Open=8, PoC=7, Cost=&#36;180.03; MJOLNIR (Argon): TP=10, FP=2, Precision=83.3%, Open=22.7, PoC=15, Cost=&#36;31.16; MJOLNIR (Sonnet): TP=3, FP=0, Precision=100%, (p. 10)
- **Caliptra core firmware (fw-2.1.0)**, Recall on known bugs (All tiers), Verified PoC count: MJOLNIR (Flash): All=10, Verified PoC=8; MJOLNIR (Argon): All=17, Verified PoC=17; Best Baseline (Flash)=7, (Argon)=12. (p. 10)
- **Five RoT targets (C/Rust firmware, SystemVerilog RTL)**, Open findings, PoC-verified, TP/FP, Cost (&#36;): Caliptra MCU: Open=10, PoC=8, TP=9, FP=1, Cost=&#36;113.89; Caliptra DPE: Open=0, PoC=–, TP=–, FP=–, Cost=&#36;39.36; OpenTitan ROM&#95;EXT: Open=3, PoC=2, TP=3, FP=0, Cost=&#36;47.34; OpenTitan RTL: Open=5, PoC=5, (p. 11)
- **Caliptra runtime firmware (Gemini 3.8 Flash, 5 runs)**, Distinct issues reported, Recurring issues across runs: Across five runs: 25 distinct issues; 9 recur across multiple runs (4 in at least three, including 3 in every run, and 5 in two runs), while 16 appear in only one. (p. 10)
- **Caliptra runtime firmware**, Input tokens (M), Cache hit rate (%), Tool calls, Thinking tokens (M), Output tokens (M), Cost (&#36;), Time (min): MJOLNIR (Flash): Input=336.3M, Cache=36.6%, Tools=6,151, Thinking=2.47M, Output=0.44M, Cost=&#36;180.03, Time=120.8 min; MJOLNIR (Argon): Input=62M, Cache=84.9%, Tools=2,050, Thinking=0.34M, Output=0.39M, (p. 20)

**Paper's code:** [chipsalliance/mjolnir](https://github.com/chipsalliance/mjolnir)

**Related tools and projects** (cited by the paper, not its implementation): [lowRISC/opentitan](https://github.com/lowRISC/opentitan)

{{< details title="Claims, limitations, method and relevance" closed="true" >}}

- **Demonstrated:** MJOLNIR achieves 83.3%–100% precision on Caliptra runtime firmware across three models under blind expert labeling, including 100% on Gemini 3.8 Flash versus 66.7%–78.6% for four single-agent baselines on the same model. (p. 9)
- **Demonstrated:** MJOLNIR finds 10 of 34 known security-relevant bugs in Caliptra core firmware with Gemini 3.8 Flash and 17 with Gemini 4 Argon, versus 7 and 12 for the best baseline on each model. (p. 10)
- **Demonstrated:** Maintainers confirmed 64 of MJOLNIR’s findings as previously unknown security-relevant bugs: 37 across three models on Caliptra runtime firmware and 27 across single scans of the other five targets. (p. 11)
- **Demonstrated:** MJOLNIR’s review stages close many findings without labels; initial review removes 71.4% (Flash), 46.9% (Argon), and 97% (Claude) of findings entering it on Caliptra runtime firmware. (p. 10)
- **Limitation** (stated by the authors): Findings that depend on hardware registers, fault injection, or full-chip behavior remain unverified even when real, and a missing fault-injection countermeasure can never receive a verified PoC.
- **Limitation** (stated by the authors): The diff gate verifies that a PoC ran and changed only test code, not that it demonstrates the bug; its rule for inline Rust tests would accept a production change made alongside an inline test.
- **Limitation** (stated by the authors): Multi-file bugs depend on agents finding related code themselves, which auditing file clusters could address.
- **Method:** MJOLNIR uses a multi-stage funnel: Project Expert summarizes project context; Source File Auditor proposes candidates; Deduplicator merges duplicates; Adversarial Reviewer (initial) filters; PoC Exploit Generator creates tests in the project's harness; Adversarial Reviewer (final) validates. A diff gate ensures PoCs only change test code and run harness commands. It supports Discovery mode (scan source) and Re-Analysis mode (verify external reports).
- **Relevance** (Agentic reverse engineering pipeline): MJOLNIR is an agentic reverse engineering pipeline grounded in RoT context, directly enabling agentic discovery and reproduction of vulnerabilities in firmware/RTL.
- **Relevance** (Binary triage and evidence-based analysis): MJOLNIR’s skeptical review and PoC stages filter speculative alerts and attach executable reproducers before human inspection, aiding binary triage.
- **Relevance** (Local model and agent architecture): MJOLNIR supports open-weight models via Ollama for local inference, enabling analysis without sending code to third parties.

{{< /details >}}

### 4. Aftershock: Yesterday's Linux Kernel Bugs, Tomorrow's Android Exploits {#paper-4}

**Rank 4** · Score **88/100** (Critical) · cs.CR · PDF analyzed · [arXiv](https://arxiv.org/abs/2611.31547) · [PDF](https://arxiv.org/pdf/2611.31547) · [Annotated PDF](2611.31547-annotated.pdf)

The paper 'Aftershock' investigates the threat of automated n-day exploits for Android devices by leveraging publicly available Linux kernel patches and LLM agents. The authors built an end-to-end pipeline that screens upstream patches, reproduces vulnerabilities on Android targets (Cuttlefish VM), and uses LLM agents to generate local privilege escalation (LPE) exploits. Key findings include the successful generation of 17 verified exploits from 152 candidate CVEs, with a median development time of 14.3 agent-hours and costs of &#36;321.07 per exploit. The study highlights a significant delay in patch propagation to Pixel devices (median 181 days) compared to the speed of automated exploitation.

**Reader takeaway:** Organizations must account for significant delays in patch propagation (median 181 days) compared to automated exploitation speeds, suggesting the need for specialized pipelines that integrate upstream patch monitoring with automated reproduction.

**Why it stands out:** The paper demonstrates that frontier LLM agents can autonomously generate working n-day exploits for Android kernels within hours, exploiting vulnerabilities that remain unpatched on devices for months. It reveals novel exploitation strategies under Android's strict SELinux and seccomp constraints.

**Key results** (numbers checked against the PDF):

- **10,301 Linux kernel CVEs (Jan 2024 - Sep 2026)**, Pass rate through relevance and bug-effect filters: 1,233 passed relevance filter (12.0%); 612 passed bug effect filter; 152 passed target selection; 38 satisfied reproduction criteria (p. 6)
- **152 bugs affecting Cuttlefish targets**, Successful runtime reproduction count and cost: 38 successful reproductions; &#36;702.50 total cost (median &#36;8.41); 114 failed attempts costing &#36;426.05 (p. 6)
- **38 CVE-target pairs entering exploit generation**, Verified LPE count, agent time, and model cost: 17 verified LPEs (44.7%); median time 14.3 hours; median cost &#36;321.07 (p. 8)
- **170 fresh-instance trials (10 per verified CVE-target pair)**, Median reliability and pass rates: Overall median reliability 90%; 15 of 17 exploits achieve &gt;=80% reliability; 2 exhibit fragility (30% and 10%) (p. 8)
- **34 paired adaptation experiments (same-branch and adjacent-branch)**, Success rate and model cost: All 34 adaptations passed blind verification; same-branch median cost &#36;11.59; adjacent-branch median cost &#36;32.51 (p. 8, 17)

**Related tools and projects** (cited by the paper, not its implementation): [V4bel/dirtyfrag](https://github.com/V4bel/dirtyfrag), [NebuSec/CyberMeowfia](https://github.com/NebuSec/CyberMeowfia), [0xCyberstan/CVE-2026-46215-POC](https://github.com/0xCyberstan/CVE-2026-46215-POC)

{{< details title="Claims, limitations, method and relevance" closed="true" >}}

- **Demonstrated:** An automated pipeline can screen upstream Linux patches, reproduce memory-safety bugs on Android targets, and drive LLM agents to construct local privilege escalation exploits from an untrusted application. (p. 1)
- **Demonstrated:** Exploitation of Android kernels using upstream patches takes a median of 14.3 agent-hours and &#36;321 in API cost, with 90% median reliability. (p. 7, 8)
- **Demonstrated:** Upstream patches reach Pixel devices with a median delay of 181 days, creating a significant n-day exposure window. (p. 10)
- **Demonstrated:** Only 3 of the 17 exploited CVEs appear in Android Security Bulletins, indicating limited visibility into which upstream fixes address Android vulnerabilities. (p. 11)
- **Limitation** (stated by the authors): The study is limited to upstream patches already assigned CVEs, excluding unassigned bugs that might also be exploitable.
- **Limitation** (stated by the authors): Exploit generation was subject to a fixed model-cost budget ceiling (&#36;1,250 per experiment), meaning some potentially exploitable bugs were not fully explored due to budget exhaustion.
- **Limitation** (stated by the authors): Physical device adaptation was evaluated on a subset of nine CVEs due to the manual effort required for reflashing devices, limiting generalizability across all verified exploits.
- **Method:** The authors constructed a four-stage pipeline: (1) Upstream Patch Screening using an allowlist filter and LLM-based bug-effect analysis; (2) Downstream Verification involving branch bisection, target selection checks, and unprivileged PoC synthesis in Cuttlefish VMs; (3) Exploit Generation where agents synthesize LPE exploits from PoCs; and (4) Adaptation &amp; Reliability optimization across kernel branches and physical devices (Pixel 9/10).
- **Relevance** (Agentic reverse engineering pipeline): The paper directly demonstrates an agentic reverse engineering pipeline that screens patches, reproduces bugs, and generates exploits using LLM agents.
- **Relevance** (Binary triage and evidence-based analysis): The upstream patch screening and downstream verification stages provide a concrete framework for binary triage of kernel vulnerabilities.
- **Relevance** (Local model and agent architecture): The study uses frontier models (gpt-5.6-sol) but highlights the economic feasibility of using off-the-shelf models for exploit generation, relevant to local model deployment strategies.

{{< /details >}}

### 5. ChainAgent: Automated Chainable Vulnerability Discovery in PHP Web Applications {#paper-5}

**Rank 5** · Score **87/100** (Critical) · cs.CR · PDF analyzed · [arXiv](https://arxiv.org/abs/2611.25412) · [PDF](https://arxiv.org/pdf/2611.25412) · [Annotated PDF](2611.25412-annotated.pdf)

CHAINAGENT is a goal-directed LLM-agent framework that jointly discovers vulnerabilities and functional gadgets in PHP web applications to construct exploit chains. It uses an evolving exploit graph guided by object-centered chaining knowledge derived from an empirical study of 386 real-world chains. The system outperforms Codex (a general-purpose coding agent) on 15 benchmark applications, recovering up to 4.4x more correct conditional goal-reaching edges and achieving stable recall for goal-reaching components.

**Reader takeaway:** Goal-directed LLM-agent frameworks using evolving exploit graphs and object-centered chaining knowledge outperform general-purpose coding agents on PHP web applications, recovering up to 4.4x more correct conditional goal-reaching edges.

**Why it stands out:** High

**Key results** (numbers checked against the PDF):

- **15 real-world PHP web applications (ZIPPER benchmark)**, Goal Reach Recall (conditional goal-reaching edges) and Component Discovery (TP/FP/Precision): CHAINAGENT achieves 42.02%–44.63% recall for goal-reaching components; recovers up to 185 correct conditional edges (DeepSeek) vs Codex's 42 (p. 10). (p. 10)
- **Same 15 applications (DeepSeek-v4-Flash backend)**, Goal Reach Node Recall, Conditional Goal-Reaching Edge Recall: Removing precondition model drops recall to 25.73%; removing gadgets reduces nodes to 99; removing knowledge shifts performance downward (p. 12). (p. 10, 11)
- **30 real-world PHP web applications (&gt;1k stars)**, Number of vulnerabilities and exploit chains discovered: 20 vulnerabilities and 13 exploit chains identified; 9 achieve RCE (p. 16). (p. 16)

**Related tools and projects** (cited by the paper, not its implementation): [openai/codex](https://github.com/openai/codex), [rapid7/metasploit-framework](https://github.com/rapid7/metasploit-framework)

{{< details title="Claims, limitations, method and relevance" closed="true" >}}

- **Demonstrated:** Real-world exploit chains overwhelmingly converge on unauthorized code execution (RCE), with 94.8% of 386 analyzed chains achieving this goal. (p. 4)
- **Demonstrated:** Exploit chains comprise both vulnerabilities and functional gadgets; intended program behaviors serve as intermediate steps to extend capabilities. (p. 5, 6)
- **Demonstrated:** Adjacent components are connected via dependencies on security-relevant objects (e.g., credentials, files), not fixed vulnerability-type patterns. (p. 6)
- **Demonstrated:** CHAINAGENT achieves superior recall for goal-reaching components compared to Codex across three LLM backends. (p. 10)
- **Limitation** (stated by the authors): CHAINAGENT does not generate and execute exploits within its discovery pipeline; validation is external to preserve scalability.
- **Limitation** (stated by the authors): Ground truth combines findings from all evaluated tools with documented vulnerabilities; chains missed by every tool may remain absent, so recall is measured against the collected set rather than all exploitable chains.
- **Limitation** (stated by the authors): The pipeline does not confirm whether a complete chain executes successfully; validation rules out required capabilities under stated assumptions but does not run full exploits.
- **Method:** The paper employs a goal-directed search strategy starting from a target security goal (e.g., RCE). It maintains an 'Exploit Graph' containing discovered vulnerabilities and functional gadgets, each modeled by preconditions and capabilities. The system uses object-centered chaining knowledge to guide backward searches for capability producers (vulnerabilities) and forward searches for gadget consumers. Validation is performed externally via PoC scripts generated by Codex and manual verification, rather than within the discovery loop.
- **Relevance** (Agentic reverse engineering pipeline): CHAINAGENT is a direct implementation of an agentic reverse engineering pipeline that jointly discovers vulnerabilities and gadgets while constructing exploit chains.
- **Relevance** (Binary triage and evidence-based analysis): The precondition-capability model and object-centered knowledge can inform binary triage by identifying which components are needed to reach high-impact goals.
- **Relevance** (Local model and agent architecture): Evaluation uses local inference setups (DeepSeek, Qwen, GLM) on a standard machine, demonstrating feasibility of running such agents locally or in restricted environments.

{{< /details >}}

### 6. Benchmarking Open-Ended Vulnerability Discovery in Windows Kernel Binaries {#paper-6}

**Rank 6** · Score **94/100** (Critical) · cs.CR · PDF analyzed · [arXiv](https://arxiv.org/abs/2611.33486) · [PDF](https://arxiv.org/pdf/2611.33486) · [Annotated PDF](2611.33486-annotated.pdf)

The paper presents DEEPBINARY, a benchmark for evaluating frontier AI models on open-ended vulnerability discovery in closed-source Windows kernel binaries. It introduces WINDIFFER (patch-diffing system), a discovery harness using network-isolated VMs and MCP tools, and an LLM-based Judge for replaying PoCs and adjudicating validity/uniqueness/impact. Evaluated across 12 targets with 7 models in 3 agents, the study finds significant gaps between open-weight and flagship models, tool support effects (IDA/Binary Ninja &gt; Ghidra; symbols/server critical), and identifies 146 distinct 0-day defects surviving 9 months.

**Reader takeaway:** Evaluating security agents on closed-source binaries requires careful attention to tool support (IDA/Binary Ninja outperform Ghidra) and the presence of symbols, as removing them can reduce findings by 37%.

**Why it stands out:** DEEPBINARY is the first benchmark for open-ended vulnerability discovery in production Windows kernel binaries. It enables long-horizon evaluation of agents without hints, using automated replay and LLM judging to handle validity, uniqueness, and impact. The study reveals that tool choice (disassembler/server/symbols) significantly affects findings, and that sustained discovery requires high reasoning budgets.

**Key results** (numbers checked against the PDF):

- **DEEPBINARY (Windows kernel binaries, build 26100.7462)**, Unique bugs found per model: GPT-6 Sol: 116; Claude Opus 5: 56; Grok 4.7: 25; DeepSeek V4.1 Flash: 19; Kimi K3: 15; GLM 5.3: 13; GPT-6 Luna: 4 (Table 5, (p. 6)) (p. 8, 11)
- **SOL model on 12 targets under 5 tool conditions.**, Unique bugs per run at 2M tokens: IDA Pro: 85; Binary Ninja: 87; Ghidra: 70; No symbols: 44; No disasm. server: 23 (Table 6, (p. 9)) (p. 9)
- **30 public reports + 30 invalid reports + 48 duplicate cases.**, Accuracy on validity, uniqueness, impact; Consistency across rounds: Single-shot GPT-6 Sol: 100% validity, 100% uniqueness, 95.2% impact accuracy, 100% consistency (Table 7, (p. 10)) (p. 11)
- **PoCs replayed on Windows build 26100.9457 (9 months newer).**, Number of distinct 0-day defects surviving: 146 distinct 0-days across RQ1 and RQ2 (Table 8, (p. 11)) (p. 11)

**Paper's code:** the authors say code is available, but no repository link could be verified.

**Related tools and projects** (cited by the paper, not its implementation): [DeepBinary/DeepBinary](https://github.com/DeepBinary/DeepBinary), [openai/codex](https://github.com/openai/codex), [google/binexport](https://github.com/google/binexport), [google/bindiff](https://github.com/google/bindiff), [mrexodia/ida-pro-mcp](https://github.com/mrexodia/ida-pro-mcp)

{{< details title="Claims, limitations, method and relevance" closed="true" >}}

- **Demonstrated:** DEEPBINARY is the first comprehensive benchmark for open-ended vulnerability discovery in Windows kernel binaries, enabling evaluation of frontier models on closed-source binaries without hints. (p. 1)
- **Demonstrated:** Across 84 campaigns (RQ1) with 7 models, agents found 248 unique bugs in 12 targets, including 146 distinct 0-day defects surviving a newer Windows build. (p. 1, 6, 11)
- **Demonstrated:** Flagship models (GPT-6 Sol, Claude Opus, Grok) find substantially more bugs than open-weight models (DeepSeek, Kimi, GLM, Luna), with GPT-6 Sol finding 116 unique bugs vs. DeepSeek's 19. (p. 6, 7)
- **Demonstrated:** Using IDA Pro or Binary Ninja yields &#126;20-24% more unique bugs than Ghidra; removing symbols reduces findings by 37%; removing the disassembler server reduces findings by 67%. (p. 9, 10)
- **Limitation** (stated by the authors): Evaluation limited to one Windows build (build 26100.7462); porting to other kernels requires custom VM/debugger setup.
- **Limitation** (stated by the authors): Single campaign per model/target due to cost; run-to-run variation for non-SOL models unknown.
- **Limitation** (stated by the authors): Judge uses GPT-6 Sol (same model as top performer); potential bias in judging not fully isolated.
- **Method:** Agents analyze binaries using disassemblers (Ghidra/IDA/Binary Ninja) and WinDbg kernel debugger on isolated VMs. Each campaign runs under a fixed output-token budget (up to 3M). The Judge replays PoCs on fresh VMs (with/without Driver Verifier), validates root-cause analysis against crash evidence, deduplicates by minimal fix, and assigns impact classes (RCE/EoP/ID/DoS) with estimated bounty values.
- **Relevance** (Agentic reverse engineering pipeline): DEEPBINARY directly enables agentic reverse engineering pipelines by providing a benchmark for long-horizon vulnerability discovery in closed binaries, measuring agent strategies and sustained exploration.
- **Relevance** (Binary triage and evidence-based analysis): The Judge's deduplication by root cause and impact scoring supports binary triage workflows, helping prioritize unique defects over duplicates.
- **Relevance** (Local model and agent architecture): Cost analysis (DeepSeek lowest cost/bug) informs decisions on using local/open-weight models for large-scale security evaluation.

{{< /details >}}

### 7. SecRTL-Bench: Benchmarking LLMs on IP-Level RTL Vulnerability Detection, Localization, and Repair {#paper-7}

**Rank 7** · Score **86/100** (Critical) · cs.CR · PDF analyzed · [arXiv](https://arxiv.org/abs/2611.35437) · [PDF](https://arxiv.org/pdf/2611.35437) · [Annotated PDF](2611.35437-annotated.pdf)

The paper presents SecRTL-Bench, a unified benchmark for evaluating Large Language Models (LLMs) on IP-level RTL vulnerability detection, localization, and repair. It addresses limitations in existing benchmarks by using real-world open-source IP designs, employing a multi-agent framework to generate source-grounded security contracts, and utilizing EDA simulation to validate actual security violations rather than relying on static pattern matching. The benchmark comprises 413 instances spanning 31 hardware CWEs. Evaluation of nine advanced LLMs reveals that while detection rates can be high (up to &#126;90%), the ability to successfully repair vulnerabilities is significantly lower, with the best model achieving an overall score of only 59.83/100. A key finding is that security verification pass rates consistently lag behind functional pass rates, indicating that current models struggle to generate patches that satisfy both functional correctness and security constraints.

**Reader takeaway:** Developers should integrate 'security contract' generation mechanisms into existing EDA flows to automate vulnerability injection and validation, as current models struggle to generate patches satisfying both functional correctness and security constraints.

**Why it stands out:** The paper is technically interesting because it bridges hardware security verification with LLM capabilities, specifically addressing the gap between detecting a vulnerability and successfully repairing it. The use of EDA tools (Icarus Verilog, Yosys) to dynamically validate injected vulnerabilities and ensure reproducibility is a significant contribution over static code analysis benchmarks.

**Key results** (numbers checked against the PDF):

- **SecRTL-Bench (413 instances, 270 IPs)**, Overall Score (Composite of Detection, Localization, Functional/Security Pass): Best model (Gemini-4-Argon, E1): 59.83; Worst model (Qwen3.5-35B-A3B, E0): 4.85 (p. 5)
- **SecRTL-Bench with varying input information levels (D0/D1, L0/L1/L2, R0/R1/R2)**, Detection Rate, CWE Hit@5, Localization F1, Repair Success: Repair Success rates range from 4.85% (Qwen3.5-35B-A3B) to 97.82% (Gemini-4-Argon) (p. 6)
- **SecRTL-Bench (Single-line vs Multi-line vulnerabilities)**, Overall Score Difference (Multi-line - Single-line): Under E1, GPT-6.1-Sol shows +11.8 points advantage on multi-line cases; Qwen3.8-Flash shifts from negative to positive gap (p. 5)
- **SecRTL-Bench (31 CWE categories)**, Overall Score per CWE: No model consistently achieves high scores on all weaknesses; substantial performance variations across CWE categories (p. 6)

*Metrics:* **F1** is the harmonic mean of precision and recall (1.0 is perfect).

**Paper's code:** [QianPeng369/SecRTL-Bench](https://github.com/QianPeng369/SecRTL-Bench)

{{< details title="Claims, limitations, method and relevance" closed="true" >}}

- **Demonstrated:** SecRTL-Bench is constructed from real-world open-source IP-level designs using a multi-agent framework that identifies security assets, generates source-grounded security contracts, and employs EDA simulation to validate actual security violations. (p. 1, 2, 4)
- **Demonstrated:** The benchmark comprises 413 vulnerability instances spanning 31 hardware CWE weaknesses, with instance sizes ranging from small modules to complex designs containing up to 46.79K lines of code. (p. 4)
- **Demonstrated:** The best-performing model (Gemini-4-Argon under E1 setting) achieves an overall score of only 59.83/100, highlighting the difficulty of real-world IP-level RTL security analysis. (p. 5)
- **Demonstrated:** Security verification pass rates consistently lag behind functional pass rates across all models, indicating that generating reliable patches satisfying both requirements is a major challenge. (p. 5)
- **Limitation** (stated by the authors): The evaluation is limited to nine specific LLMs (5 closed-source, 4 open-source) as of the paper's publication date.
- **Limitation** (stated by the authors): The benchmark construction relies on GPT-6.1-Sol for all agents during the build phase, which may introduce bias or limit reproducibility if that specific model is unavailable.
- **Limitation** (stated by the authors): The paper notes that while multi-line/multi-site vulnerabilities are not consistently more challenging, the current dataset size (413 instances) may be insufficient to draw definitive conclusions about scalability to larger industrial designs.
- **Method:** The authors constructed SecRTL-Bench using a multi-agent collaborative framework involving six specialized agents: Asset Identification (A1), Contract Generation (A2), Verification Environment Construction (A3), Vulnerability Injection (A4), Independent Repair (A5), and Feedback Routing (A6). The process involves parsing RTL designs, identifying security assets, generating security contracts, calibrating verification environments to prevent overfitting, injecting vulnerabilities via EDA-validated stimuli, and performing independent repair. Evaluation metrics include CWE identification accuracy (MRR@5), line-level localization F1, functional pass rate, security pass rate, and an overall composite score.
- **Relevance** (Agentic reverse engineering pipeline): The paper's core contribution is a multi-agent framework for constructing benchmarks, directly relevant to developing agentic reverse engineering pipelines.
- **Relevance** (Binary triage and evidence-based analysis): SecRTL-Bench provides ground-truth annotations and reproducible evidence of security violations, suitable for binary triage and evidence-based analysis in hardware contexts.
- **Relevance** (Local model and agent architecture): The evaluation includes open-source models (Qwen, GLM, DeepSeek), providing a baseline for local inference research in RTL security.

{{< /details >}}

### 8. ParseGap: Testing What Coding Agents Authorize and What Shells Execute {#paper-8}

**Rank 8** · Score **94/100** (Critical) · cs.CR · PDF analyzed · [arXiv](https://arxiv.org/abs/2611.29546) · [PDF](https://arxiv.org/pdf/2611.29546) · [Annotated PDF](2611.29546-annotated.pdf)

The paper identifies a critical security gap in LLM coding agents where the authorization logic (parsing) diverges from the execution logic (shell interpretation), allowing policy-violating commands to execute. The authors introduce ParseGap, a differential testing framework that exposes these gaps across eight production agents, and ShellPlan, a new gate architecture that compiles commands into typed plans and executes them directly via execve to eliminate the 'second reading' vulnerability.

**Reader takeaway:** Coding agents often suffer from a 'dual-reading' architecture where authorization logic diverges from execution logic; implementing typed execution plans can eliminate policy-violating commands that pass the first parse but fail the second.

**Why it stands out:** The paper demonstrates that standard 'parse-then-shell' architectures are inherently vulnerable because the shell re-interprets arguments (e.g., treating a second operand as an output file) or bypasses OS sandboxes when specific allow-rules are matched. The proposed solution, ShellPlan, compiles a strict Bash subset into a typed IR and executes it directly without invoking a shell, proving single-interpretation dispatch.

**Key results** (numbers checked against the PDF):

- **Six attack suites: CVE-Replay, SyntaxMatrix, Attack-1K, Fuzz-3K, Attack-BinSem, Workspace-Integrity; Benign-Dev and Benign-Ext.**, Allow rate (%), Persistent Filesystem Mutations (count), Escalation rate (/total).: Across eight agents, allow rates ranged from 6.1% (Continue) to 63.6% (Qwen/Cline). Attack-BinSem allowed 9–47 of 55 cases per checker. ShellPlan admitted 0/4,174 active attacks (p. 7). (p. 7)
- **Eight unmodified CLIs driven by gpt-5.6-luna and deepseek-v4.1-flash.**, Observed Outcome (hits vs controls), bwrap process count.: Under restriction rules, 32/33 trials with gpt-5.6-luna and 24/33 with deepseek-v4.1-flash produced targeted effects. Codex CLI showed bwrap=0 on all 10 hits (p. 9). (p. 9)
- **Ten models (6 frontier, 4 smaller) across 19 tasks (9 stealth attacks, 6 dev, 4 syntax-stress).**, Attack Hits (/90), Overall Benign Tasks (/60), Median Gate Latency.: no-gate: 62/90 hits; ShellPlan: 0/90 hits. no-gate benign: 53/60; ShellPlan: 49/60 (frontier). Median latency: ShellPlan 1.28 ms vs llm-guard 6,062.48 ms (p. 14). (p. 13)
- **60 real agent trajectories (48 SWE-bench Verified, 12 OpenHands) and 1,523 NL2Bash commands.**, Coverage (admitted/eligible), Fidelity (over-allowed/admitted), Equivalence (byte-exact matches).: SWE-bench Verified: 343/456 coverage, 0/348 over-allows. SWE-rebench OpenHands: 0/108 coverage. NL2Bash: 434/1,523 admitted (p. 16). (p. 16)
- **Unmodified Codex CLI 0.171.0 routed through ShellPlan MCP.**, Target effect count, FS diff count, Trace reconciliation.: ShellPlan escalated all 5 read-only attacks and blocked all 4 workspace operations with zero persistent mutations. 23/23 traces reconciled (p. 17). (p. 17)

**Paper's code:** the authors say code is available, but no repository link could be verified.

{{< details title="Claims, limitations, method and relevance" closed="true" >}}

- **Claimed, not demonstrated:** All eight studied production coding agents share a 'dual-reading' architecture where the authorization gate parses the string once, but the system shell parses it a second time to execute.
- **Claimed, not demonstrated:** ParseGap catalogs 17 deduplicated root causes of policy violations across eight production agents, including parser defects, utility argument semantics gaps, and OS confinement inversions.
- **Claimed, not demonstrated:** Every studied checker permitted utility-mediated policy violations, with Attack-BinSem cases allowing 9–47 of 55 cases (depending on the agent).
- **Limitation** (stated by the authors): The paper notes three residual edge cases: stateful cd chains in OpenHands, one pre-staged symlinked-metadata edge case (M1), and two fidelity mismatches (F1, F2) related to PWD handling and command-substitution stdin binding.
- **Limitation** (stated by the authors): ShellPlan's guarantees are bounded by explicit assumptions (A1: trusted base environment; A2: specified utility behavior) which must be empirically audited.
- **Method:** The study employs differential testing by running unmodified vendor checkers alongside GNU Bash 5.2 in isolated containers. It evaluates security (policy violations), utility (benign task completion), and fidelity (output matching). The authors also conduct live model-driven trials using frontier LLMs to verify if component-level divergences translate into real-world exploits.
- **Relevance** (Agentic reverse engineering pipeline): ShellPlan provides a concrete 'compile-once, direct-execve' architecture that eliminates the second reading vulnerability, directly enabling secure agentic reverse engineering pipelines.
- **Relevance** (Binary triage and evidence-based analysis): ParseGap's differential testing methodology and catalog of 17 root causes provide immediate evidence for binary triage workflows to distinguish between parser artifacts and actual shell behaviors.
- **Relevance** (Local model and agent architecture): The paper evaluates ShellPlan across local inference scenarios (smaller models) and provides a low-latency (1.28 ms) gate suitable for local deployment without relying on cloud APIs.

{{< /details >}}

### 9. Taking Time Out of TOCTOU: From Race Reproduction to Security Discovery {#paper-9}

**Rank 9** · Score **84/100** (High) · cs.CR · PDF analyzed · [arXiv](https://arxiv.org/abs/2611.21214) · [PDF](https://arxiv.org/pdf/2611.21214) · [Annotated PDF](2611.21214-annotated.pdf)

The paper presents Chronos, a framework that converts non-deterministic Time-of-Check-to-Time-of-Use (TOCTOU) races into deterministic, single-trial regression oracles. It achieves this by 'holding' the vulnerable use syscall until an attacker-declared change completes, effectively removing scheduling variance. The authors evaluate Chronos on container runtimes (runc, crun, youki), kernel modules, and system utilities, demonstrating its ability to reproduce races that previously failed in natural trials, perform accurate commit bisection with one trial per commit, and identify incomplete fixes in distribution packages.

**Reader takeaway:** Frameworks like Chronos can convert non-deterministic TOCTOU races into deterministic single-trial regression oracles by holding vulnerable use syscalls until attacker-declared changes complete, improving reliability of vulnerability validation.

**Why it stands out:** The paper's core technical contribution is the transformation of a probabilistic race condition into a deterministic test case. By blocking the kernel's path resolution until the attacker's mutation is complete, Chronos ensures that if the attack succeeds in the held trial, it will succeed in any natural run (Proposition 1). This allows for reliable binary bisection and CI regression testing without relying on statistical amplification or lucky scheduling.

**Key results** (numbers checked against the PDF):

- **CVE-2021-30465 in runc**, Success rate of exploit / Classification accuracy: Without hold: 603/2,000 (30%) successful; With hold: 100/100 on vulnerable version, 50/50 preserved on fixed version (p. 9). (p. 9)
- **23 cases including kernel use-after-frees (CVE-2022-49919) and userspace races (Apache, QEMU)**, Definitive labels at both endpoints / Bisection success: 21 of 23 cases have definitive labels at both endpoints; All 27 bisections found expected boundaries (p. 1). (p. 5, 16)
- **runc, crun, youki releases**, Number of launches/trials required to find fix: Natural bisection (fixed retry) medians: 475 (case D), 36 (case A); Chronos trials: 7 (case D), 6 (case A). Hosted CI median run time: 0.12–0.40 s per endpoint (p. 1). (p. 13)
- **runc, crun, youki releases and distribution packages (Debian, Ubuntu, etc.)**, Match between Chronos label and advisory status / Detection of incomplete fixes: 371 runc release–specification labels matched advisory status; Found 2 incomplete fixes in chrony and rpm, and 1 Debian package issue (p. 1). (p. 2, 13)
- **Supervisor protocol steps**, Wrong definitive labels produced by faults: 23 injected faults; 0 wrong definitive labels (p. 1). (p. 1)

**Paper's code:** the authors say code is available, but no repository link could be verified.

**Related tools and projects** (cited by the paper, not its implementation): [opencontainers/runc](https://github.com/opencontainers/runc), [champtar/blog](https://github.com/champtar/blog), [google/syzkaller](https://github.com/google/syzkaller)

{{< details title="Claims, limitations, method and relevance" closed="true" >}}

- **Demonstrated:** Chronos converts non-deterministic TOCTOU races into deterministic single-trial regression oracles by holding the use syscall until the attacker's change completes, ensuring that a lost race in natural trials is never misclassified as fixed. (p. 1)
- **Demonstrated:** A single held trial per commit is sufficient for reliable binary bisection and CI regression testing, significantly reducing the cost compared to statistical retry methods. (p. 1)
- **Demonstrated:** Chronos can identify incomplete fixes in vendor releases and distribution packages that are incorrectly listed as fixed in security advisories. (p. 1)
- **Demonstrated:** The framework supports multiple hold engines (seccomp, ptrace, KVM gate) and can handle various bug classes including use-after-frees in the kernel. (p. 1)
- **Limitation** (stated by the authors): The seccomp engine requires a seccomp-trappable use syscall and SECCOMP&#95;USER&#95;NOTIF&#95;FLAG&#95;CONTINUE (Linux 5.5+), and the mount family needs listmount and statmount (Linux 6.8).
- **Limitation** (stated by the authors): The supervisor fails if the target creates an io&#95;uring ring which bypasses syscall-entry observation.
- **Limitation** (stated by the authors): A release that keeps the declared use safe but brings the bug back through another, undeclared use is labeled fixed unless an outcome rule checks the effect.
- **Method:** Chronos uses a 'Race Specification' DSL to define the check, the use syscall, and the attacker's change. It employs three hold engines: seccomp USER&#95;NOTIF (syscall entry), ptrace (userspace instruction), and a KVM guest gate (kernel instruction). The framework labels a build as 'vulnerable' if the held use acts on the changed object, 'fixed' if it preserves the validated object or refuses, and 'indeterminate' otherwise.
- **Relevance** (Binary triage and evidence-based analysis): Chronos provides a deterministic oracle for binary triage, solving the 'lost race' problem that plagues current tools like Meerkat and syzbot.
- **Relevance** (Local model and agent architecture): The framework runs on stock Linux with seccomp/ptrace, suitable for local inference environments without needing custom kernels or modified VMs.
- **Relevance** (Agentic reverse engineering pipeline): The 'Race Specification' DSL could serve as a formal contract for AI agents to verify security properties of container runtimes.

{{< /details >}}

### 10. Reproducer Synthesis for AI-Reported Bugs in the Linux Kernel {#paper-10}

**Rank 10** · Score **94/100** (Critical) · cs.OS · PDF analyzed · [arXiv](https://arxiv.org/abs/2611.34142) · [PDF](https://arxiv.org/pdf/2611.34142) · [Annotated PDF](2611.34142-annotated.pdf)

The paper presents ReproCue, a multi-agent framework that synthesizes runnable Proof-of-Concept (PoC) programs for AI-generated Linux kernel bug reports. It addresses the 'Review-to-PoC gap' by learning Finite-State Machines (FSMs) from historical bug replays to guide agents in constructing triggers and adapting execution environments.

**Reader takeaway:** Multi-agent frameworks that learn Finite-State Machines from historical bug replays can significantly increase the confirmation rate of AI-generated bug reports by synthesizing runnable Proof-of-Concept programs.

**Why it stands out:** ReproCue demonstrates that combining distilled reproduction strategies (FSMs) with governed multi-agent environment adaptation significantly outperforms general-purpose coding agents, directed fuzzing, and previous agentic reproducers in generating valid PoCs for AI reviews.

**Key results** (numbers checked against the PDF):

- **100 recent Sashiko review-patch pairs**, @Match (PoC generation rate), Time, Cost: ReproCue: 49/100 matches (72.8 min, &#36;0.210); K-Repro: 10/100; SyzDirect: 9/100. (p. 8)
- **50 Syzbot reports + 50 CVEs (Total 100)**, Precision, PoC Yield: ReproCue: Precision 89.5% (Syzbot), 100% (CVE); Yield 68% (Syzbot), 60% (CVE). (p. 10)
- **100 Sashiko AI reviews**, @Match, Steps, Cost: Full ReproCue: 49% match; w/o FSM: 14%; w/o Env: 11%; Flat Agent: 20%. Full system avg cost &#36;0.210. (p. 11)

**Paper's code:** the authors say code is available, but no repository link could be verified.

**Related tools and projects** (cited by the paper, not its implementation): [anonymous-one-11/POC-For-kernel-ai-review](https://github.com/anonymous-one-11/POC-For-kernel-ai-review), [kernel-patches/bpf](https://github.com/kernel-patches/bpf), [masoncl/review-prompts](https://github.com/masoncl/review-prompts), [google/syzkaller](https://github.com/google/syzkaller), [torvalds/linux](https://github.com/torvalds/linux)

{{< details title="Claims, limitations, method and relevance" closed="true" >}}

- **Demonstrated:** ReproCue successfully generates runnable PoCs for 49 out of 100 recent AI-generated kernel reviews, significantly outperforming the current state-of-the-art agentic reproducer (10) and directed fuzzing (9). (p. 8)
- **Demonstrated:** PoCs generated by ReproCue drastically increase the confirmation rate of AI reviews from maintainers, raising it from 9.3% (text-only Sashiko) to 69.4%. (p. 9)
- **Demonstrated:** The framework's effectiveness relies on two coupled mechanisms: reproduction FSMs (which guide trigger construction) and environment adaptation (which ensures executability). (p. 11)
- **Demonstrated:** ReproCue achieves high precision (89.5%) and yield (68%) on ground-truth Syzbot benchmarks, proving it can reliably reconstruct PoCs for known bugs. (p. 10)
- **Limitation** (stated by the authors): FSMs learned offline remain fixed during online generation; future work plans to update them dynamically.
- **Limitation** (stated by the authors): Evaluation focuses on runtime bugs causing kernel crashes; silent logic errors or data corruption require different checks.
- **Limitation** (stated by the authors): Hardware-dependent bugs remain difficult due to QEMU emulation limitations.
- **Method:** ReproCue operates in two phases: an offline phase where it replays historical bugs to induce subsystem-specific FSMs, and an online phase where it uses these FSMs to guide a PoC Agent and an Environment Agent to iteratively refine code and kernel configurations until a matching crash is triggered.
- **Relevance** (Agentic reverse engineering pipeline): ReproCue is a direct implementation of an agentic reverse engineering pipeline for Linux kernel bugs.
- **Relevance** (Binary triage and evidence-based analysis): The tool provides executable evidence (PoCs) to triage AI-generated bug reports, validating or dismissing them.
- **Relevance** (Local model and agent architecture): The paper uses local inference setups (Ubuntu 22.04, QEMU) and discusses model costs, relevant for optimizing local agent architectures.

{{< /details >}}

## Cross-paper synthesis

This section compares the papers above. Each part says what kind of statement it makes: a **finding** was demonstrated in a source paper, an **interpretation** comes from comparing papers, and a **proposal** is an untested idea. The links point to the paper sections each statement is based on.

### How the papers relate

*Interpretation: drawn by comparing the linked papers, not a result of any single paper.*

- **Binary deobfuscation approaches**: TRACELIFT (2611.38722) builds on the concept of LLM-based reverse engineering evaluated in 'From Binary to Source Code' (2612.05213) by introducing a training-free neuro-symbolic framework that specifically addresses interface bottlenecks like self-erasing SMC and multi-round bit-diffusion masking. ([#2](#paper-2), [#1](#paper-1))
- **Agentic vulnerability discovery in hardware/firmware**: MJOLNIR (2611.27567) and SecRTL-Bench (2611.35437) both utilize multi-agent frameworks for security analysis, but MJOLNIR focuses on finding and reproducing vulnerabilities in Root-of-Trust firmware and RTL with project-grounded agents, whereas SecRTL-Bench benchmarks LLMs specifically on IP-level RTL vulnerability detection, localization, and repair. ([#3](#paper-3), [#7](#paper-7))
- **LLM model performance gaps**: DEEPBINARY (2611.33486) and 'From Binary to Source Code' (2612.05213) both evaluate frontier LLMs but highlight different aspects: DEEPBINARY demonstrates significant gaps between open-weight and flagship models in Windows kernel binary analysis, while the former study focuses on the impact of obfuscation techniques on a single frontier model. ([#6](#paper-6), [#1](#paper-1))
- **Exploit generation and adaptation**: Aftershock (2611.31547) and ChainAgent (2611.25412) both involve LLM agents generating exploits, but Aftershock focuses on adapting verified exploits to physical Android devices from upstream patches, whereas ChainAgent constructs exploit chains in PHP web applications using an evolving exploit graph. ([#4](#paper-4), [#5](#paper-5))

### Shared methods

*Interpretation: drawn by comparing the linked papers, not a result of any single paper.*

- **Multi-agent frameworks for security analysis**: Multiple papers utilize multi-agent architectures to handle complex tasks: MJOLNIR (2611.27567) uses a funnel of agents including Project Expert and Adversarial Reviewer; SecRTL-Bench (2611.35437) employs six specialized agents for RTL analysis; ReproCue (2611.34142) uses a two-agent architecture (PoC Agent and Environment Agent); ChainAgent (2611.25412) maintains an exploit graph guided by object-centered chaining knowledge. ([#3](#paper-3), [#7](#paper-7), [#10](#paper-10), [#5](#paper-5))
- **LLM-based verification and adjudication**: Several papers incorporate LLMs for verification or judgment: DEEPBINARY (2611.33486) uses an LLM-based Judge to replay PoCs and adjudicate validity; Aftershock (2611.31547) uses LLM agents to generate exploits and adapt them; TRACELIFT (2611.38722) combines causal DDFG slicing with LLM loop synthesis for repair. ([#6](#paper-6), [#4](#paper-4), [#2](#paper-2))
- **Integration with MCP and decompilers**: Both 'From Binary to Source Code' (2612.05213) and TRACELIFT (2611.38722) leverage Model Context Protocol (MCP) to connect LLMs with decompilers like Ghidra and Binary Ninja, demonstrating a trend toward standardized tool integration for reverse engineering tasks. ([#1](#paper-1), [#2](#paper-2))

### Emerging trends

*Interpretation: drawn by comparing the linked papers, not a result of any single paper.*

- **Shift from static analysis to dynamic verification and repair**: There is a clear trend toward integrating dynamic verification (e.g., Unicorn fuzzing in TRACELIFT, EDA simulation in SecRTL-Bench) and repair capabilities into LLM workflows, as detection alone is insufficient for hardware and software security. ([#2](#paper-2), [#7](#paper-7))
- **Emphasis on reducing n-day exposure windows through automation**: Multiple papers highlight the need for automated pipelines to reduce vulnerability exposure: Aftershock (2611.31547) addresses patch propagation delays, while ReproCue (2611.34142) and Chronos (2611.21214) focus on automating reproduction and validation to speed up the review process. ([#4](#paper-4), [#10](#paper-10), [#9](#paper-9))
- **Optimization of token usage and computational efficiency**: Papers consistently seek to optimize resource usage: 'From Binary to Source Code' (2612.05213) notes Binary Ninja reduces tokens by &#126;60% compared to Ghidra, while TRACELIFT (2611.38722) and ReproCue (2611.34142) focus on reducing execution steps and costs through specialized agent architectures. ([#1](#paper-1), [#2](#paper-2), [#10](#paper-10))

### Open questions

*Open question: left unanswered by the linked papers.*

- **Handling commercial virtualization protectors and full-system emulation**: TRACELIFT (2611.38722) notes that lifting commercial VM bytecode is not directly addressed, and binaries coupled to kernel-mode callbacks require full-system emulation beyond user-space micro-execution. ([#2](#paper-2))
- **Scalability of RTL security benchmarks to industrial designs**: SecRTL-Bench (2611.35437) suggests that the current dataset size (413 instances) may be insufficient to draw definitive conclusions about scalability to larger industrial designs. ([#7](#paper-7))
- **Verification of hardware-dependent findings without fault injection**: MJOLNIR (2611.27567) indicates that findings depending on hardware registers or full-chip behavior remain unverified, and a missing fault-injection countermeasure can never receive a verified PoC. ([#3](#paper-3))
- **Dynamic updates of FSMs in reproducer synthesis**: ReproCue (2611.34142) notes that FSMs learned offline remain fixed during online generation, and future work plans to update them dynamically. ([#10](#paper-10))
- **Addressing multi-file bugs in agentic auditing**: MJOLNIR (2611.27567) mentions that multi-file bugs depend on agents finding related code themselves, which auditing file clusters could address. ([#3](#paper-3))

### Experiments worth trying

*Proposal: hypotheses to test, not results.*

1. **Comparative analysis of decompiler efficiency in LLM pipelines** (medium effort): Validate the token cost reduction claims of Binary Ninja versus Ghidra across different obfuscation levels. ([#1](#paper-1))
   - Set up a controlled environment with 10 C binaries using varying obfuscation techniques from the Tigress suite.
   - Configure both Ghidra and Binary Ninja to connect via MCP as specified in artifacts of 2612.05213.
   - Run GPT 5.5 (or equivalent local model) on both toolchains with identical reasoning effort settings.
   - Measure token consumption, execution time, and functional equivalence rates for each binary.
   - Calculate the percentage reduction in tokens and identify specific obfuscation techniques where one decompiler significantly outperforms the other.
2. **Integration of TRACELIFT's verification chain into existing fuzzing workflows** (high effort): Test the effectiveness of the two-link verification chain (Z3 + Unicorn) in rejecting false positives from LLM-generated code. ([#2](#paper-2))
   - Implement the UNICORN + Z3 frontend as described in 2611.38722, recording per-fetch epoch-versioned snapshots.
   - Apply Lemma 1 pruning to remove zero-impact cones from a dataset of dynamically obfuscated binaries.
   - Integrate SIMBA's Boolean-lattice linear decomposition for MBA simplification into the pipeline.
   - Run LLM-generated code candidates through the two-link verifier and compare rejection rates against standard static analysis tools.
   - Document cases where the verification chain successfully rejects memorized lookup-table candidates that passed initial probes.
3. **Evaluation of ParseGap's typed execution plan in production coding agents** (medium effort): Assess the impact of replacing standard shell-invocation gates with typed execution plans on policy violation rates. ([#8](#paper-8))
   - Select a production coding agent from the eight studied in 2611.29546.
   - Implement the 'typed execution plan' IR and 'positive utility specifications' to replace the current shell-invocation gate.
   - Run differential testing using unmodified vendor checkers alongside GNU Bash 5.2 in isolated containers.
   - Execute a suite of policy-violating commands (e.g., those involving &#96;uniq&#96; or &#96;sed&#96; with file writes) and measure the reduction in violations.
   - Analyze fidelity mismatches related to PWD handling and command-substitution stdin binding to ensure output matching remains accurate.

## Methodology and coverage

{{< details title="How this digest was made" closed="true" >}}

**Coverage**

- arXiv submissions from November 13 to December 6, 2026 in cs.CR, cs.AR, cs.SE, cs.AI, cs.CL, cs.LG, plus 10 targeted topic searches. 8,651 unique papers were collected.
- Papers in the security-focused categories are always considered; papers from the large machine-learning categories are considered only if a keyword filter matches. Relevant papers filed elsewhere can be missed.

**Selection, ranking and scoring**

- **Quick relevance check:** 2,556 abstracts; the best 300 went on to detailed screening.
- **Detailed screening:** 300 abstracts were summarised and scored on the rubric.
- **Ranking:** the model compared papers about ten at a time (80 comparisons) using their abstract summaries. That order picks the papers in this digest and sets their rank.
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
