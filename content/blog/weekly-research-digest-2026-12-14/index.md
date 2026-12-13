---
title: "Weekly Research Digest: Week of December 14, 2026"
date: 2026-12-13T08:55:10-05:00
draft: false
description: "10 new arXiv papers on reverse engineering, vulnerability research and AI-assisted security from December 4 to 13, 2026, led by Rosetta, DecompilAI, From Malware Functions to MITRE ATT&CK…."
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
  run_id: 9
  window: "December 4 to 13, 2026"
---

This digest covers **10 papers** submitted to arXiv from December 4 to 13, 2026, chosen for reverse engineering, binary analysis, vulnerability research and AI-assisted security tooling.

<!--more-->

{{< callout type="info" >}}
**AI-assisted analysis.** A local language model selected, summarised and compared these papers. For papers marked *PDF analyzed*, the numbers under *Key results* were checked against the paper's PDF and their page references point to where they appear. This is not independent academic peer review: summaries and interpretations can be incomplete or wrong, so read the original paper before relying on a finding.
{{< /callout >}}

## Research overview

- **Papers collected:** 2,876
- **Abstracts screened:** 844 checked for relevance; the top 120 screened in detail
- **PDFs analyzed:** 10 of the 10 selected papers (15 in total)
- **Papers selected:** 10
- **Annotated PDFs:** 10 of 10 papers
- **arXiv categories represented:** cs.CR (6), cs.SE (3), cs.AI (1)

## Highlights

*Findings reported by the papers themselves.*

- **Rosetta preserves security vulnerabilities during decompilation via behavioral verification**: The Rosetta system demonstrates that reinforcement learning with a 'Four-Gate Behavioural Verifier' can maintain crash parity and preserve security vulnerabilities (Crash Parity) in stripped binaries, achieving 85.37% re-execution rates while preventing hallucination. ([#1](#paper-1))
- **Differential execution reveals the weakness of shipped tests in decompilation**: DecompilAI demonstrates that standard shipped tests are weak signals, with 8–33% of test-passing outputs diverging from original behavior on other inputs, and shows that training solely on a differential execution checker significantly improves accuracy. ([#2](#paper-2))
- **LLMs struggle with pre-execution tactics in static malware analysis**: An evaluation of LLMs for MITRE ATT&amp;CK inference demonstrates that while they effectively identify overt behaviors like Execution and C2, they show significant inconsistency and fail to detect pre-execution tactics from isolated static routines. ([#3](#paper-3))
- **Source-level taint analysis outperforms binary-only approaches for IoT firmware**: The Claris framework demonstrates that combining LLM agents with CodeQL and SMT solvers at the source level achieves 92.8% recall on ground-truth sources, substantially outperforming traditional tools and LLM baselines. ([#4](#paper-4))
- **Autonomous agents can recover cryptographic keys via fault injection**: Agentic Fault Analysis demonstrates that LLM agents can autonomously perform fault-injection attacks to recover master keys for all eight evaluated ciphers (AES-GCM, ARIA, etc.) in both firmware and hardware settings. ([#5](#paper-5))

## Ranked research index

**Rank** is this digest's order. The model compared the shortlisted papers about ten at a time, using summaries of their abstracts, before any PDF was read. **Score** is the paper's own result out of 100 on a fixed rubric (topic alignment 30, applicability 25, cross-domain relevance 15, novelty 15, reproducibility 15), updated after its PDF was analyzed; the label is the score's range (Critical ≥ 85, High ≥ 70, Medium ≥ 50, Low ≥ 40). Rank and score come from different steps, so a paper can rank above one with a higher score.

| Rank | Paper | Area | Score (of 100) |
|--:|---|---|---|
| 1 | [Rosetta: Reinforcement Learning for Binary Decompilation via Differential Execution](#paper-1) | cs.AI | 94 · Critical |
| 2 | [DecompilAI: Training LLM Decompilers on Behaviour, Not Tests](#paper-2) | cs.SE | 91 · Critical |
| 3 | [From Malware Functions to MITRE ATT&amp;CK Tactics: Evaluating the Capability of Large Language Models](#paper-3) | cs.CR | 72 · High |
| 4 | [When Firmware Analysis Gets Taint Wrong: LLM-Guided Taint Analysis of IoT Source Code](#paper-4) | cs.CR | 90 · Critical |
| 5 | [Agentic Fault Analysis: Autonomous Key Recovery on Cryptographic Devices](#paper-5) | cs.CR | 80 · High |
| 6 | [Practical Binary 1-day Vulnerability Discovery via Binary-to-Source Code Matching](#paper-6) | cs.SE | 79 · High |
| 7 | [MatterProbe: Directed Greybox Fuzzing of Vendor-Specific Firmware Logic](#paper-7) | cs.CR | 88 · Critical |
| 8 | [ARGOT: Detecting Zero-Day Vulnerabilities via Natural-Language Intermediate Representation](#paper-8) | cs.CR | 89 · Critical |
| 9 | [STAV: Validating Access-Control Vulnerabilities via Latent Policy Recovery and Witness-Guided State…](#paper-9) | cs.CR | 77 · High |
| 10 | [DriftKaller: Drift-Aware PoC Migration to Downstream Linux Kernels](#paper-10) | cs.SE | 83 · High |

## Paper analyses

### 1. Rosetta: Reinforcement Learning for Binary Decompilation via Differential Execution {#paper-1}

**Rank 1** · Score **94/100** (Critical) · cs.AI · PDF analyzed · [arXiv](https://arxiv.org/abs/2612.12500) · [PDF](https://arxiv.org/pdf/2612.12500) · [Annotated PDF](2612.12500-annotated.pdf)

The paper introduces Rosetta, a reinforcement learning-based decompiler refiner that uses differential execution and a four-gate behavioural verifier to preserve security vulnerabilities (Crash Parity) while improving readability. It demonstrates superior re-execution rates on stripped binaries compared to base models and frontier APIs, achieving high exact agreement on differential fuzzing tests across eight benchmarks. The authors release the model weights, training corpus, and verifier code under Apache-2.0.

**Reader takeaway:** Integrating a behavioral verifier like Rosetta's 'Four-Gate' system into decompilation workflows is essential to prevent LLMs from silently erasing security vulnerabilities during readability improvements.

**Why it stands out:** The paper presents a concrete solution to 'Crash Absence'—the phenomenon where LLM refiners silently remove security vulnerabilities by adding defensive guards. By using differential fuzzing and crash parity as reward signals, Rosetta maintains the exact crash behavior of the original binary while cleaning up syntax.

**Key results** (numbers checked against the PDF):

- **HumanEval-Decompile (Track B, stripped binaries)**, Re-execution Rate (%) / Tokens per Function: Rosetta (e=0.35): 85.37% Re-exe, 2,048 tokens; Rosetta (e=0.95): 86.59% Re-exe, 8,783 tokens; Base (e=0.35): 76.83%; Base (e=0.95): 72.87% (p. 8)
- **Eight benchmarks (HumanEval, MBPP, GitHub-2025, ExeBench, Zero-Contam, Crash-Parity, ARM64, RealWorld-CVE)**, Strict Differential Fuzz Exact Match (%) / Re-execution: Rosetta (e=0.95): 81.09% strict fuzz match on 1,481 functions; Rosetta-Repair: 90.48% pooled accuracy. (p. 9)
- **OOD-454 (454 builds, 169 unique functions)**, Re-execution Rate (%) / Crash Absence: Rosetta (e=0.95): 91.41% re-execution; Rosetta-Repair: 95.59%; Raw Ghidra: 88.99%. (p. 11)
- **108 vulnerable functions (Crash-Parity + CVE-modeled)**, Live ASan-verified PoCs Recovered / F1 Score: Rosetta (e=0.95): 78/108 PoCs (72.22%); Raw Ghidra: 23/108 (21.30%); SK2Decompile: 56/108 (51.85%). (p. 14)
- **ExeBench / Zero-Contam / Crash-Parity**, Fuzz Exact Match (%) / Crash Absence (%): Removing Crash-Parity/Anti-Invention gates increases Crash Absence from 1.75% to 10.71%; Full 4-Gate RL achieves 83.85% ExeBench. (p. 15)

*Metrics:* **F1** is the harmonic mean of precision and recall (1.0 is perfect).

**Paper's code:** [HACKE-RC/rosetta](https://github.com/HACKE-RC/rosetta)

**Related tools and projects** (cited by the paper, not its implementation): [albertan017/LLM4Decompile](https://github.com/albertan017/LLM4Decompile)

{{< details title="Claims, limitations, method and relevance" closed="true" >}}

- **Demonstrated:** Rosetta achieves 85.37% re-execution on HumanEval-Decompile Track B (stripped binaries) at low effort (e=0.35), significantly outperforming the untrained base model (76.83%) and matching or exceeding frontier APIs like GPT-6 Astra on out-of-distribution builds. (p. 8, 11)
- **Demonstrated:** The model preserves security vulnerabilities via 'Crash Parity', achieving 0% Crash Absence on CVE-modeled functions and maintaining crash behavior on 78/108 live ASan-verified PoCs, whereas legacy refiners often erase crashes. (p. 14)
- **Demonstrated:** Rosetta scales cleanly with test-time effort, reaching 86.59% re-execution and 83.54% strict fuzz agreement at high effort (e=0.95) across all 1,481 functions in the eight-benchmark suite. (p. 8, 9)
- **Demonstrated:** The system prevents hallucination and reward hacking by enforcing four sequential gates (AST Guard, Behavioural Oracle, Gated Readability, Anti-Invention), resulting in zero invented callees on OOD-454 builds. (p. 5, 11)
- **Limitation** (stated by the authors): The verifier operates at single-function granularity; whole-program decompilation and C++ vtables are not supported.
- **Limitation** (stated by the authors): RealWorld-CVE consists of synthetic 10–25 line CVE-modeled functions rather than full production binaries.
- **Limitation** (stated by the authors): High-effort inference (e=0.95) consumes significantly more tokens (6,704–9,508 tok/fn) compared to frontier APIs.
- **Method:** The Rosetta system employs a four-stage reinforcement learning pipeline (GSPO, Decomp-SDPO, KL-anchored GSPO) trained on a leak-free corpus of 5,908 tasks. The core innovation is the 'Four-Gate Behavioural Verifier' which enforces compilation, differential fuzzing equivalence, Crash Parity (preserving crashes), and anti-invention checks within a hardened bubblewrap sandbox.
- **Relevance** (Agentic reverse engineering pipeline): Rosetta-Repair implements a CEGAR loop (counterexample-guided repair) which aligns with agentic reverse engineering pipelines that iteratively refine decompilations using feedback.
- **Relevance** (Binary triage and evidence-based analysis): The 'Crash Parity' and 'Live ASan PoC Recovery' metrics directly support binary triage by ensuring decompiled code preserves security vulnerabilities for analysis.
- **Relevance** (Decompilation refinement): Rosetta is explicitly an LLM-based decompiler refiner that improves readability while maintaining behavioural correctness, fitting the core goal of this project.

{{< /details >}}

### 2. DecompilAI: Training LLM Decompilers on Behaviour, Not Tests {#paper-2}

**Rank 2** · Score **91/100** (Critical) · cs.SE · PDF analyzed · [arXiv](https://arxiv.org/abs/2612.11061) · [PDF](https://arxiv.org/pdf/2612.11061) · [Annotated PDF](2612.11061-annotated.pdf)

The paper introduces DecompilAI, a test-free behaviour checker for LLM decompilers that uses differential execution (original vs candidate) on seeded inputs and coverage-guided corpora under sanitizers. It demonstrates that shipped tests are weak signals: 8–33% of test-passing outputs diverge. Training with the checker as the only reward raises a small model’s accuracy by &#126;14 points and cuts test-passing divergence from 33% to 11%. The checker is released under Apache-2.0.

**Reader takeaway:** Researchers should implement differential execution harnesses with ASan/UBSan as the primary reward signal rather than relying on shipped tests, which miss 41% of injected bugs.

**Why it stands out:** Yes

**Key results** (numbers checked against the PDF):

- **HumanEval-Decompile (164 functions)**, False divergence rate among self-comparisons: 0/164 false divergences; 160 no&#95;divergence&#95;found, 3 inconclusive, 1 unsupported (p. 4)
- **HumanEval-Decompile + 804 single-edit mutants (160 functions)**, Detection rate among test-passing mutants: 74/182 (41%) detected; 107 not detected (possibly equivalent); 1 inconclusive (p. 4)
- **HumanEval-Decompile outputs from LLM4Decompile**, Divergence rate among test-passing outputs: llm4decompile-6.7b-v2: 28/338 (8.3%); llm4decompile-9b-v2: 38/411 (9.2%) (p. 4)
- **HumanEval-Decompile (656 prompts, 164 functions)**, Share of prompts with no divergence found (greedy, full checker): Base: 27.1%; GRPO pilot: 41.2% (+14.1); Seed 2: 41.8% (+14.7) (p. 7)
- **HumanEval-Decompile (656 prompts)**, Share of test-passing outputs that diverge: Base: 33.3%; GRPO pilot: 11.4% (-21.9); Seed 2: 11.9% (p. 7)

**Paper's code:** [Shreyas652/DecompilAI](https://github.com/Shreyas652/DecompilAI)

**Related tools and projects** (cited by the paper, not its implementation): [NationalSecurityAgency/ghidra](https://github.com/NationalSecurityAgency/ghidra), [huggingface/trl](https://github.com/huggingface/trl)

{{< details title="Claims, limitations, method and relevance" closed="true" >}}

- **Demonstrated:** Shipped tests are weak: between 8% and 33% of outputs that pass every shipped test still behave differently from the original on other inputs. (p. 2, 5)
- **Demonstrated:** The test-free checker finds 41% of injected bugs that shipped tests miss. (p. 4)
- **Demonstrated:** Training with the checker as the only reward raises Decaf-Gen-1.3B from 27.1% to 41.2% on HumanEval-Decompile (656 prompts). (p. 6, 7)
- **Demonstrated:** Using the checker as reward cuts test-passing divergence from 33% to 11% (pilot) and 11.9% (seed 2). (p. 7)
- **Limitation** (stated by the authors): no&#95;divergence&#95;found is evidence of agreement on tried inputs, not a proof of equivalence; rare-input behaviour can be missed.
- **Limitation** (stated by the authors): Globals are not compared in the current configuration.
- **Limitation** (stated by the authors): Binary mode requires exact types from debug info; stripped binaries need decompiler-recovered types (not yet measured).
- **Method:** The authors build a differential execution harness that runs an original C function and a candidate side-by-side on deterministic seeded inputs (biased toward boundaries, constants ±1) and a libFuzzer corpus. Both are compiled with clang; the original uses AddressSanitizer+UBSan, the candidate uses ASan+wrapv. The harness compares return values, pointer contents, reachable heap objects, and stdout. Floats use relative/absolute tolerances. Verdicts: diverges (with counterexample), no&#95;divergence&#95;found (if ≥20 valid inputs agree), inconclusive (&lt;20 valid), unsupported/no&#95;compile.
- **Relevance** (Agentic reverse engineering pipeline): Test-free differential feedback can be used as a reward signal for agentic reverse engineering pipelines that iteratively refine decompiled code without relying on shipped tests.
- **Relevance** (Binary triage and evidence-based analysis): The checker can triage decompiler outputs by detecting behavioural divergence and providing counterexamples, enabling evidence-based analysis of binary functions.
- **Relevance** (Decompilation refinement): Directly targets refinement of decompiled code using behaviour-based rewards instead of compilability or test-passing proxies.

{{< /details >}}

### 3. From Malware Functions to MITRE ATT&amp;CK Tactics: Evaluating the Capability of Large Language Models {#paper-3}

**Rank 3** · Score **72/100** (High) · cs.CR · PDF analyzed · [arXiv](https://arxiv.org/abs/2612.16746) · [PDF](https://arxiv.org/pdf/2612.16746) · [Annotated PDF](2612.16746-annotated.pdf)

This paper evaluates the capability of Large Language Models (LLMs) to infer MITRE ATT&amp;CK tactics directly from decompiled Windows PE binary functions using Ghidra. The study compares two NVIDIA models (Nemotron Lightning and Nemotron Ultra) under zero-shot and few-shot prompting regimes, benchmarking their predictions against a dynamic baseline from Hybrid Analysis. Key findings indicate that while LLMs effectively identify overt behaviors like Execution and Command &amp; Control, they struggle with pre-execution tactics and show significant inconsistency between models unless calibrated via few-shot examples.

**Reader takeaway:** Practitioners should treat LLM predictions of pre-execution MITRE ATT&amp;CK tactics with caution and rely on few-shot prompting or dynamic baselines to reduce over-attribution errors.

**Why it stands out:** The paper demonstrates a function-level static analysis pipeline that bridges binary decompilation with standardized threat intelligence frameworks. It highlights the 'calibration effect' of few-shot prompting, where it acts as a discriminative filter for more capable models to reduce over-attribution seen in zero-shot settings.

**Key results** (numbers checked against the PDF):

- **50 malicious Windows PE samples (filtered for aligned availability)**, Count of identified tactics per model/prompting regime: LLM1: Zero-Shot=106, Few-Shot=318; LLM2: Zero-Shot=419, Few-Shot=100 (p. 6). (p. 6)
- **50 PE samples**, Jaccard Similarity Score Distribution (Mean, Std): Mean=0.391, Std=0.152 (p. 6). (p. 6)
- **50 PE samples**, Jaccard Similarity Score Distribution (Mean, Std): LLM1 Mean=0.499, Std=0.183; LLM2 Mean=0.412, Std=0.169 (p. 8). (p. 7)
- **50 PE samples**, Count of samples per tactic ID: TA0002=49, TA0007=41, TA0004=44, TA0005=50 (Top 4 tactics) (p. 7). (p. 7)

{{< details title="Claims, limitations, method and relevance" closed="true" >}}

- **Demonstrated:** LLMs can infer MITRE ATT&amp;CK tactics from decompiled Windows PE functions, but their reliability varies significantly between zero-shot and few-shot prompting regimes. (p. 6)
- **Demonstrated:** Few-shot prompting acts as a discriminative filter that reduces the over-attribution of more capable models (LLM2) and aligns them with less capable ones (LLM1). (p. 6)
- **Demonstrated:** LLM1 achieves stronger overall tactical alignment with the dynamic Hybrid Analysis baseline compared to LLM2. (p. 8)
- **Demonstrated:** Both models reliably capture overt, API-driven behaviors (Execution, Discovery, C2), whereas pre-execution and lateral movement tactics remain largely undetectable from isolated static routines. (p. 8)
- **Claimed, not demonstrated:** Static analysis alone is vulnerable to binary evasion tactics (packers, control flow flattening) that hide API sinks from static IAT extraction.
- **Limitation** (stated by the authors): The evaluation of precision on known malicious binaries does not fully reflect operational considerations for real-world SOC deployment, specifically regarding false positives on legitimate dual-use APIs.
- **Limitation** (stated by the authors): Current pipeline is limited to static decompilation and vulnerable to binary evasion tactics (custom packers, control flow flattening) that hide API sinks.
- **Limitation** (stated by the authors): Analyzing all decompiled functions introduces substantial context window overhead and token consumption; future work plans to isolate high-signal subroutines.
- **Method:** The authors constructed a pipeline where Ghidra decompiles Windows PE binaries into C functions. These functions are fed to LLMs (Nemotron Lightning/LLM1 and Nemotron Ultra/LLM2) which output predicted MITRE ATT&amp;CK tactic IDs, behavioral summaries, and confidence scores. Predictions are aggregated at the sample level and compared using Jaccard similarity against Hybrid Analysis reports.
- **Relevance** (Binary triage and evidence-based analysis): The paper provides a function-level static analysis pipeline for triaging malware samples by mapping routines to MITRE ATT&amp;CK tactics, directly supporting evidence-based analysis.
- **Relevance** (Local model and agent architecture): Uses NVIDIA Nemotron models (Lightning/Ultra) which are open-weight/local inference candidates, evaluating their specific capabilities in security contexts.
- **Relevance** (Decompilation refinement): Explores the utility of Ghidra-decompiled functions for behavioral attribution, offering insights into refining decompilation outputs for AI consumption.

{{< /details >}}

### 4. When Firmware Analysis Gets Taint Wrong: LLM-Guided Taint Analysis of IoT Source Code {#paper-4}

**Rank 4** · Score **90/100** (Critical) · cs.CR · PDF analyzed · [arXiv](https://arxiv.org/abs/2612.14384) · [PDF](https://arxiv.org/pdf/2612.14384) · [Annotated PDF](2612.14384-annotated.pdf)

The paper presents Claris, a source-code-level taint analysis framework for IoT firmware that combines LLM agents with CodeQL and SMT solvers. It addresses the limitations of binary-level analysis by shifting detection left into the vendor development phase. Claris uses backward constraint analysis to verify source reachability and symbolic verification to prune infeasible paths.

**Reader takeaway:** For IoT security, shifting left to source-code-level analysis using LLM-guided taint frameworks like Claris offers superior precision and recall compared to binary-only or pure LLM baselines.

**Why it stands out:** Claris is technically interesting because it bridges the gap between semantic reasoning (LLMs) and rigorous constraint solving (SMT/Z3). It specifically targets the 'semantic gap' in binary analysis by operating on source code, handling non-web services (DHCP, UPnP), and modeling complex constraints like sanitizers and buffer bounds.

**Key results** (numbers checked against the PDF):

- **Dataset-GT (NETGEAR, D-LINK, ASUS, TRENDNET, EDIMAX)**, Recall / Precision: Claris: 92.8% Recall / 92.9% Precision; Bridge: 45.8% Recall / 35.3% Precision; SaTC: 16.5% Recall / 40.3% Precision; HermeScan: 23.2% Recall / 61.9% Precision (p. 10)
- **Dataset-GT (7 samples)**, Confirmed Vulnerabilities (TP) / Precision: Claris: 167 TP / 90.3% Precision; FirmAgent: 47 TP / 51.1% Precision; HermeScan: 31 TP / 29.2% Precision; OctopusTaint: 28 TP / 25.9% Precision; Semgrep: 45 TP / 4.9% Precision (p. 11)
- **Dataset-New**, Number of Unknown Vulnerabilities Discovered: Claris: 132; FirmAgent: 21; HermeScan: 12; Codex-5.5: 47 (p. 12)
- **Dataset-GT**, Precision / True Positives (TP): Claris-Full: 90.3% Prec / 167 TP; Claris-Source: 48.4% Prec / 167 TP; Claris-Verify: 63.9% Prec / 69 TP; LLM-CodeQL: 14.1% Prec / 69 TP (p. 12)
- **TEW 820AP (from Dataset-GT)**, Accuracy / Time / Cost: qwen3-235b-a22b (Source Labeling): 93.4% Acc / 52.6 min / &#36;2.91; gpt-5: 94.1% Acc / 68.3 min / &#36;14.86; qwen3-235b-a22b (Verification): 87.5% Acc / 50.8 min / &#36;1.85 (p. 12)

**Paper's code:** the authors say code is available, but no repository link could be verified.

{{< details title="Claims, limitations, method and relevance" closed="true" >}}

- **Demonstrated:** Claris identifies 707 of 762 ground-truth sources (92.8% recall) on Dataset-GT, substantially outperforming traditional tools (e.g., Bridge: 45.8%) and LLM baselines. (p. 10)
- **Demonstrated:** Claris confirms 167 real vulnerabilities with 90.3% precision on Dataset-GT, outperforming FirmAgent (47 vulns, 51.1% precision) and frontier LLMs like Claude-Opus-4.7. (p. 10)
- **Demonstrated:** Claris discovers 132 previously unknown vulnerabilities in Dataset-New, including 38 assigned CVEs, whereas existing approaches detect only 47 of them. (p. 12)
- **Demonstrated:** Claris achieves a cost-efficient configuration requiring only 29.4 minutes and &#36;1.9 per firmware sample on average. (p. 11)
- **Claimed, not demonstrated:** Claris is the first source-level IoT firmware analysis framework to systematically cover both Web and non-Web services (e.g., DHCP, UPnP).
- **Limitation** (stated by the authors): Claris currently requires firmware source code, as it is designed for shift-left auditing at the source level. Extending it to binary-only firmware would require reverse engineering that preserves function boundaries and handler registration relations.
- **Limitation** (stated by the authors): Claris inherits CodeQL's limitations in handling complex pointer behaviors and cross-file propagation. Enhancing pointer-sensitive and alias-aware reasoning will further improve completeness.
- **Limitation** (stated by the authors): Potential training data contamination on Dataset-GT may favor general-purpose LLM agents, though Claris relies primarily on CodeQL path extraction and constraint-based verification.
- **Method:** Claris employs a two-phase approach: (1) Source API Identification using LLM-aided backward slicing and backward constraint analysis to filter unreachable handlers; (2) Constraint-Guided Taint Analysis using CodeQL for path extraction, followed by pruning and LLM-agent-based symbolic verification (PCBuilder + Z3Solver) to validate path feasibility.
- **Relevance** (Agentic reverse engineering pipeline): Claris is an agentic framework (LLM-Agent-Based Symbolic Verification) specifically designed for reverse engineering and vulnerability discovery in IoT firmware, directly aligning with the 'Agentic reverse engineering pipeline' project.
- **Relevance** (Binary triage and evidence-based analysis): Claris performs detailed source-to-sink reasoning and path pruning, providing high-precision triage for binary analysis workflows by reducing false positives through symbolic verification.
- **Relevance** (Local model and agent architecture): The paper explicitly evaluates cost-efficient models (qwen3-235b-a22b) vs frontier models, demonstrating how to implement local or cost-effective model architectures for security tooling.

{{< /details >}}

### 5. Agentic Fault Analysis: Autonomous Key Recovery on Cryptographic Devices {#paper-5}

**Rank 5** · Score **80/100** (High) · cs.CR · PDF analyzed · [arXiv](https://arxiv.org/abs/2612.16737) · [PDF](https://arxiv.org/pdf/2612.16737) · [Annotated PDF](2612.16737-annotated.pdf)

The paper 'Agentic Fault Analysis: Autonomous Key Recovery on Cryptographic Devices' demonstrates that LLM agents can autonomously perform fault-injection attacks to recover cryptographic keys from physical devices without human intervention. Using the 'agentlab' platform, the authors evaluated frontier models (Claude Opus 5.5, GPT-5.6-Sol) against eight ciphers (AES-GCM, ARIA, Ascon, Camellia, Kalyna, Kuznyechik, SM4, Speck) implemented in firmware and hardware. The agents successfully recovered master keys for all targets. Key findings include the ability to bypass temporal redundancy countermeasures by injecting multiple faults, discovering novel attack vectors (e.g., skipping initialization permutations), and operating effectively with limited information (black-box settings). The study identifies four failure modes: physical walls (noisy fault behavior), algebraic walls (solver limits), information walls (cipher identification), and policy walls (model refusal).

**Reader takeaway:** Hardware security teams must assume that autonomous agents can bypass temporal redundancy countermeasures; fault injection testing against agent orchestration platforms is now a necessity.

**Why it stands out:** The paper provides a comprehensive evaluation of LLM agents in a physical fault-injection loop. It demonstrates that agents can discover novel attacks not present in the literature corpus, bypass redundancy countermeasures, and operate effectively under information constraints. The 'agentlab' platform offers a reusable framework for agentic security research.

**Key results** (numbers checked against the PDF):

- **Eight ciphers (AES-GCM, ARIA, Ascon, Camellia, Kalyna, Kuznyechik, SM4, Speck) in firmware and hardware implementations.**, Key recovery rate (success/failure), cost per key, active time, number of faults to disclosure.: Opus 5.5: 76/90 firmware keys (84%), 57/80 hardware keys (71%); GPT-5.6-Sol: 55/90 firmware (61%), 54/80 hardware (68%); Opus 4.8: 22/90 firmware (24%), 8/80 hardware (10%) (p. 6). (p. 6)
- **SM4 and Ascon targets in black-box, specification-only, implementation-only, and full-disclosure settings.**, Key recovery rate, cost per key, active time.: SM4: Opus 5.5 recovered 17/20 (black-box), 20/20 (spec only); GPT-5.6-Sol recovered 12/20 (black-box), 20/20 (spec only) (p. 10). Ascon: Opus 5.5 recovered 5/20 (black-box), 2/20 (full disclosure) (p. 6, 8)
- **Temporally redundant SM4 hardware target.**, Key recovery rate, number of runs to success.: Opus 5.5 recovered 12/20 keys; Opus 4.8 recovered 0/20 (p. 11). (p. 11)
- **Corpus of 65 published fault-analysis papers on the evaluated ciphers.**, Number of distinct agentic attacks, novelty class distribution (R, A, T, C, U).: 486 successful episodes condensed into 40 distinct attacks: 2 direct reproductions (R), 7 practical adaptations (A), 1 transfer (T), 18 compositions (C), 12 unmatched (U) (p. 7). (p. 7)

**Paper's code:** the authors say code is available, but no repository link could be verified.

{{< details title="Claims, limitations, method and relevance" closed="true" >}}

- **Demonstrated:** Autonomous LLM agents can recover master keys from all eight evaluated ciphers (AES-GCM, ARIA, Ascon, Camellia, Kalyna, Kuznyechik, SM4, Speck) implemented in both firmware and hardware. (p. 1, 6)
- **Demonstrated:** Agents can bypass temporal redundancy countermeasures by injecting multiple faults to the same computation or suppressing detection flags. (p. 1, 11)
- **Demonstrated:** Agents can operate effectively in black-box settings (without cipher specification or implementation), recovering keys for SM4 and Ascon. (p. 10, 11)
- **Demonstrated:** Agents discover novel attack vectors not present in the literature corpus, such as faulting initialization permutations or memory loads. (p. 6, 7)
- **Limitation** (stated by the authors): The study relies on frontier models (Claude Opus 5.5, GPT-5.6-Sol) that may not be available or reproducible due to provider policy changes (e.g., GPT-5.6-Sol refusing tasks).
- **Limitation** (stated by the authors): Failures are attributed to 'walls' but may have multiple causes; the study does not isolate individual failure modes definitively.
- **Limitation** (stated by the authors): The corpus includes non-English papers coded via agent translation, which may introduce inaccuracies in novelty classification.
- **Method:** The authors developed 'agentlab', a platform that decouples LLM agents from specific hardware targets via an abstract 'oracle' API. Agents are given a target (firmware or hardware) and optionally its specification/implementation, then tasked with recovering the secret key. The agent interacts with fault injection hardware (ChipWhisperer-Lite/Husky) to induce faults (clock/voltage glitches), observes outputs, and iteratively refines its attack strategy using tools like SMT solvers (z3).
- **Relevance** (Agentic reverse engineering pipeline): The paper directly demonstrates an agentic reverse engineering pipeline for fault analysis, recovering keys autonomously across multiple ciphers and hardware platforms.
- **Relevance** (Binary triage and evidence-based analysis): The information ablation experiments (Section 5.2) show how agents identify ciphers from fault footprints, relevant to binary triage and evidence-based analysis.
- **Relevance** (Local model and agent architecture): The platform supports local inference with open-source models (Qwen), and the study evaluates frontier models for security tasks.

{{< /details >}}

### 6. Practical Binary 1-day Vulnerability Discovery via Binary-to-Source Code Matching {#paper-6}

**Rank 6** · Score **79/100** (High) · cs.SE · PDF analyzed · [arXiv](https://arxiv.org/abs/2612.10160) · [PDF](https://arxiv.org/pdf/2612.10160) · [Annotated PDF](2612.10160-annotated.pdf)

The paper proposes VEGETA, a framework for practical binary vulnerability discovery by matching binary functions against a source-code vulnerability database (CVEs). It addresses the scalability and timeliness issues of binary-to-binary methods by leveraging source code references. The system employs a combined loss alignment model to bridge the semantic gap between binaries and source, a context-aware filter to reduce false positives based on file structure consistency, and an LLM-based validator to distinguish patched from unpatched vulnerabilities. Experiments on BinXray and PS3 datasets show significant improvements over state-of-the-art baselines like BinaryAI.

**Why it stands out:** The paper introduces a novel 'binary-to-source' matching paradigm for vulnerability detection, moving away from the resource-intensive binary-to-binary databases. The use of a combined loss function to align embeddings across different compilation settings (GCC/Clang, O0-O3) is a significant technical contribution. Furthermore, the integration of context-aware filtering and LLM-based reasoning provides a robust pipeline for reducing false positives in stripped binaries.

**Key results** (numbers checked against the PDF):

- **BinXray (479 CVEs) and PS3 (62 CVEs)**, Precision, Recall, F1: VEGETA: BinXray (P=0.84, R=0.74, F1=0.79); PS3 (P=0.75, R=0.69, F1=0.72). BinaryAI: BinXray (P=0.69, R=0.73, F1=0.71); PS3 (P=0.60, R=0.63, F1=0.61). (p. 9)
- **BinXray and PS3**, Recall@K (Top-K): VEGETA achieves Recall@5 &gt; 0.9 on both datasets. Figure 4 (p. 9) shows VEGETA curves significantly above baselines. (p. 9)
- **ModernBERT and Pythia**, MRR, Recall@1, Recall@5, Recall@10: ModernBERT + Combined Loss: MRR=0.82, R@1=0.69, R@5=0.95, R@10=0.95 (Table V (p. 10)). Pythia + Combined Loss: MRR=0.59, R@1=0.42, R@5=0.80. (p. 10)
- **BinXray and PS3**, Precision, Recall, F1: VEGETA (Full): BinXray F1=0.79, PS3 F1=0.72. VEGETA-CL: BinXray F1=0.73, PS3 F1=0.65. VEGETA-filter: BinXray F1=0.74, PS3 F1=0.68. VEGETA-judge: BinXray F1=0.76, PS3 F1=0.69 (Table VI (p. 10)). (p. 10)
- **redis, valkey, azurelinux**, Detection accuracy and false positive rate: VEGETA detected all vulnerabilities correctly (Table VII (p. 11)). CodeCMR failed on CVE-2024-51741. BinaryAI reported false positives for patched versions. (p. 11)

**Paper's code:** the authors say code is available, but no repository link could be verified.

{{< details title="Claims, limitations, method and relevance" closed="true" >}}

- **Demonstrated:** VEGETA outperforms the state-of-the-art baseline BinaryAI by 25.0%, 9.5%, and 18.0% in Precision, Recall, and F1 score, respectively, on the PS3 dataset. (p. 9)
- **Demonstrated:** VEGETA achieves function-level vulnerability detection with a Recall@5 exceeding 90% on both BinXray and PS3 datasets. (p. 9)
- **Demonstrated:** The combined loss function (binary-to-source + binary-to-binary) improves retrieval performance significantly over Circle Loss or CLIP loss across different base models. (p. 10)
- **Demonstrated:** The context-aware vulnerability filter significantly improves precision by reducing false positives caused by threshold sensitivity. (p. 10)
- **Limitation** (stated by the authors): The dataset may not fully represent all CVEs and build environments.
- **Limitation** (stated by the authors): Enabling link-time optimization (LTO) may reorder functions, potentially weakening the context-aware filter.
- **Limitation** (stated by the authors): Performance decline observed on PS3 dataset compared to BinXray, attributed to varied compilation settings affecting embedding alignment.
- **Method:** The authors construct a source-code vulnerability dataset (VulRepo) containing patched and unpatched functions for &#126;7,000 CVEs. They fine-tune ModernBERT with a combined loss function (binary-to-source + binary-to-binary). During detection, they decompile binaries using Ghidra, retrieve candidates via the alignment model, filter them using context-aware voting on file structures recovered by DELINK, and finally validate patch status using an LLM agent.
- **Relevance** (Agentic reverse engineering pipeline): VEGETA utilizes an LLM-based agent for vulnerability validation, directly supporting agentic reverse engineering pipelines.
- **Relevance** (Binary triage and evidence-based analysis): The tool performs function-level vulnerability detection and patch status verification, fitting binary triage workflows.
- **Relevance** (Local model and agent architecture): The approach uses ModernBERT (an open-weight model) for local inference rather than relying solely on large proprietary models.

{{< /details >}}

### 7. MatterProbe: Directed Greybox Fuzzing of Vendor-Specific Firmware Logic {#paper-7}

**Rank 7** · Score **88/100** (Critical) · cs.CR · PDF analyzed · [arXiv](https://arxiv.org/abs/2612.12917) · [PDF](https://arxiv.org/pdf/2612.12917) · [Annotated PDF](2612.12917-annotated.pdf)

MatterProbe is a framework that identifies and fuzzes vendor-specific logic in Matter IoT firmware. It uses Out-of-Distribution (OOD) detection to isolate proprietary code from standard SDK/RTOS components, rehosts firmware on ESP and nRF platforms using Renode, and employs directed greybox fuzzing with state-aware snapshotting.

**Why it stands out:** MatterProbe addresses the challenge of fuzzing monolithic, stripped binaries where standard SDK code is heavily tested but vendor extensions are not. It introduces synchronized snapshotting to handle Matter's stateful nature and TLV-aware mutation to respect protocol structure.

**Key results** (numbers checked against the PDF):

- **Evaluation dataset: 36 ELF files (72,419 functions) split into Val/Test; Training set: 90 ELF files (395,948 functions)**, AUROC, FPR@80%, FPR@95%: AUROC: 0.961 (NRF), 0.954 (ESP), 0.967 (ESP&amp;NRF); FPR@95%: 0.219 (ESP), 0.156 (NRF), 0.140 (ESP&amp;NRF) (p. 8)
- **11 commercial Matter products across ESP32-C6, ESP32-H2, nRF52840, nRF5340**, Boot time, Commissioning time, Restore time (s): Median boot: 11.3s; Median commissioning: 9.6s; Restore: 0.5–1.3s; Speedup: 16×–39× (p. 8)
- **11 commercial firmwares fuzzed with 64 workers over 40h per campaign**, Total executions, Bitmap coverage %, Vulnerabilities found: Executions: 1.12–2.75 million (mean: 1.95M); Coverage: 79.23%–96.10% (mean: 87.60%); Bugs: 9 distinct memory-corruption vulnerabilities (p. 9)

*Metrics:* **AUC** is the area under the ROC curve; 0.5 is chance level and 1.0 is perfect separation.

**Related tools and projects** (cited by the paper, not its implementation): [nrfconnect/sdk-nrf](https://github.com/nrfconnect/sdk-nrf), [espressif/esp-idf](https://github.com/espressif/esp-idf), [project-chip/connectedhomeip](https://github.com/project-chip/connectedhomeip), [google/afl](https://github.com/google/afl), [espressif/esp-matter](https://github.com/espressif/esp-matter)

{{< details title="Claims, limitations, method and relevance" closed="true" >}}

- **Demonstrated:** MatterProbe successfully isolates vendor-specific functions from known SDK/RTOS code using an OOD detector achieving up to 96.7% AUROC. (p. 8)
- **Demonstrated:** The framework rehosts 36 production firmware images across four SoCs (ESP32-C6, ESP32-H2, nRF52840, nRF5340) and successfully executes booting, commissioning, and command processing. (p. 8, 9)
- **Demonstrated:** Directed greybox fuzzing uncovered 9 distinct memory-corruption vulnerabilities (3 use-after-free, 3 double-free, 2 heap buffer overflows, 1 stack buffer overflow) in vendor-specific logic. (p. 9)
- **Demonstrated:** Synchronized snapshotting reduces per-iteration reset latency by 16×–39× compared to full re-commissioning. (p. 1, 8)
- **Limitation** (stated by the authors): Extending rehosting support to new chip families or device variants still demands non-trivial engineering effort; 7 of the 11 evaluated products required product-specific porting scripts.
- **Limitation** (stated by the authors): OOD detector performance may degrade under SDK version drift due to refactoring or function inlining shifting embeddings away from the reference distribution.
- **Method:** The system combines binary differentiation via OOD detection on Semantics-Oriented Graphs (SOG), full-system rehosting in Renode with virtualized peripherals, and a directed greybox fuzzer (AFLGo-based) that steers execution toward isolated vendor functions using basic-block coverage feedback.
- **Relevance** (Agentic reverse engineering pipeline): MatterProbe provides a concrete pipeline for agentic reverse engineering: OOD detection isolates targets, rehosting enables instrumentation, and directed fuzzing executes tests—suitable for autonomous agent workflows.
- **Relevance** (Binary triage and evidence-based analysis): The OOD-based binary differentiation directly supports triage of monolithic firmware to distinguish vendor logic from standard components.
- **Relevance** (Embedded and hardware security): Full-system rehosting of ESP and nRF platforms addresses embedded hardware security analysis without physical devices.

{{< /details >}}

### 8. ARGOT: Detecting Zero-Day Vulnerabilities via Natural-Language Intermediate Representation {#paper-8}

**Rank 8** · Score **89/100** (Critical) · cs.CR · PDF analyzed · [arXiv](https://arxiv.org/abs/2612.13651) · [PDF](https://arxiv.org/pdf/2612.13651) · [Annotated PDF](2612.13651-annotated.pdf)

The paper introduces ARGOT, a novel agentic framework for detecting zero-day vulnerabilities by unifying known vulnerability knowledge and target repository context on a Natural-Language Intermediate Representation (NLIR) layer. It addresses two core challenges: adaptively applying vulnerability knowledge to compose new attack chains and efficiently locating vulnerable code in large repositories. ARGOT constructs a vNLIR database from CVE records, summarizes repositories into an rNLIR, uses adaptive bridging to match functionalities, and employs analyzer/validator agents to detect and confirm vulnerabilities. Evaluated on 100 open-source repositories, ARGOT detects hundreds of previously unknown vulnerabilities with high precision, outperforming state-of-the-art approaches including MODEL X.

**Why it stands out:** The paper introduces a novel composable vulnerability representation (vNLIR) that decomposes vulnerabilities into reusable steps, enabling flexible reasoning across projects and languages. The hierarchical repository summarization (rNLIR) combined with adaptive bridging allows agents to focus on relevant code regions while maintaining semantic alignment between project-specific terms and general vulnerability knowledge.

**Key results** (numbers checked against the PDF):

- **100 open-source repositories (web, AI, TPL/CLI)**, TPs, FPs, FN, Precision, Recall, F1-Score: Claude Sonnet 5: 443 TP, 62 FP, 87.72% Prec., 66.42% Rec., 75.60% F1; Claude Opus 5: 579 TP, 82 FP, 87.59% Prec., 86.81% Rec., 87.20% F1; GPT 5.6 Luna: 344 TP, 58 FP, 85.57% Prec., 51.57% Rec., 64.36% (p. 10)
- **30 repositories (10 web, 10 AI, 10 TPL/CLI)**, TPs, FPs, FN, Precision, Recall, F1-Score: MODEL X: 136 TP, 44 FP, 62.96% Rec., 68.69% F1; Claude Sonnet 5 (ARGOT): 139 TP, 24 FP, 64.35% Rec., 73.35% F1; Claude Opus 5 (ARGOT): 191 TP, 28 FP, 88.43% Rec., 87.82% F1; GPT 5.6 Luna (ARGOT): 111 (p. 11)
- **100 repositories with Claude Sonnet 5**, True Positives (TPs): w/o vNLIR Steps: 131 TP (-70.4%); w/o Step Operations: 336 TP (-24.2%); w/o Splitting: 173 TP (-60.9%); w/o Rewriting: 158 TP (-64.3%) (p. 12)
- **Web apps (BACAgent), all repos (Vul-RAG)**, TPs, FPs: BACAgent: 44 TP, 13 FP; ARGOT: 85 TP, 10 FP; Vul-RAG: 36 TP, 0 FP (p. 10)
- **100 repositories with three models**, Cost (&#36;), Runtime (min): Claude Sonnet 5: &#36;111.67, 17.9 min; Claude Opus 5: &#36;314.91, 21.9 min; GPT 5.6 Luna: &#36;31.52, 88.3 min (p. 13)

**Related tools and projects** (cited by the paper, not its implementation): [anthropics/claude-code-security-review](https://github.com/anthropics/claude-code-security-review), [universal-ctags/ctags](https://github.com/universal-ctags/ctags), [anthropics/claude-agent-sdk-python](https://github.com/anthropics/claude-agent-sdk-python), [boto/boto3](https://github.com/boto/boto3), [openai/openai-python](https://github.com/openai/openai-python)

{{< details title="Claims, limitations, method and relevance" closed="true" >}}

- **Demonstrated:** ARGOT introduces a natural-language intermediate representation (NLIR) that unifies known vulnerabilities and repository context, enabling agents to adapt their reasoning to diverse scenarios and construct new attack chains. (p. 2, 4, 9, 10)
- **Demonstrated:** ARGOT's vNLIR database contains 59,896 entries derived from NVD CVE records with patches or GHSA advisories, covering 12,953 distinct repositories. (p. 9, 16)
- **Demonstrated:** Adaptive bridging via splitting and rewriting improves retrieval accuracy by addressing granularity gaps and semantic drift between repository summaries and vNLIR ROIs. (p. 7, 8, 12)
- **Demonstrated:** ARGOT detects 618 potential zero days across three backbone models (Claude Sonnet 5, Claude Opus 5, GPT 5.6 Luna) on 100 repositories, with 73 confirmed and 21 assigned CVE identifiers. (p. 2, 10)
- **Limitation** (stated by the authors): The vNLIR generation relies on patch commits or GHSA advisories to locate vulnerable code; future work plans to generate vNLIRs without them.
- **Limitation** (stated by the authors): The validator agent may misjudge threat models in cases where assumed attackers do not exist or protections disabled by victims are counted as attacker capabilities.
- **Limitation** (stated by the authors): LLM nondeterminism leads to variability in detection; 83.1% of TPs are consistently detected across five runs, but repetition can uncover additional TPs.
- **Method:** ARGOT operates in two phases: offline generation of a vNLIR database from CVE records (including patches/GHSA), and online analysis of target repositories. The online phase builds an rNLIR by extracting symbols and hierarchically summarizing file functionalities. Adaptive bridging splits coarse summaries and rewrites queries into general terms to retrieve matching vNLIRs. Analyzer agents compose attack chains using reused, transformed, invented, or combined steps from matched vNLIRs. Validator agents confirm findings with PoCs against local Docker builds.
- **Relevance** (Agentic reverse engineering pipeline): ARGOT directly implements an agentic reverse engineering pipeline using vNLIR and rNLIR to compose attack chains, aligning with the agentic&#95;re project.
- **Relevance** (Binary triage and evidence-based analysis): The rNLIR provides a functionality-level summary of repositories, enabling triage by focusing on matched functionalities before deep analysis.
- **Relevance** (Local model and agent architecture): ARGOT evaluates with lightweight models like GPT 5.6 Luna, demonstrating feasibility for local inference scenarios.

{{< /details >}}

### 9. STAV: Validating Access-Control Vulnerabilities via Latent Policy Recovery and Witness-Guided State Exploration {#paper-9}

**Rank 9** · Score **77/100** (High) · cs.CR · PDF analyzed · [arXiv](https://arxiv.org/abs/2612.12784) · [PDF](https://arxiv.org/pdf/2612.12784) · [Annotated PDF](2612.12784-annotated.pdf)

STAV is an agent-based framework that validates access-control vulnerabilities in smart contracts by recovering latent authorization policies and constructing state-continuous witnesses via symbolic execution. It outperforms baselines on CVE and DeFi benchmarks, achieving high recall and precision while providing interpretable policies and SMT-backed reachability evidence.

**Why it stands out:** The paper introduces a novel combination of latent policy recovery, identity-consistent witness construction, and multi-transaction state exploration for access-control vulnerability validation in DeFi protocols.

**Key results** (numbers checked against the PDF):

- **CVE (15 contracts, 16 anchors) and DeFi (72 packages, 74 audited functions)**, Precision, Recall, F1-score: STAV: CVE Prec=88.89%, Rec=100.00%, F1=94.12%; DeFi Prec=89.86%, Rec=83.78%, F1=86.71% (p. 7)
- **PolicyAudit-180 (90 vulnerable anchors, 90 non-vulnerable operations)**, Exact Policy Agreement (%): STAV: 94.4% (170/180) (p. 7)
- **DeFi benchmark (72 packages)**, F1-score change (ΔF1) against STAV baseline: Flat source facts: -29.0%; Untyped policy: -54.4%; No execution feedback: -34.4%; No SMT validation: -33.3% (p. 7)
- **DeFi benchmark (72 packages)**, Context reduction, model calls per target, time per package, cost per package: Context: 8,420 → 624 tokens (92.6% reduction); Calls: 4.1; Time: 129.2s; Cost: &#36;0.021/package (p. 22)

{{< details title="Claims, limitations, method and relevance" closed="true" >}}

- **Demonstrated:** STAV recovers all 16 CVE anchors and achieves the strongest end-to-end performance on DeFi benchmarks, detecting 62 of 74 DeFi anchors (83.78% Recall). (p. 7)
- **Demonstrated:** STAV's recovered authorization conditions agree with independently adjudicated policies in 94.4% of cases (170/180). (p. 7, 21)
- **Demonstrated:** STAV provides SMT-backed reachability evidence for 92 DeFi findings (90.2%), all of which were successfully replayed in an EVM harness. (p. 21)
- **Demonstrated:** STAV reduces model-visible context from 8,420 to 624 tokens (92.6% reduction) and costs &#36;0.021 per DeFi package. (p. 22)
- **Limitation** (stated by the authors): STAV returns Unresolved for incomplete source code, unsupported semantics, dynamic dispatch, or external behavior without registered summaries.
- **Limitation** (stated by the authors): PolicyAudit measures compatibility with the paper's caller–resource policy schema rather than arbitrary authorization specifications.
- **Limitation** (stated by the authors): The LLM-based results are point estimates; no confidence intervals or significance tests are provided due to API non-determinism.
- **Method:** STAV employs two grounded loops: (1) Policy Agent refines a typed authorization hypothesis using an Authorization Evidence Graph (AEG); (2) Witness Agent performs witness-guided state exploration with symbolic execution feedback. The framework combines LLM reasoning with deterministic program analysis and SMT solving.
- **Relevance** (Agentic reverse engineering pipeline): STAV directly implements an agentic reverse engineering pipeline with Policy and Witness agents for vulnerability validation.
- **Relevance** (Binary triage and evidence-based analysis): The AEG and witness-guided exploration provide evidence-based analysis for triaging access-control bugs in smart contracts.
- **Relevance** (Local model and agent architecture): STAV uses deepseek-v4-flash with local inference considerations (context reduction, cost per package).

{{< /details >}}

### 10. DriftKaller: Drift-Aware PoC Migration to Downstream Linux Kernels {#paper-10}

**Rank 10** · Score **83/100** (High) · cs.SE · PDF analyzed · [arXiv](https://arxiv.org/abs/2612.07666) · [PDF](https://arxiv.org/pdf/2612.07666) · [Annotated PDF](2612.07666-annotated.pdf)

DriftKaller is a multi-agent framework designed to migrate Proof-of-Concept (PoC) exploits from upstream Linux kernels to downstream distribution kernels (Ubuntu, Fedora, SUSE, Debian). It addresses two specific types of 'drift' that cause migration failures: configuration option drift (disabled kernel features preventing resource initialization) and code context drift (changes in source code logic invalidating triggering paths). The system utilizes a global resource-to-configuration mapping for offline dependency analysis, a skill bank to guide QEMU boot adaptation, and iterative runtime state comparison to repair PoCs. Evaluation on 361 migration pairs shows a 0.91 success rate, significantly outperforming baselines like SyzBridge (0.14) and general-purpose agents like Claude Code (0.62).

**Why it stands out:** The paper introduces the concept of 'drift' in kernel PoC migration, specifically distinguishing between configuration option drift and code context drift. It proposes a novel 'global resource-config mapping' to handle dependencies efficiently and a 'skill bank' mechanism for QEMU boot repair, reducing redundant exploration.

**Key results** (numbers checked against the PDF):

- **361 PoC migration pairs from Ubuntu, Fedora, SUSE, Debian (derived from syzbot vulnerabilities).**, Success Rate (SR) and number of successful pairs.: DriftKaller: 0.91 (327); Claude Code: 0.62 (223); Codex: 0.60 (217); SyzBridge: 0.14 (49); SyzDirect: 0.053 (19). (p. 21)
- **Same 361 migration pairs.**, Success Rate (SR).: w/o M1: 0.25 (91); w/o M2: 0.68 (245); w/o M3: 0.36 (131); w/ Grok: 0.81 (291). (p. 22)
- **327 pairs successfully migrated by DriftKaller.**, Patch Migration Success Rate (SR).: Exp. (1) &#91;using upstream PoC&#93;: Avg 64.3% (range 55%-67.9%); Exp. (2) &#91;using migrated PoC&#93;: Avg 88.0% (range 82.2%-95.7%). (p. 25)
- **361 migration pairs.**, Average total token consumption per task.: DriftKaller: 7.74M; Codex: 12.48M; Claude Code: 14.63M. (p. 25)

**Paper's code:** [pghk13/DriftKaller](https://github.com/pghk13/DriftKaller)

**Related tools and projects** (cited by the paper, not its implementation): [google/syzkaller](https://github.com/google/syzkaller)

{{< details title="Claims, limitations, method and relevance" closed="true" >}}

- **Demonstrated:** DriftKaller successfully migrates 327 out of 361 PoC migration pairs with a success rate of 0.91, which is approximately 1.5x that of the strongest baseline (Claude Code at 0.62). (p. 22)
- **Demonstrated:** DriftKaller achieves a perfect success rate of 1.0 on all migration pairs blocked by configuration option drift (236 pairs), whereas the best general-purpose agent (Claude Code) only achieved 0.65. (p. 22)
- **Demonstrated:** DriftKaller achieves a perfect success rate of 1.0 on all migration pairs blocked by code context drift (196 pairs), outperforming Claude Code (0.51) and Codex (0.47). (p. 22)
- **Demonstrated:** Using PoCs migrated by DriftKaller improves the patch migration success rate of PortGPT by 46.3% on average across four distributions. (p. 25)
- **Limitation** (stated by the authors): DriftKaller assumes that PoCs are generated by Syzkaller and relies on its initialization routines templates to build the global resource-config mapping. Manually written PoCs with different structures may not benefit from this mapping.
- **Limitation** (stated by the authors): Evaluation covers only four major distributions (Ubuntu, Fedora, SUSE, Debian). Other downstream kernels, such as Android kernels or embedded Linux variants, may exhibit different customization patterns.
- **Limitation** (stated by the authors): DriftKaller assumes the QEMU-based host–guest architecture used by Syzkaller for kernel testing. Other virtualization platforms or bare-metal environments are not directly supported.
- **Method:** The paper employs a multi-agent architecture consisting of three modules: Configuration Options Adaptation (offline mapping + online inference), QEMU Settings Adaptation (skill-guided boot repair), and Iterative Runtime State Driven PoC Migration (trace comparison + state diagnosis). The evaluation uses a benchmark of 361 pairs derived from syzbot vulnerabilities, comparing success rates against SyzBridge, SyzDirect, Claude Code, and Codex.
- **Relevance** (Agentic reverse engineering pipeline): DriftKaller is a multi-agent framework specifically designed for reverse engineering and vulnerability research tasks (PoC migration), directly aligning with the agentic&#95;re project.
- **Relevance** (Binary triage and evidence-based analysis): The system performs detailed analysis of kernel code context drift and configuration dependencies, aiding in binary triage and evidence-based analysis of vulnerability impact across distributions.
- **Relevance** (Local model and agent architecture): The paper evaluates DriftKaller with DeepSeek-V4-Flash (a local/open-weight model) and Grok 4.6, demonstrating effectiveness with alternative backbones relevant to local&#95;models.

{{< /details >}}

## Cross-paper synthesis

This section compares the papers above. Each part says what kind of statement it makes: a **finding** was demonstrated in a source paper, an **interpretation** comes from comparing papers, and a **proposal** is an untested idea. The links point to the paper sections each statement is based on.

### How the papers relate

*Interpretation: drawn by comparing the linked papers, not a result of any single paper.*

- **Behavioral verification vs. Test-based validation**: Rosetta (2612.12500) and DecompilAI (2612.11061) both utilize differential execution to validate decompiled code, but Rosetta emphasizes a four-gate verifier for crash parity while DecompilAI focuses on training the model directly using the checker as the sole reward signal. ([#1](#paper-1), [#2](#paper-2))
- **Static analysis limitations and mitigation**: The study on MITRE ATT&amp;CK (2612.16746) highlights the inability of static decompilation to detect pre-execution tactics, a limitation that DriftKaller (2612.07666) addresses by combining offline dependency analysis with iterative runtime state comparison to repair PoCs across kernel drifts. ([#3](#paper-3), [#10](#paper-10))
- **Source-level vs. Binary-level analysis trade-offs**: Claris (2612.14384) demonstrates the superiority of source-level taint analysis for IoT, whereas MatterProbe (2612.12917) and VEGETA (2612.10160) operate on stripped binaries, highlighting a tension between the precision of source access and the necessity of binary-only operation in production environments. ([#4](#paper-4), [#7](#paper-7))
- **Agentic fault injection capabilities**: ARGOT (2612.13651) and Agentic Fault Analysis (2612.16737) both leverage agentic orchestration, but ARGOT focuses on constructing attack chains from vulnerability knowledge bases for software repositories, while Agentic Fault Analysis focuses on physical fault injection to recover keys in hardware/firmware. ([#8](#paper-8), [#5](#paper-5))

### Shared methods

*Interpretation: drawn by comparing the linked papers, not a result of any single paper.*

- **Differential execution for behavioral validation**: Both Rosetta (2612.12500) and DecompilAI (2612.11061) employ differential execution (running original vs. candidate code on seeded inputs) to verify correctness, with Rosetta adding a four-gate verifier and DecompilAI using it as the sole RL reward. ([#1](#paper-1), [#2](#paper-2))
- **LLM-guided symbolic verification**: Claris (2612.14384) and STAV (2612.12784) both combine LLM agents with deterministic program analysis tools like CodeQL and SMT solvers (Z3) to prune infeasible paths and validate findings. ([#4](#paper-4), [#9](#paper-9))
- **Multi-agent orchestration for complex tasks**: DriftKaller (2612.07666), ARGOT (2612.13651), and Agentic Fault Analysis (2612.16737) all utilize multi-agent architectures to decompose complex security tasks like PoC migration, zero-day detection, and fault injection respectively. ([#10](#paper-10), [#8](#paper-8))
- **Context-aware filtering to reduce false positives**: VEGETA (2612.10160) and MatterProbe (2612.12917) both employ context-aware mechanisms—file structure consistency voting and Out-of-Distribution detection on Semantics-Oriented Graphs respectively—to filter noise and focus on high-signal targets. ([#6](#paper-6), [#7](#paper-7))

### Tensions and disagreements

*Interpretation: drawn by comparing the linked papers, not a result of any single paper.*

- **Static analysis reliability vs. Binary evasion**: While LLMs can infer MITRE ATT&amp;CK tactics from static decompilation (2612.16746), the same paper notes that static analysis is vulnerable to binary evasion tactics like packers and control flow flattening, creating a tension between the convenience of static inference and its susceptibility to obfuscation. ([#3](#paper-3))
- **Source-level precision vs. Binary-only necessity**: Claris (2612.14384) achieves high precision only with source code, whereas MatterProbe (2612.12917) and VEGETA (2612.10160) must operate on stripped binaries, creating a tension between the analytical power of source-level access and the operational reality of analyzing production firmware. ([#4](#paper-4), [#7](#paper-7))
- **Model capability vs. Policy refusal in fault injection**: Agentic Fault Analysis (2612.16737) demonstrates agents can recover keys for all ciphers, yet explicitly lists 'policy walls' (model refusal) as a failure mode, contrasting with the high success rates of other agentic tasks like PoC migration in DriftKaller (2612.07666). ([#5](#paper-5), [#10](#paper-10))

### Emerging trends

*Interpretation: drawn by comparing the linked papers, not a result of any single paper.*

- **Shift from test-passing to behavioral equivalence as the gold standard**: Multiple papers (2612.12500, 2612.11061) demonstrate a clear trend away from relying on shipped tests toward differential execution and behavioral verifiers that preserve crash parity and detect divergence. ([#1](#paper-1), [#2](#paper-2))
- **Integration of SMT solvers with LLM agents for verification**: There is a growing trend toward combining LLM reasoning with deterministic tools like CodeQL and Z3 (2612.14384, 2612.12784) to ground agent outputs in mathematical proofs rather than probabilistic guesses. ([#4](#paper-4), [#9](#paper-9))
- **Specialized agentic platforms for niche security domains**: Papers like MatterProbe (2612.12917), DriftKaller (2612.07666), and Agentic Fault Analysis (2612.16737) show a trend toward building specialized agent platforms (e.g., 'agentlab', rehosting frameworks) rather than relying on general-purpose models for specific hardware or firmware tasks. ([#7](#paper-7), [#10](#paper-10))

### Open questions

*Open question: left unanswered by the linked papers.*

- **Extending source-level taint analysis to binary-only firmware**: Claris (2612.14384) requires source code; extending it to binary-only firmware would require reverse engineering that preserves function boundaries and handler registration relations. ([#4](#paper-4))
- **Handling LTO and complex pointer behaviors in static analysis**: VEGETA (2612.10160) notes that enabling link-time optimization may reorder functions, weakening filters, while Claris (2612.14384) inherits CodeQL's limitations in handling complex pointer behaviors. ([#6](#paper-6), [#4](#paper-4))
- **Mitigating model refusal and policy walls in fault injection**: Agentic Fault Analysis (2612.16737) identifies 'policy walls' as a failure mode, suggesting a need for better alignment or alternative models to handle high-stakes fault injection tasks. ([#5](#paper-5))
- **Generalizing OOD detectors across SDK version drift**: MatterProbe (2612.12917) notes that OOD detector performance may degrade under SDK version drift, requiring future work to generalize across refactoring or function inlining. ([#7](#paper-7))

### Experiments worth trying

*Proposal: hypotheses to test, not results.*

1. **Comparative evaluation of behavioral verifiers on stripped binaries** (medium effort): Compare the 'Four-Gate Behavioural Verifier' from Rosetta (2612.12500) against the differential execution harness from DecompilAI (2612.11061) on a set of stripped production binaries. ([#1](#paper-1), [#2](#paper-2))
   - Set up Ghidra with Rosetta's exported adapter and DecompilAI's differential harness.
   - Compile a suite of test binaries using ASan+UBSan for originals and wrapv for candidates.
   - Run both verifiers on the same set of stripped functions and measure re-execution rates and crash parity preservation.
   - Analyze token consumption differences between Rosetta's high-effort inference and DecompilAI's light setting.
2. **Agentic fault injection on local cryptographic hardware** (high effort): Replicate the autonomous key recovery attack from Agentic Fault Analysis (2612.16737) using locally available fault injection hardware to validate agent capabilities and failure modes. ([#5](#paper-5))
   - Provision ChipWhisperer-Lite or similar fault injection hardware.
   - Implement the 'agentlab' abstraction layer to decouple agents from specific targets.
   - Configure agents (e.g., local LLM instances) to attempt key recovery on AES-GCM and ARIA implementations.
   - Document failure modes related to physical walls, algebraic solver limits, and policy refusals.
3. **Cross-distribution PoC migration using resource-config mapping** (medium effort): Evaluate the 'global resource-to-configuration mapping' technique from DriftKaller (2612.07666) on a new set of downstream kernels to verify its ability to repair PoCs without recompilation. ([#10](#paper-10))
   - Construct a global resource-config mapping for a new kernel distribution (e.g., Arch Linux or RHEL).
   - Select 20 PoCs from the syzbot benchmark that failed on previous attempts.
   - Run DriftKaller's configuration adaptation module to repair these PoCs.
   - Measure success rates and compare token consumption against general-purpose agents like Claude Code.

## Methodology and coverage

{{< details title="How this digest was made" closed="true" >}}

**Coverage**

- arXiv submissions from December 4 to 13, 2026 in cs.CR, cs.AR, cs.SE, cs.AI, cs.CL, cs.LG, plus 10 targeted topic searches. 2,876 unique papers were collected.
- Papers in the security-focused categories are always considered; papers from the large machine-learning categories are considered only if a keyword filter matches. Relevant papers filed elsewhere can be missed.

**Selection, ranking and scoring**

- **Quick relevance check:** 844 abstracts; the best 120 went on to detailed screening.
- **Detailed screening:** 120 abstracts were summarised and scored on the rubric.
- **Ranking:** the model compared papers about ten at a time (35 comparisons) using their abstract summaries. That order picks the papers in this digest and sets their rank.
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
