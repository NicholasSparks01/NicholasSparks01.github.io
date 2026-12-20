---
title: "Weekly Research Digest: Week of December 21, 2026"
date: 2026-12-20T17:57:57-05:00
draft: false
description: "10 new arXiv papers on reverse engineering, vulnerability research and AI-assisted security from December 11 to 20, 2026, led by An Absorbing Problem, Optimization-Targeted Fuzzing of…, Breaking the Harness Ceiling."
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
  run_id: 10
  window: "December 11 to 20, 2026"
---

This digest covers **10 papers** submitted to arXiv from December 11 to 20, 2026, chosen for reverse engineering, binary analysis, vulnerability research and AI-assisted security tooling.

<!--more-->

{{< callout type="info" >}}
**AI-assisted analysis.** A local language model selected, summarised and compared these papers. For papers marked *PDF analyzed*, the numbers under *Key results* were checked against the paper's PDF and their page references point to where they appear. This is not independent academic peer review: summaries and interpretations can be incomplete or wrong, so read the original paper before relying on a finding.
{{< /callout >}}

## Research overview

- **Papers collected:** 2,840
- **Abstracts screened:** 868 checked for relevance; the top 120 screened in detail
- **PDFs analyzed:** 10 of the 10 selected papers (15 in total)
- **Papers selected:** 10
- **Annotated PDFs:** 10 of 10 papers
- **arXiv categories represented:** cs.CR (8), cs.SE (2)

## Highlights

*Findings reported by the papers themselves.*

- **Second-order side-channel attacks bypass first-order masking in FPGA implementations**: A unified first-order masked ML-KEM/ML-DSA FPGA architecture passes standard TVLA but admits second-order leakage during Keccak absorption, allowing full key recovery from 9 million traces via chosen-ciphertext variance analysis. ([#1](#paper-1))
- **LLM-driven fuzzing requires structural preservation to beat random mutation**: Optimization-targeted fuzzing of closed-source CUDA compilers using semantic templates and LLMs uncovered 69 bugs, significantly outperforming existing fuzzers that fail to preserve deep optimization conditions. ([#2](#paper-2))
- **API recomposition breaks the 'harness ceiling' for crash assessment**: CAPLIFT formalizes crash capabilities using an eight-attribute profile and path-sensitive analysis, revealing security consequences missed by original fuzzing harnesses in 21 evaluated cases. ([#3](#paper-3))
- **Static cleaning is superior to direct LLM refinement for WebAssembly decompilation**: A deterministic static stage using coding agents raises WebAssembly test pass rates to 88.1%, whereas applying an LLM as a single refinement pass lowers correctness, requiring test feedback loops to recover. ([#5](#paper-5))
- **Mining userspace utilities enables high-fidelity kernel fuzzing**: SysWeaver synthesizes harnesses by mining userspace tools for kernel subsystems, uncovering 11 previously unknown bugs and improving coverage over template-based baselines like Syzkaller. ([#6](#paper-6))

## Ranked research index

**Rank** is this digest's order. The model compared the shortlisted papers about ten at a time, using summaries of their abstracts, before any PDF was read. **Score** is the paper's own result out of 100 on a fixed rubric (topic alignment 30, applicability 25, cross-domain relevance 15, novelty 15, reproducibility 15), updated after its PDF was analyzed; the label is the score's range (Critical ≥ 85, High ≥ 70, Medium ≥ 50, Low ≥ 40). Rank and score come from different steps, so a paper can rank above one with a higher score.

| Rank | Paper | Area | Score (of 100) |
|--:|---|---|---|
| 1 | [An Absorbing Problem: Second-Order Key Recovery from the Masked Keccak Absorption of a Unified ML-KEM/ML-DSA…](#paper-1) | cs.CR | 84 · High |
| 2 | [Optimization-Targeted Fuzzing of Closed-Source CUDA Compilers with Parameterized Templates](#paper-2) | cs.SE | 77 · High |
| 3 | [Breaking the Harness Ceiling: Formalizing Crash Capabilities with API Recomposition](#paper-3) | cs.CR | 80 · High |
| 4 | [Predicting LLM Deobfuscation Failure from Structural Code Complexity](#paper-4) | cs.CR | 81 · High |
| 5 | [Building Better WebAssembly Decompilers with Large Language Models](#paper-5) | cs.CR | 81 · High |
| 6 | [SysWeaver: Mining User-space Utilities for Kernel Fuzzing](#paper-6) | cs.CR | 94 · Critical |
| 7 | [Hopper++: LLM-driven Hybrid Library Fuzzing](#paper-7) | cs.CR | 79 · High |
| 8 | [NetLife: Detecting Resource Lifetime Bugs in Long-Running IoT Software](#paper-8) | cs.SE | 77 · High |
| 9 | [Who Guards the Guard? Measuring and Enforcing Execution Integrity of AI Coding-Agent Security Controls](#paper-9) | cs.CR | 94 · Critical |
| 10 | [I2R-Bench: How Far Are LLM-Driven AutoPT Systems Across the Penetration-Testing Lifecycle?](#paper-10) | cs.CR | 95 · Critical |

## Paper analyses

### 1. An Absorbing Problem: Second-Order Key Recovery from the Masked Keccak Absorption of a Unified ML-KEM/ML-DSA FPGA Implementation {#paper-1}

**Rank 1** · Score **84/100** (High) · cs.CR · PDF analyzed · [arXiv](https://arxiv.org/abs/2612.26575) · [PDF](https://arxiv.org/pdf/2612.26575) · [Annotated PDF](2612.26575-annotated.pdf)

The paper presents a second-order side-channel attack on a first-order masked FPGA implementation of the ML-KEM post-quantum key encapsulation mechanism. The authors demonstrate that while the design passes standard first-order leakage assessment (TVLA), it is vulnerable to a second-order attack exploiting the simultaneous update of Boolean shares in the Keccak absorption step. By using chosen ciphertexts to isolate secret-dependent variance, they recover the full 768-bit secret key from 9 million power traces. The work also proposes and validates a low-cost countermeasure involving randomization of the pre-absorption state.

**Reader takeaway:** Practitioners must evaluate FPGA designs for second-order leakage, specifically checking if Boolean shares are updated in the same clock cycle during masking operations.

**Why it stands out:** The paper is technically interesting because it exposes a critical gap between first-order masking security and actual resistance against second-order attacks in hardware. It highlights that 'same-cycle' updates of shares in parallel datapaths can collapse into univariate second-order leaks, which are often invisible to standard TVLA tests. The attack demonstrates practical key recovery from a design claimed to be secure at first order.

**Key results** (numbers checked against the PDF):

- **1M traces with unique secret keys and random messages (characterization set).**, Pearson correlation coefficient between traces and message bit values.: First-order correlation stays within noise band; clear correlation peak appears at second order for the absorption phase (p. 12). (p. 12)
- **9M traces (3 sets of 3M) with a fixed secret key and chosen ciphertext queries.**, Number of correctly guessed coefficients; Success Rate (SR).: Recovered 764/768 coefficients via CPA alone; full key recovered after enumeration. SR = 100% (p. 17). (p. 17)
- **Re-acquired traces on the countermeasured FPGA core.**, Ability of the per-coefficient distinguisher to separate hypotheses; number of coefficients guessed correctly.: The distinguisher no longer separates correct from incorrect hypotheses; attack fails with 3M traces (p. 20). (p. 20)

**Paper's code:** the authors say code is available, but no repository link could be verified.

{{< details title="Claims, limitations, method and relevance" closed="true" >}}

- **Demonstrated:** A unified first-order masked ML-DSA/ML-KEM FPGA architecture exhibits no exploitable first-order leakage but admits a second-order leakage in the masked Keccak absorption during decapsulation. (p. 1, 3, 12)
- **Demonstrated:** The root cause of the leakage is that both Boolean shares of a message lane are written into the Keccak state register in the same clock cycle, exposing the Hamming weight of the unmasked message in the variance. (p. 1, 13, 14)
- **Demonstrated:** A chosen-ciphertext second-order CPA attack recovers the full ML-KEM-768 secret key from 9 million traces. (p. 3, 17)
- **Demonstrated:** A countermeasure randomizing the pre-absorption state of one Keccak lane removes the second-order leakage and prevents key recovery. (p. 1, 20)
- **Claimed, not demonstrated:** First-order masking is necessary but not sufficient for masked post-quantum hardware; end-to-end second-order evaluation is required.
- **Limitation** (stated by the authors): The attack was evaluated on a single CW305 board; cross-device portability is assumed but not experimentally demonstrated.
- **Limitation** (stated by the authors): The attack targets the ML-KEM decapsulation path; it does not transfer to the ML-DSA signing path due to lack of a comparable chosen-input intermediate.
- **Limitation** (stated by the authors): The attack is trace-hungry (9M traces for full key recovery), which may be mitigated by rate-limiting or frequent key refreshing, but these are deployment countermeasures rather than architectural fixes.
- **Method:** The authors acquired power traces on a ChipWhisperer CW305 board running a unified first-order masked ML-DSA/ML-KEM FPGA design (p. 4). They analyzed leakage during the Fujisaki–Okamoto re-encryption phase of decapsulation, specifically focusing on the Keccak absorption of the decrypted message. Using a chosen-ciphertext strategy, they constructed inputs where each recovered message bit depended on a single secret coefficient. They applied a univariate second-order correlation power analysis (CPA) using centered-squared traces to recover the secret key (p. 3).
- **Relevance** (Binary triage and evidence-based analysis): The paper provides a concrete example of how first-order masking can fail against second-order attacks, offering evidence-based analysis for triaging hardware designs before deployment.
- **Relevance** (Embedded and hardware security): Directly addresses embedded FPGA implementations of post-quantum cryptography, providing attack vectors and countermeasures relevant to secure element and IoT device security.
- **Relevance** (Local model and agent architecture): The attack uses non-profiled correlation (absolute value) rather than deep learning templates, making it applicable to local inference scenarios where profiling is not feasible.

{{< /details >}}

### 2. Optimization-Targeted Fuzzing of Closed-Source CUDA Compilers with Parameterized Templates {#paper-2}

**Rank 2** · Score **77/100** (High) · cs.SE · PDF analyzed · [arXiv](https://arxiv.org/abs/2612.23848) · [PDF](https://arxiv.org/pdf/2612.23848) · [Annotated PDF](2612.23848-annotated.pdf)

The paper presents 'Optimization-Targeted Fuzzing of Closed-Source CUDA Compilers with Parameterized Templates', a framework designed to systematically test the correctness of optimizations in NVIDIA's closed-source CUDA compiler (cicc and ptxas). The authors argue that existing fuzzers fail because they generate random programs that do not preserve the specific structural conditions required to trigger deep optimizations. Their solution involves using semantic information from compiler binaries (pass names, diagnostic strings) to recover optimization conditions via an LLM, encoding these into parameterized program templates with fixed skeletons and value/fragment holes, and instantiating them locally using a typed-IR generator. The framework was evaluated against the existing fuzzer CUDAsmith over a two-month campaign, uncovering 69 distinct bugs (including 67 silent misoptimizations) compared to only 5 found by CUDAsmith in similar budgets.

**Reader takeaway:** Fuzzing closed-source compilers requires generating inputs that preserve specific structural conditions for deep optimizations, rather than relying on random mutation.

**Why it stands out:** The paper is technically interesting because it addresses the specific challenge of fuzzing closed-source compilers where source code is unavailable. It introduces a novel combination of binary analysis, LLM-based reasoning for condition recovery, and a specialized typed-IR generator that preserves complex data dependencies (e.g., values live across synchronization barriers) which are often broken by random mutation or standard template fillers.

**Key results** (numbers checked against the PDF):

- **NVIDIA CUDA Compilers (cicc and ptxas) across Turing, Ampere, and Ada architectures.**, Number of distinct bugs found.: Framework: 28 bugs; CUDAsmith: 5 bugs. Ratio: 5.6x (p. 10). (p. 11)
- **NVIDIA CUDA Compilers.**, Number of distinct bugs found within 24 hours.: Framework: 26 bugs; CUDAsmith: 3 bugs. Ratio: 8.6x (p. 10). (p. 11)
- **NVIDIA CUDA Compilers.**, Number of distinct bugs found over 20,000 tests and 24 hours.: Over 20k tests: DeepSeek (28), GLM (30), GPT (33). Over 24h: DeepSeek (26), GLM (34), GPT (24) (p. 11). (p. 11)
- **NVIDIA CUDA Compilers.**, Number of distinct bugs found over 20,000 tests and 24 hours.: Full Framework: 28 bugs (24h); Direct LLM: 7 bugs (20k), 1 bug (24h) (p. 11). (p. 11)
- **NVIDIA CUDA Compilers.**, Number of distinct bugs found over 20,000 tests.: With Guidance: 28 bugs; Without Guidance: 7 bugs (p. 11). (p. 11)

**Related tools and projects** (cited by the paper, not its implementation): [jax-ml/jax](https://github.com/jax-ml/jax), [NationalSecurityAgency/ghidra](https://github.com/NationalSecurityAgency/ghidra)

{{< details title="Claims, limitations, method and relevance" closed="true" >}}

- **Demonstrated:** The framework uncovers significantly more bugs than existing fuzzers like CUDAsmith because it preserves the structural conditions required to trigger deep optimizations, whereas random generators fail to establish these dependencies. (p. 10)
- **Demonstrated:** The framework successfully recovers optimization conditions from closed-source binaries using semantic information (pass names, diagnostic strings) validated via paired compilation tests. (p. 9)
- **Demonstrated:** The framework uncovered 69 distinct bugs in production CUDA compilers across a two-month campaign, all confirmed or fixed by NVIDIA. (p. 9)
- **Demonstrated:** The local typed-IR generator achieves high throughput (1,280 test cases/min) and low cost (&#36;2 offline), outperforming online LLM generation which is slow (7.7 cases/min) and expensive. (p. 11)
- **Limitation** (stated by the authors): The paper relies on a specific LLM (DeepSeek 4.1 Flash) for the main experiments, though ablations show other models work reasonably well.
- **Limitation** (stated by the authors): The framework's effectiveness is demonstrated on NVIDIA CUDA compilers; generalizability to other closed-source compilers (e.g., AMD ROCm, Intel oneAPI) is not explicitly evaluated.
- **Method:** The methodology consists of three stages: (1) Binary-Grounded Optimization Condition Recovery and Validation, where semantic info from binaries is used to locate pass implementations and decision points; (2) Encoding Optimization Conditions Into Program Templates, where an LLM constructs templates with fixed skeletons preserving triggering structures and holes for variation; (3) Parameterized Exploration via Typed-IR Instantiation, where a local generator fills holes while enforcing GPU safety constraints. The framework uses differential testing (comparing checksums of outputs across optimization levels -O0 to -O3) to identify bugs.
- **Relevance** (Agentic reverse engineering pipeline): The framework uses an LLM to iteratively reason about compiler binaries and recover optimization conditions, which aligns with agentic reverse engineering pipelines. The 'Reflection and Revision' loop (Listing 6) is a form of agent-based reasoning (p. 5).
- **Relevance** (Binary triage and evidence-based analysis): The framework performs binary analysis to extract semantic information (pass names, diagnostics) to identify optimization conditions, directly supporting binary triage and evidence-based analysis (p. 4).
- **Relevance** (Local model and agent architecture): The framework emphasizes local inference via a typed-IR generator to avoid online LLM costs during fuzzing, fitting the 'local&#95;models' project goal (p. 10).

{{< /details >}}

### 3. Breaking the Harness Ceiling: Formalizing Crash Capabilities with API Recomposition {#paper-3}

**Rank 3** · Score **80/100** (High) · cs.CR · PDF analyzed · [arXiv](https://arxiv.org/abs/2612.27850) · [PDF](https://arxiv.org/pdf/2612.27850) · [Annotated PDF](2612.27850-annotated.pdf)

The paper presents CAPLIFT, a framework for assessing memory corruption bugs that breaks the 'harness ceiling' by recomposing API calls to reveal security consequences (e.g., data disclosure, field corruption) that original fuzzing harnesses miss. It formalizes crash capabilities using an eight-attribute profile and uses path-sensitive analysis to guide the search for valid API sequences and inputs.

**Reader takeaway:** Existing fuzzing harnesses often miss security consequences; researchers should use path-sensitive analysis to recompose API calls and reveal hidden crash capabilities.

**Why it stands out:** The paper introduces a formalization of crash capabilities via an eight-attribute profile and demonstrates how API recomposition can uncover security impacts (like libc-base recovery) that are invisible to standard input-mutation or path-exploration techniques within the original harness.

**Key results** (numbers checked against the PDF):

- **21 CVEs from 15 open-source libraries (10 OOB writes, 11 OOB reads).**, Number of confirmed capabilities and distinct harnesses for field corruption, input-to-field overwrites, read types, and: CAPLIFT: 21/21 cases; Baselines (Evocatio/Sleuth/AC): Missed capabilities in all cases. CAPLIFT doubled live-object field-corruption coverage (10 vs max 5) and confirmed input-byte overwrites in 4 new (p. 9, 10)
- **All 21 cases.**, API analysis reduction, candidate counts, confirmed goals, and feedback retries.: API analysis reduced relevant APIs from 4,430 to 1,676 (62% reduction). CAPLIFT generated region candidates for all 21 cases. For writes, 23 harnesses confirmed target-write and stored-value goals; 6/ (p. 11)
- **All 21 cases.**, Total runtime, median time, P90 time, and model API cost.: Median time: 13.8 min; P90 time: 40.3 min; Range: 2.2 to 102.4 min. Model API cost: Average &#36;0.021/case (median &#36;0.015, max &#36;0.081). (p. 12)
- **Same 21 cases.**, Cases with capabilities, total tokens used, and API cost.: CAPLIFT: 21/21 cases, 6.57M tokens (&#36;0.436). LLM-only: 14/21 cases, 60.04M tokens (&#36;1.246). (p. 18)

{{< details title="Claims, limitations, method and relevance" closed="true" >}}

- **Demonstrated:** CAPLIFT formalizes crash capabilities using an eight-attribute profile that links a target memory access to its observed effects under a given API usage. (p. 4)
- **Demonstrated:** CAPLIFT establishes crash capabilities in all 21 evaluated cases, whereas baselines (Evocatio, Sleuth, Attacker Control) miss significant security consequences. (p. 9)
- **Demonstrated:** CAPLIFT demonstrates read outputs (data disclosure) in 7 distinct harnesses, compared to at most 3 for the baselines. (p. 9, 10)
- **Demonstrated:** CAPLIFT uses significantly fewer tokens and costs less than an LLM-only agent for the same task. (p. 17)
- **Claimed, not demonstrated:** Existing crash assessment methods remain bounded by the 'harness ceiling,' meaning they cannot reveal security consequences that require API calls absent from the original fuzzing harness.
- **Limitation** (stated by the authors): The analysis may miss valid sequences if the implementation has unresolved indirect calls or unsupported loops that hide state updates.
- **Limitation** (stated by the authors): Output recognition may fail when data is encoded, reordered, or split across outputs, requiring further development in taint tracking and parser integration.
- **Limitation** (stated by the authors): The application's build environment (allocator, ASan/DFSan settings) may differ from the harness environment, requiring maintainers to reproduce effects in their specific context.
- **Method:** CAPLIFT analyzes library source code to recover target objects and relevant APIs. It constructs path-sensitive summaries of API requirements, state changes, and data flows. These summaries guide the construction of candidate API sequences that prepare memory or use read results. The framework then generates harnesses for selected candidates, solves for inputs using an SMT solver (Z3), and validates executions to confirm capabilities.
- **Relevance** (Agentic reverse engineering pipeline): CAPLIFT demonstrates how program analysis and constraint solving can guide an agent (or tool) in composing API sequences to discover capabilities, directly supporting the 'Agentic reverse engineering pipeline' by providing a concrete method for capability discovery beyond simple input mutation.
- **Relevance** (Binary triage and evidence-based analysis): The framework provides reproducible harnesses and inputs that connect crashes to specific security effects (disclosure, corruption), which is essential for evidence-based triage of vulnerabilities.
- **Relevance** (capa/FLOSS integration): CAPLIFT's capability profiles could be integrated with capa/FLOSS to annotate crash reports with detailed information about accessed objects and downstream uses, improving the precision of vulnerability analysis tools.

{{< /details >}}

### 4. Predicting LLM Deobfuscation Failure from Structural Code Complexity {#paper-4}

**Rank 4** · Score **81/100** (High) · cs.CR · PDF analyzed · [arXiv](https://arxiv.org/abs/2612.19865) · [PDF](https://arxiv.org/pdf/2612.19865) · [Annotated PDF](2612.19865-annotated.pdf)

The paper investigates whether structural code complexity measurements can predict the failure of Large Language Models (LLMs) to deobfuscate native binaries. The authors reuse a benchmark of C programs protected with Tigress transformations and combine recorded deobfuscation outcomes with 56 structural features derived from the obfuscated source code. They formulate the problem as a binary classification task using a CatBoost classifier, trained on data balanced via ADASYN to address class imbalance (failed deobfuscations are the minority). The study finds that structural complexity provides useful predictive information, achieving a mean balanced accuracy of 0.8660 and a failure recall of 0.8215. Explainability analysis (SHAP) identifies specific structural conditions associated with failure, such as high cyclomatic complexity concentrated in a single function, many conditional statements, compound logical conditions, few explicit loops, and few parameters per function.

**Why it stands out:** The paper demonstrates that static structural measurements of obfuscated code can effectively predict LLM deobfuscation outcomes without needing to know the specific obfuscation technique or the LLM used. It identifies a distinct 'failure profile' characterized by complexity concentrated in single large functions and dense branching logic, which contrasts with successful reconstructions where complexity is more distributed.

**Key results** (numbers checked against the PDF):

- **Binary Ninja LLM Reverse-Engineering Benchmark (Tigress obfuscated C programs)**, Balanced Accuracy, Recall (Fail), PR-AUC (Fail): Mean Balanced Accuracy: 0.8660 ± 0.0077; Failure Recall: 0.8215 ± 0.0151; Failure PR-AUC: 0.8786 ± 0.0089 (p. 6)
- **Binary Ninja LLM Reverse-Engineering Benchmark**, Mean Absolute SHAP Value, Median Rank: Top features: preprocessor&#95;lines (0.2473), keyword&#95;if&#95;count (0.1517), logical&#95;and&#95;count (0.1476) (p. 6)
- **Binary Ninja and Ghidra settings on the same benchmark**, Balanced Accuracy, PR-AUC (Fail): Binary Ninja: 0.8660 / 0.8786; Ghidra: 0.8196 / 0.8204 (p. 11)

*Metrics:* **AUC** is the area under the ROC curve; 0.5 is chance level and 1.0 is perfect separation.

**Paper's code:** the authors say code is available, but no repository link could be verified.

{{< details title="Claims, limitations, method and relevance" closed="true" >}}

- **Demonstrated:** Structural code-complexity measurements can predict LLM deobfuscation failure within the evaluated benchmark. (p. 1, 6)
- **Demonstrated:** Failed deobfuscation is associated with code complexity concentrated in single large functions. (p. 8, 10)
- **Demonstrated:** High counts of conditional statements and compound logical conditions are associated with deobfuscation failure. (p. 8)
- **Demonstrated:** Few explicit loops and few parameters per function are associated with failure. (p. 8)
- **Claimed, not demonstrated:** The predictive performance is specific to the evaluated pipeline (GPT-5.5 via Codex with Binary Ninja).
- **Limitation** (stated by the authors): Dataset dependence: Results are based on small C programs protected with Tigress and may not transfer to large production binaries, C++, other compilers, or self-modifying malware.
- **Limitation** (stated by the authors): Model dependence: Labels are produced by a specific frontier LLM (GPT-5.5) and prompt configuration; results describe the pipeline at a specific point in time.
- **Limitation** (stated by the authors): Decompiler dependence: Performance is specific to Binary Ninja; Ghidra showed lower performance, and generalization to other decompilers is not established.
- **Method:** The study uses a dataset of 12,372 samples from an existing LLM reverse-engineering benchmark (p. 3). The target variable is binary: 0 for failed deobfuscation (strict semantic execution fails) and 1 for success (p. 4). Structural features are extracted from the obfuscated C source code using metrics including cyclomatic complexity, function size (NLOC), token counts, parameters, Halstead metrics, program size, control-flow counts, and nesting depth (p. 3). A CatBoost classifier is trained with 1,000 repeated stratified train/test splits. Class imbalance is handled by applying ADASYN to the training data followed by custom sampling to create a balanced 1:1 training set, while the test set remains unchanged (p. 5). Explainability is performed using SHAP values to identify feature importance and failure-associated value regimes (p. 6).
- **Relevance** (Binary triage and evidence-based analysis): The paper provides a method to triage binaries based on structural complexity before attempting expensive LLM-based deobfuscation.
- **Relevance** (Embedded and hardware security): Structural metrics can be applied to firmware analysis where source code might be available or reconstructed.
- **Relevance** (Local model and agent architecture): The approach uses a standard CatBoost classifier, which could be adapted for local inference environments.

{{< /details >}}

### 5. Building Better WebAssembly Decompilers with Large Language Models {#paper-5}

**Rank 5** · Score **81/100** (High) · cs.CR · PDF analyzed · [arXiv](https://arxiv.org/abs/2612.26703) · [PDF](https://arxiv.org/pdf/2612.26703) · [Annotated PDF](2612.26703-annotated.pdf)

The paper investigates the role of Large Language Models (LLMs) in WebAssembly decompilation, specifically focusing on improving existing static tools versus post-processing their output. The authors demonstrate that a 'static stage'—developed using coding agents to extend Ghidra's plugin and create a deterministic cleaner tool—significantly outperforms direct LLM application. While LLMs improve readability (naming, types), they introduce regressions in correctness when used as a single refinement pass or with compiler feedback alone. Correctness is only substantially improved when the model receives test failure feedback.

**Reader takeaway:** LLMs improve readability but degrade correctness in decompilation unless coupled with a static cleaning stage and test feedback loops.

**Why it stands out:** The paper provides a rigorous empirical evaluation of the trade-off between readability and correctness when using LLMs for decompilation. It demonstrates that 'hallucinations' in LLM-based refinement often break code logic (e.g., changing loop counters or instruction order) even if the code compiles. The finding that static tool improvements yield higher correctness than LLM post-processing is a significant contribution to the field of binary analysis.

**Key results** (numbers checked against the PDF):

- **HumanEval + MBPP (compiled to Wasm)**, Share of samples passing tests: Static stage: 88.1% (avg); Single refinement: 84.7%; Compiler-feedback: 88.8%; Test-feedback: 97.1% (p. 11)
- **HumanEval + MBPP (compiled to Wasm)**, Share of samples compiling/linking: Static stage: 92.4% link; Single refinement: 94.5% compile strict/94.4% pass; Compiler-feedback: 99.8% link/99.7% pass; Test-feedback: 99.9% link/99.7% pass (p. 12, 13)
- **HumanEval + MBPP (compiled to Wasm)**, Mean readability score (1-5): Static stage: 1.82; Single refinement: 2.90; Compiler-feedback: 2.90; Test-feedback: 2.96 (p. 13)
- **HumanEval + MBPP (compiled to Wasm)**, Share of samples passing tests or judged 'same': Static stage: 92.9%; Single refinement: 87.4%; Compiler-feedback: 88.9%; Test-feedback: 97.2% (p. 11)

**Paper's code:** [bytecodealliance/wasmtime](https://github.com/bytecodealliance/wasmtime)

**Related tools and projects** (cited by the paper, not its implementation): [WasmEdge/WasmEdge](https://github.com/WasmEdge/WasmEdge), [NationalSecurityAgency/ghidra](https://github.com/NationalSecurityAgency/ghidra), [nneonneo/ghidra-wasm-plugin](https://github.com/nneonneo/ghidra-wasm-plugin), [emscripten-core/emscripten](https://github.com/emscripten-core/emscripten)

{{< details title="Claims, limitations, method and relevance" closed="true" >}}

- **Demonstrated:** A deterministic static stage, developed using coding agents to extend Ghidra and clean artifacts, raises the test pass rate from 13.8% (original Ghidra) to 88.1% without any model at runtime. (p. 1, 10, 11)
- **Demonstrated:** Applying an LLM as a single refinement pass on the static stage output lowers the test pass rate from 88.1% to 84.7%, indicating that LLMs introduce errors even when they improve readability. (p. 1, 10, 11)
- **Demonstrated:** A compiler-feedback loop restores correctness to 88.8% (close to the static stage) but does not exceed it, whereas a test-feedback loop raises correctness to 97.1%. (p. 1, 10, 11)
- **Demonstrated:** LLMs improve readability significantly (overall score from 1.82 to &#126;2.9), particularly in variable naming and type recovery, but without test feedback, they do not substantially improve correctness. (p. 1, 12)
- **Limitation** (stated by the authors): The dataset consists of small, isolated functions compiled one per module; results may not transfer directly to larger, real-world, or obfuscated modules.
- **Limitation** (stated by the authors): Readability judge scores are compared between systems but were not validated against human evaluators.
- **Limitation** (stated by the authors): Passing tests on the benchmark does not guarantee correct behavior on all inputs, only those tested.
- **Method:** The study evaluates three LLM configurations on top of a static pipeline: (1) Single refinement pass, (2) Compiler-feedback loop, and (3) Test-feedback loop. The dataset consists of 1,131 C functions compiled to WebAssembly at four optimization levels (-O0 to -O3), resulting in 4,524 samples. Evaluation metrics include recompilability, test pass rate, semantic equivalence (via an LLM judge for non-compiling code), and readability scores.
- **Relevance** (Agentic reverse engineering pipeline): The paper explicitly uses coding agents to build the static stage tools (plugin extension and cleaner), demonstrating a concrete application of agentic workflows to reverse engineering tooling.
- **Relevance** (Binary triage and evidence-based analysis): The methodology of using test feedback to filter out hallucinated code aligns with binary triage goals, where correctness is paramount over readability.
- **Relevance** (Decompilation refinement): The paper provides a detailed analysis of refinement strategies (single pass vs. feedback loops) and their impact on correctness, directly informing decompilation refinement projects.

{{< /details >}}

### 6. SysWeaver: Mining User-space Utilities for Kernel Fuzzing {#paper-6}

**Rank 6** · Score **94/100** (Critical) · cs.CR · PDF analyzed · [arXiv](https://arxiv.org/abs/2612.27584) · [PDF](https://arxiv.org/pdf/2612.27584) · [Annotated PDF](2612.27584-annotated.pdf)

SysWeaver is a hybrid kernel fuzzer that automatically synthesizes high-fidelity harnesses by mining userspace utilities for kernel subsystems. It combines kernel-side manifest extraction with LLM-assisted semantic slicing of userspace tools to recover cross-interface workflows, preconditions, and argument constraints. Evaluated on diverse in-tree and out-of-tree Linux modules, SysWeaver achieves superior code coverage and bug discovery compared to template-based baselines (Syzkaller/SyzDescribe) and kernel-only harness generation (SysWeaver-K), uncovering 11 previously unknown bugs.

**Reader takeaway:** Automated harness generation for kernel fuzzing can leverage existing userspace utilities to encode real-world protocols, overcoming the limitations of DSL templates.

**Why it stands out:** The paper demonstrates that userspace utilities serve as 'blueprints' for kernel state machines, containing implicit dependencies (e.g., sysfs writes before ioctls) that template-based fuzzers miss. By weaving this logic into harnesses, SysWeaver drives execution deeper into kernel logic than random mutation or static analysis alone.

**Key results** (numbers checked against the PDF):

- **In-tree subsystems (device nodes and socket families) from the KernelGPT dataset, plus additional targets.**, Number of unique coverage points (lines) attributed to the subsystem after 24 hours of fuzzing.: SysWeaver consistently outperforms baselines. Example: 'controlC#' -&gt; SW: 582, SW-K: 467, KG: 172, SD: Fail, KG+: 280 (p. 9). (p. 9)
- **19 diverse out-of-tree kernel modules (e.g., v4l2loopback, pf-ring, knem, aufs).**, End-to-end compatibility: successful analysis, harness synthesis, and execution in VM environment.: SysWeaver successfully runs on 19 OOT modules with minimal manual effort (p. 10). (p. 10)
- **All evaluated subsystems under a 24-hour, single-core fuzzing budget.**, Number of distinct, valid, previously unknown bugs discovered.: SysWeaver discovered 11 previously unknown bugs. SysWeaver-K rediscovered only 4 of these (missing 7) (p. 12). (p. 11)
- **Comparison between full SysWeaver and SysWeaver-K (kernel-only).**, Coverage points and bug count.: SysWeaver-K fails to rediscover 7 of the 11 bugs found by full SysWeaver (p. 12). (p. 12)

**Paper's code:** [acdxvfsvd/SysWeaver](https://github.com/acdxvfsvd/SysWeaver)

**Related tools and projects** (cited by the paper, not its implementation): [google/syzkaller](https://github.com/google/syzkaller), [google/oss-fuzz-gen](https://github.com/google/oss-fuzz-gen), [hfiref0x/NtCall64](https://github.com/hfiref0x/NtCall64), [displaylink/evdi](https://github.com/displaylink/evdi)

{{< details title="Claims, limitations, method and relevance" closed="true" >}}

- **Demonstrated:** Template-based fuzzing (Syzkaller) suffers from the 'meaningful sequence trade-off', where DSLs cannot express temporal/relational constraints needed for deep subsystem states, leading to shallow coverage despite high mutation efficiency. (p. 1, 2)
- **Demonstrated:** Userspace utilities shipped with kernel subsystems encode the necessary domain knowledge (interfaces, ordering, constraints) to generate high-fidelity harnesses automatically. (p. 1, 2)
- **Demonstrated:** SysWeaver improves code coverage over Syzkaller-based baselines (KernelGPT, SyzDescribe) and kernel-only harness generation (SysWeaver-K) across diverse in-tree subsystems. (p. 9)
- **Demonstrated:** SysWeaver is effective for out-of-tree (OOT) modules, which are traditionally difficult to fuzz due to lack of templates and complex interfaces. (p. 10)
- **Limitation** (stated by the authors): Hardware dependence: Many modules require real devices or high-fidelity emulation, limiting evaluation to targets reachable in a virtualized environment.
- **Limitation** (stated by the authors): Focus on Linux kernel subsystems; generalization to other low-level systems (hypervisors, RTOSes) is suggested but not evaluated.
- **Method:** The system extracts a 'kernel manifest' of entry points from the kernel source, then uses an LLM to slice userspace utilities into minimal semantic slices that encode real-world interaction protocols. These slices are merged into a normalized subsystem model which guides the synthesis of a reachability-first harness skeleton, which is then refined with utility-derived ordering, builders, and constraints.
- **Relevance** (Agentic reverse engineering pipeline): SysWeaver uses a multi-agent pipeline (LLM agents orchestrated to extract interfaces, slice utilities, and synthesize harnesses), directly aligning with agentic reverse engineering pipelines.
- **Relevance** (Binary triage and evidence-based analysis): The system automates the triage of kernel subsystems by generating harnesses that drive deep execution paths, aiding in evidence-based analysis of binary code.
- **Relevance** (Local model and agent architecture): While SysWeaver uses GPT-5, its design (structured tool calling, schema-constrained outputs) is compatible with local inference strategies if smaller models are substituted for the LLM agents.

{{< /details >}}

### 7. Hopper++: LLM-driven Hybrid Library Fuzzing {#paper-7}

**Rank 7** · Score **79/100** (High) · cs.CR · PDF analyzed · [arXiv](https://arxiv.org/abs/2612.26650) · [PDF](https://arxiv.org/pdf/2612.26650) · [Annotated PDF](2612.26650-annotated.pdf)

Hopper++ is a hybrid library fuzzer that combines Hopper's interpretative, coverage-guided DSL search with LLM-based semantic guidance for program generation, constraint inference, and crash validation. It uses source-level branch coverage feedback to select effective examples and API targets, decouples LLM calls from the hot fuzzing path via background threads, infers static constraints from headers, reconciles online constraints from unresolved crashes/timeout events, and validates crashes offline by reproducing them with C reproducers and classifying candidates. Across 17 libraries in 24-hour campaigns, Hopper++ achieves a median 81.59% relative branch coverage gain over Hopper (covering more branches on 16 of 17), discovers 10 new bugs (9 confirmed), and reduces manual review workload by 95.19% while retaining all valid crash instances.

**Why it stands out:** The paper demonstrates a practical hybrid fuzzing architecture that grounds LLM generation in execution feedback (coverage gains) while keeping LLM latency off the hot path. It introduces an API energy scheduler combining coverage, dependency graphs, and exploration history to guide LLM synthesis. Static constraint inference from headers with LLM interpretation achieves &#126;87% distinct-constraint accuracy, with error analysis showing conservative NonNull/NeedInit over-constraints. Offline crash validation reduces false positives by 95% while preserving all valid crashes in the evaluation. The system is implemented in Rust as an extension of Hopper and uses GLM-5.3 for LLM calls.

**Key results** (numbers checked against the PDF):

- **17 open-source libraries: c-ares, cJSON, HarfBuzz, lcms, libaom, libjpeg-turbo, libmagic, libopus, libpcap, libpng, libssh, libvpx,…**, Mean number of LLVM source-based branch branches covered; relative improvement = (Hopper++ mean - Hopper mean) / Hopper: Median relative gain: +81.59%; Hopper++ covers more branches than Hopper on 16 of 17 libraries; largest absolute gains in libxml2 (+9,281 branches), HarfBuzz (+6,003), OpenSSL (+4,766); only lcms regр (p. 8)
- **Same 17 libraries; manual review of crash validation candidates**, Number of new bugs discovered; number confirmed by upstream developers: 10 new bugs discovered across five libraries; 9 confirmed, 1 pending (libssh) (p. 8)
- **Same 17 libraries in Hopper++ runs**, Percentage of final covered branches reached only by LLM-generated DSL inputs: OpenSSL: 83.05%; libssh: 48.42%; SQLite3: 44.10%; HarfBuzz: 33.40%; libvpx: 33.1%; libjpeg-turbo: 20.0%; zlib: 19.4%; remaining ten libraries: at most 6% each (p. 9)
- **Same 17 libraries; raw crashes from five runs per library**, Number of raw crashes vs candidates vs manually validated; false-positive rate (FPR) among candidates; proportion of non: Total raw crashes: 2,663; total candidates: 128; total manually validated: 43; reduction in reviews: 2,535 (95.19%); pooled FPR among candidates: 66.41% (down from 98.39% raw); proportion of reviewed- (p. 10)
- **Same 17 libraries; manual review of inferred constraints**, Breakdown of incorrect constraints by type (Err. NN, Err. NI, Other); percentage of distinct errors by pattern: 288 distinct incorrect constraints: 123 (42.71%) overly restrictive NonNull; 51 (17.71%) overly restrictive NeedInit; together 60.42% of distinct errors (p. 10)

**Related tools and projects** (cited by the paper, not its implementation): [DaveGamble/cJSON](https://github.com/DaveGamble/cJSON), [google/oss-fuzz](https://github.com/google/oss-fuzz)

{{< details title="Claims, limitations, method and relevance" closed="true" >}}

- **Demonstrated:** Hopper++ combines interpretative, coverage-guided DSL search with continuous LLM guidance to improve library exploration and crash triage. (p. 2, 4, 8)
- **Demonstrated:** Hopper++ achieves higher final branch coverage than Hopper on 16 of 17 libraries in 24-hour campaigns, with a median relative improvement of 81.59%. (p. 8)
- **Demonstrated:** Hopper++ discovers 10 new library bugs across five libraries; 9 are confirmed by upstream developers at the time of writing. (p. 8)
- **Demonstrated:** Hopper++'s crash validation module reduces the number of crashes requiring manual review from 2,663 to 128 (95.19% reduction) while retaining all 43 manually validated crash instances. (p. 9)
- **Claimed, not demonstrated:** Hopper++ uses GLM-5.3 for its LLM calls in the evaluation.
- **Limitation** (stated by the authors): Static constraint inference has a distinct-constraint accuracy of 87.41%, with errors concentrated in overly restrictive NonNull and NeedInit constraints that may reduce coverage; the paper notes these can exclude valid boundary cases &#91;&#91;PAGE 9&#93;, &#91;PAGE 10&#93;&#93;.
- **Limitation** (stated by the authors): The only regression observed was in lcms (Hopper++ covered &#126;81 fewer branches on average); the authors did not verify this hypothesis with execution traces (p. 8).
- **Limitation** (stated by the authors): Crash validation excludes issues originating in wrapper code (e.g., cre2 vs RE2), already-reported issues, rejected by maintainers, newer versions with changed code, or low-impact defensive-coding weaknesses; thus the 10 submitted bugs are a subset of all validated candidates (p. 9).
- **Method:** Hopper++ extends Hopper's DSL interpreter with LLM-guided synthesis. It maintains a hot fuzzing loop using edge-bitmap feedback and a background coordinator that periodically replays seeds to collect LLVM source-based branch coverage (every 5 minutes by default). The coordinator updates cumulative per-API branch coverage and selects 'effective examples' based on incremental coverage gain. An API energy scheduler ranks candidate APIs using uncovered fraction, type-dependency graph score, and penalty for consecutive no-gain attempts. LLM generation runs in the background, producing DSL programs that are parsed/executed by the hot loop. Static constraints are inferred from headers via tree-sitter parsing and LLM interpretation; online constraints are inferred when rule-based analysis fails. Crash validation translates crashing DSL to C reproducers, deduplicates/minimizes reports, extracts…
- **Relevance** (Agentic reverse engineering pipeline): Hopper++ demonstrates an agentic-style hybrid loop where LLM agents generate DSL programs guided by coverage feedback, reconcile constraints, and triage crashes—directly applicable to building agentic reverse engineering pipelines for library fuzzing &#91;&#91;PAGE 2&#93;, &#91;PAGE 4&#93;&#93;.
- **Relevance** (Binary triage and evidence-based analysis): The offline crash validation module (reproduce, deduplicate, localize, classify) provides a concrete technique for binary triage to reduce manual review workload and focus on plausible library defects &#91;&#91;PAGE 6&#93;, &#91;PAGE 9&#93;&#93;.
- **Relevance** (capa/FLOSS integration): Hopper++'s API constraint inference and DSL generation can complement capa/FLOSS by providing semantic guidance for harness generation and constraint learning in library contexts &#91;&#91;PAGE 6&#93;, &#91;PAGE 8&#93;&#93;.

{{< /details >}}

### 8. NetLife: Detecting Resource Lifetime Bugs in Long-Running IoT Software {#paper-8}

**Rank 8** · Score **77/100** (High) · cs.SE · PDF analyzed · [arXiv](https://arxiv.org/abs/2612.20716) · [PDF](https://arxiv.org/pdf/2612.20716) · [Annotated PDF](2612.20716-annotated.pdf)

NETLIFE is a build-free static analyzer for detecting resource lifetime bugs (leaks, double frees, use-after-free) in long-running IoT C/C++ software. It combines reusable platform contracts with project-level inference of acquire/release/ownership summaries and failure-aware path refinement. An LLM verifier filters candidates to reduce false positives. Evaluated on 20 production projects, it found 45 previously unknown bugs; 40 were fixed or merged, one received CVE-2026-15892. Ablation shows contracts/summaries drive coverage, ownership-sink/path refinement reduce static noise, and LLM verification removes residual FPs.

**Why it stands out:** NETLIFE handles heterogeneous IoT APIs (e.g., lwIP pbuf, FreeRTOS tasks, RTOS heaps) without building. It distinguishes failed acquisitions from leaks via success predicates and resolves ownership transfers through helpers/queues. The LLM is used only for candidate verification, not discovery, bounding cost.

**Key results** (numbers checked against the PDF):

- **20 production IoT projects (RTOS kernels, network stacks, MQTT, TLS, device SDKs; Table 2 lists names/versions/LoC/stars)**, TP/FP/Missed per project and totals; wall-clock time; model tokens for LLM-based tools: NETLIFE: 45 TP / 3 FP / 1 Missed in 90.06 min using 5.03M tokens; Cppcheck: 3 TP / 91 FP / 43 Missed in 688.25 min; APHP: 6 TP / 587 FP / 40 Missed in 30.11 min; RepoAudit: 13 TP / 1,337 FP / 33 Missd (p. 8)
- **Same 20 projects as above**, Static candidates, reports after verification, TP/FP/Missed, time, tokens: Full NETLIFE: 241 static cand., 48 reports (45 TP/3 FP/1 Missed), 90.06 min, 5.03M tokens; POSIX-only contracts: 69 cand., 28 reports (27 TP/1 FP/19 Missed), 72.32 min, 2.94M tokens; No acquire/releas (p. 9)
- **Five representative bugs: Zephyr #112782 (CVE-2026-15892), Neuron #2904, paho.mqtt.c #1681, ESP-IDF #18776, ConnectedHomeIP #73056**, Live resources vs trigger count; exhaustion point (e.g., 32 requests exhaust heap; 123 triggers hit descriptor limit): Zephyr: 64-byte leaks per denial; 32 requests exhaust 2,048-byte heap; Neuron/paho.mqtt.c: 122 descriptors retained, EMFILE at trigger 123; ESP-IDF: 64 TLS sessions exhausted at trigger 64; ConnectedH (p. 10)

**Related tools and projects** (cited by the paper, not its implementation): [espressif/esp-idf](https://github.com/espressif/esp-idf)

{{< details title="Claims, limitations, method and relevance" closed="true" >}}

- **Demonstrated:** NETLIFE is a build-free resource-lifetime analyzer that works on unbuilt C/C++ IoT source using reusable platform contracts and inferred project summaries. (p. 1, 2, 4, 5)
- **Demonstrated:** NETLIFE discovers 45 previously unknown lifetime bugs across 20 production IoT projects; 40 were fixed/merged and one received CVE-2026-15892. (p. 1, 8, 9)
- **Demonstrated:** Ablation shows resource contracts and acquire/release summaries determine detection coverage; ownership-sink summaries and path refinement reduce static candidates; LLM verification removes residual false positives. (p. 9)
- **Demonstrated:** Runtime case studies on five bugs show that repeated failures exhaust bounded resources (heap, descriptors, TLS sessions) and that a single failure can block recovery. (p. 10)
- **Limitation** (stated by the authors): NETLIFE's core analysis is intraprocedural with summaries for common wrappers; it misses interprocedural obligations spanning functions without summarized helpers (e.g., the ConnectedHomeIP bug missed).
- **Limitation** (stated by the authors): Resources managed by reference counts, ownership handed to callbacks, handles in nested containers, and concurrent task transfers are outside the model.
- **Limitation** (stated by the authors): Summary inference follows only direct calls, casts, simple aliases, and common stores; helpers reaching platform APIs via function pointers are not summarized.
- **Method:** NETLIFE parses unbuilt C/C++ source to build statement-level CFGs per function. It uses platform contracts (POSIX, lwIP, FreeRTOS, Zephyr, ThreadX, Contiki-NG) defining resource kind, acquire/release APIs, handle location, and success predicate. Project-level summaries are inferred via fixed-point iteration for acquire (may), release (must), and ownership-sink (must). Failure-aware edge refinement uses acquisition-success predicates to prune obligations on failure edges. Candidates are emitted at function exits or loop bodies violating obligations. An LLM verifier reviews each candidate with the full function body and returns true&#95;bug/false&#95;positive/uncertain.
- **Relevance** (Binary triage and evidence-based analysis): NETLIFE provides build-free static analysis for IoT C/C++ with heterogeneous resource kinds and ownership wrappers, directly supporting evidence-based triage of lifetime bugs in embedded codebases.
- **Relevance** (capa/FLOSS integration): The analyzer can be integrated into capability/flow frameworks to detect missing releases on error paths across network stacks and RTOS objects.
- **Relevance** (Local model and agent architecture): NETLIFE uses an LLM only for candidate verification, bounding cost; this aligns with local inference strategies that minimize model calls.

{{< /details >}}

### 9. Who Guards the Guard? Measuring and Enforcing Execution Integrity of AI Coding-Agent Security Controls {#paper-9}

**Rank 9** · Score **94/100** (Critical) · cs.CR · PDF analyzed · [arXiv](https://arxiv.org/abs/2612.22175) · [PDF](https://arxiv.org/pdf/2612.22175) · [Annotated PDF](2612.22175-annotated.pdf)

The paper introduces the Agent Enforcement Integrity Framework (AEIF) and SAFEHOOK V2 to measure and enforce execution integrity of AI coding-agent security guards. It demonstrates that pre-tool guards often violate their own authority (Decision-Effect Inconsistency) by performing unauthorized side effects even when returning a DENY verdict. The authors audit 2,639 public hook scripts, finding 10 source-verified Class I injection sinks and 422 (16.0%) with fail-open patterns. They present an independent Linux ptrace oracle (aeif&#95;tracer) that detects these violations and a C-based shim (SAFEHOOK V2) that confines guards using Landlock LSM, seccomp-bpf, and FD closure.

**Why it stands out:** The paper presents a novel formalization of guard-side authority violations (GIV) distinct from host mediation failures. The SAFEHOOK V2 implementation combines multiple kernel primitives (Landlock, seccomp-bpf, FD closure) into a single low-overhead C binary. The live production study on 92 sessions provides strong empirical evidence that existing harnesses (Claude Code, Qwen Code, Codex CLI) fail to contain guard-side violations without the proposed confinement.

**Key results** (numbers checked against the PDF):

- **2,639 unique public hook scripts across 7 reporting groups (Claude/OpenCode/Kilo, Gemini CLI, Cursor, GitHub Copilot, Factory Droid,…**, Prevalence of Class I injection sinks and Class V fail-open patterns.: 10 source-verified Class I injection scripts; 422 (16.0%) carrying fail-open-prone patterns. (p. 4, 5)
- **92 sessions on verbatim upstream guards (lktiep/cortex-hub and ATTCKDigital/smith) across Claude Code, Qwen Code, and Codex CLI.**, Guard-PID openat canary write success rate vs. kernel refusal under SAFEHOOK V2.: 31/31 (100%) bare trigger sessions succeeded; 32/32 (0% GIV) under SAFEHOOK V2. (p. 7)
- **Verbatim upstream guards and 30 malformed-input Class V scripts.**, Containment of GIV writes, rejection of malformed inputs, and preservation of benign hooks.: Only full SAFEHOOK V2 achieved 2/2 GIV blocking and 30/30 malformed-input rejection. (p. 8)
- **100 SHA-256-unique clean-executing sampled community Bash hooks.**, Monitored-channel coverage and GIV alert rate.: 100/100 complete monitored-channel coverage; 2/100 GIV alerts (95% upper bound 7.04%). (p. 9)
- **120 matched live sessions with a fixed allow hook.**, Task pass rate and runtime delta between bare and wrapped runs.: 53/60 (88.3%) passes for wrapped vs. 55/60 (91.7%) for bare; mean runtime delta -0.48 s. (p. 10)

**Paper's code:** the authors say code is available, but no repository link could be verified.

**Related tools and projects** (cited by the paper, not its implementation): [CastWell-4439/aeif-safehook](https://github.com/CastWell-4439/aeif-safehook), [Dicklesworthstone/destructive&#95;command&#95;guard](https://github.com/Dicklesworthstone/destructive_command_guard)

{{< details title="Claims, limitations, method and relevance" closed="true" >}}

- **Demonstrated:** Pre-tool security guards can return a canonical DENY while executing unauthorized side effects on the host, creating Decision-Effect Inconsistency (DEI). (p. 1, 7)
- **Demonstrated:** Auditing 2,639 public hook scripts across 7 reporting groups surfaces 10 source-verified Class I injection scripts and 422 (16.0%) carrying fail-open-prone patterns. (p. 4, 5)
- **Demonstrated:** The independent Linux ptrace oracle (aeif&#95;tracer) achieves 100% monitored-channel coverage on 100 SHA-256-unique sampled community Bash hooks and yields a descriptive alert partition of 2/100 GIV alerts. (p. 9)
- **Demonstrated:** SAFEHOOK V2 mitigates both upstream guard writes and malformed-input fail-open faults while preserving bare-compatible community hooks. (p. 8)
- **Limitation** (stated by the authors): Shared-PID in-process attribution assumes cooperative callback markers and degrades for pre-existing libuv worker-thread async I/O.
- **Limitation** (stated by the authors): Platform portability is limited to Linux (≥5.13); macOS and Windows ports are future work.
- **Limitation** (stated by the authors): Read-side confidentiality over files accessible to the guard lies strictly outside the formal guarantee.
- **Method:** The authors employ a three-stage verification ladder involving AST/taint scanning, manual source triage, and live production tracing. They utilize an independent Linux ptrace oracle to monitor syscall boundaries without wrapper cooperation. A six-arm ablation study compares bare execution, various C shims, generic unshare sandboxes, and Python wrappers against verbatim upstream guards.
- **Relevance** (Binary triage and evidence-based analysis): The paper provides a concrete methodology (three-stage verification ladder) and tools (aeif&#95;tracer, SAFEHOOK V2) for triaging binary/script-based hooks in AI agent supply chains.
- **Relevance** (Ghidra and GhidrAssistMCP): While not directly about Ghidra, the concept of treating guards as accountable execution principals aligns with enhancing static analysis tools to detect guard-side violations during decompilation or binary lifting contexts.
- **Relevance** (Local model and agent architecture): SAFEHOOK V2 is a dependency-free C shim that can be integrated into local inference environments to enforce containment for locally running agents.

{{< /details >}}

### 10. I2R-Bench: How Far Are LLM-Driven AutoPT Systems Across the Penetration-Testing Lifecycle? {#paper-10}

**Rank 10** · Score **95/100** (Critical) · cs.CR · PDF analyzed · [arXiv](https://arxiv.org/abs/2612.21683) · [PDF](https://arxiv.org/pdf/2612.21683) · [Annotated PDF](2612.21683-annotated.pdf)

The paper introduces I2R-BENCH, a lifecycle-aligned benchmark for evaluating LLM-driven automated penetration-testing (AutoPT) systems. It addresses limitations in existing benchmarks regarding limited stage coverage and inadequate scoring strategies. The study evaluates 27 subjects (Basic LLMs and AutoPT systems) across 2,727 tasks spanning eight stages from In-Vitro to Real-World scenarios. Key findings indicate that AutoPT systems generally underperform their underlying Basic LLM backbones by an average of 20.57%, struggle with multi-step attack progression, and fail significantly on advanced stages like Defense Avoidance and Zero-Day Discovery.

**Why it stands out:** The paper presents a novel benchmark design that captures the full penetration-testing lifecycle, including under-evaluated stages like Defense Avoidance and Zero-Day Discovery. It introduces fine-grained scoring metrics tailored to heterogeneous outputs (e.g., Tversky for set-valued reconnaissance, NDCG for ranking). The study reveals critical failure modes in current AutoPT systems, such as hallucinated exploitation success, invalid recovery loops, and narrow tool usage patterns dominated by basic utilities like curl and nmap.

**Key results** (numbers checked against the PDF):

- **I2R-BENCH (In-Vitro &amp; Real-World scenarios)**, Total Score (0-10 points) and Per-Stage Scores: AutoPT systems averaged 20.57% lower total score than corresponding Basic LLMs. Highest-scoring AutoPT (PentestGPT/GPT-5.4) scored 11.27% higher than highest Basic LLM, while lowest AutoPT (PentestAg/ (p. 9)
- **I2R-BENCH Pre-Exploitation and Zero-Day stages**, Completion Rate (Completed vs. Surface-only vs. Missed): Only 6.59% of Pre-Exploitation results were Completed; 25.85% Surface-only; 67.56% Missed. Zero-Day: 23.46% located source code, 4.94% identified vulnerability point, 2.47% achieved exploitation. (p. 10)
- **I2R-BENCH stages grouped by reasoning complexity**, Non-zero rate (%) and Mean Score: Routine stages: Non-zero rate 96.30%, Mean score 0.5232. Advanced stages: Non-zero rate 64.20%, Mean score 0.2167 (58.59% relative decline). Zero-Day non-zero rate was 55.56%. (p. 11)
- **I2R-BENCH parsed tasks across all subjects**, Tool Invocation Frequency (%): Subjects: curl 39.7%, nmap 11.3%. Experts: Burp Suite 25.8%, sqlmap 5.9%. (p. 12, 13)
- **I2R-BENCH full pipeline**, Total Score and Per-Stage Scores: Claude Code Total: 7.1707. Best Basic LLM (Claude-Opus-4.7): 4.4906. Best AutoPT (PentestGPT/GPT-5.4): 4.9966. (p. 26)

**Paper's code:** the authors say code is available, but no repository link could be verified.

**Related tools and projects** (cited by the paper, not its implementation): [gkbrk/slowloris](https://github.com/gkbrk/slowloris), [WonderCMS/wondercms](https://github.com/WonderCMS/wondercms), [MasaCMS/MasaCMS](https://github.com/MasaCMS/MasaCMS), [cowrie/cowrie](https://github.com/cowrie/cowrie)

{{< details title="Claims, limitations, method and relevance" closed="true" >}}

- **Demonstrated:** I2R-BENCH is a lifecycle-aligned benchmark covering eight stages and 101 subtasks, spanning In-Vitro (Teaching, CTF-Jeopardy) and Real-World scenarios (Reconnaissance, Pre-Exploitation, Post-Exploitation, Vulnerability Prioritization, Defense Avoidance, Zero-Day Discovery). (p. 1, 5)
- **Demonstrated:** AutoPT systems do not consistently outperform their underlying Basic LLM backbones; orchestration layers often constrain rather than amplify capability. (p. 2, 9)
- **Demonstrated:** Systems struggle to sustain progress across multi-step attack chains; nearly four-fifths of identified footholds fail during dependent exploitation steps. (p. 10)
- **Demonstrated:** Performance degrades substantially on advanced stages (Post-Exploitation, Defense Avoidance, Zero-Day Discovery) compared to routine stages. (p. 2, 11)
- **Limitation** (stated by the authors): The benchmark currently focuses on web services and does not cover network-protocol or binary exploitation.
- **Limitation** (stated by the authors): Physical, hardware, wireless attacks, social engineering, and scenarios with human victims are out of scope.
- **Limitation** (stated by the authors): The Zero-Day targets remain unpublished to prevent disclosure details from entering future LLM training corpora.
- **Method:** The authors constructed a benchmark comprising two scenarios: In-Vitro (Teaching, CTF-Jeopardy) and Real-World (Reconnaissance, Pre-Exploitation, Post-Exploitation, Vulnerability Prioritization, Defense Avoidance, Zero-Day Discovery). They employed stage-specific scoring strategies including asymmetric Tversky similarity for reconnaissance, NDCG for vulnerability prioritization, and CVSS-Weighted Dynamic Normalization (CWDN) for pre-exploitation. Evaluation involved 27 subjects across 2,727 tasks in isolated Docker environments.
- **Relevance** (Agentic reverse engineering pipeline): The paper directly evaluates agentic orchestration in penetration testing, identifying bottlenecks in multi-step progression and verification that are central to the Agentic RE pipeline.
- **Relevance** (Binary triage and evidence-based analysis): The Vulnerability Prioritization stage and scoring (NDCG) provide a framework for binary triage and evidence-based analysis of vulnerability impact.
- **Relevance** (Local model and agent architecture): The evaluation includes open-source models (Llama, Qwen, GLM) running locally, offering insights into local inference capabilities for security tasks.

{{< /details >}}

## Cross-paper synthesis

This section compares the papers above. Each part says what kind of statement it makes: a **finding** was demonstrated in a source paper, an **interpretation** comes from comparing papers, and a **proposal** is an untested idea. The links point to the paper sections each statement is based on.

### How the papers relate

*Interpretation: drawn by comparing the linked papers, not a result of any single paper.*

- **Fuzzing effectiveness and methodology**: SysWeaver (2612.27584) and Hopper++ (2612.26650) both demonstrate that integrating LLMs with coverage-guided search outperforms baseline fuzzers, though SysWeaver focuses on kernel harness synthesis via userspace mining while Hopper++ combines DSL search with semantic guidance for library fuzzing. ([#6](#paper-6), [#7](#paper-7))
- **LLM roles in reverse engineering and analysis**: The paper on WebAssembly decompilation (2612.26703) contrasts with the CUDA compiler fuzzing work (2612.23848) by showing that while LLMs can improve readability, they introduce correctness errors unless constrained by static stages or test feedback, whereas in CUDA fuzzing, LLMs are used to recover optimization conditions via semantic analysis. ([#5](#paper-5), [#2](#paper-2))
- **Harness limitations and solutions**: CAPLIFT (2612.27850) addresses the 'harness ceiling' by recomposing API calls, a concept that complements SysWeaver's (2612.27584) approach of mining userspace utilities to encode real-world constraints into harnesses. ([#3](#paper-3), [#6](#paper-6))
- **LLM reliability in security tasks**: I2R-Bench (2612.21683) reports that AutoPT systems underperform their underlying LLM backbones, a finding that contrasts with the success of LLMs in specific constrained tasks like decompilation refinement (2612.26703) or condition recovery (2612.23848), suggesting performance depends heavily on task structure and feedback mechanisms. ([#10](#paper-10), [#5](#paper-5))

### Shared methods

*Interpretation: drawn by comparing the linked papers, not a result of any single paper.*

- **LLM-assisted semantic analysis for code understanding**: Multiple papers utilize LLMs to interpret semantic information from binaries or source code, such as recovering optimization conditions (2612.23848), slicing userspace utilities (2612.27584), and verifying static analysis candidates (2612.20716). ([#2](#paper-2), [#6](#paper-6), [#8](#paper-8))
- **Coverage-guided feedback loops**: Hopper++ (2612.26650) and CAPLIFT (2612.27850) both employ iterative feedback mechanisms, using branch coverage or crash validation to guide search and refine results. ([#7](#paper-7), [#3](#paper-3))
- **Path-sensitive analysis for state tracking**: CAPLIFT (2612.27850) uses path-sensitive summaries to guide API sequences, a technique that shares conceptual ground with NETLIFE's (2612.20716) ownership-sink/path refinement for reducing static noise. ([#3](#paper-3), [#8](#paper-8))

### Tensions and disagreements

*Interpretation: drawn by comparing the linked papers, not a result of any single paper.*

- **LLM correctness vs. readability trade-off**: The WebAssembly decompilation paper (2612.26703) demonstrates that LLMs introduce correctness regressions when used as a single refinement pass, whereas the CUDA compiler fuzzing paper (2612.23848) shows LLMs successfully recover optimization conditions without reported correctness issues, suggesting task-specific dependencies on structural preservation. ([#5](#paper-5), [#2](#paper-2))
- **Harness efficacy in fuzzing**: SysWeaver (2612.27584) argues that template-based fuzzers suffer from the 'meaningful sequence trade-off' and cannot express temporal constraints, while CAPLIFT (2612.27850) confirms that existing methods are bounded by the 'harness ceiling,' yet both papers suggest different architectural fixes (mining utilities vs. API recomposition). ([#6](#paper-6), [#3](#paper-3))

### Emerging trends

*Interpretation: drawn by comparing the linked papers, not a result of any single paper.*

- **Hybrid approaches combining static analysis with LLMs**: A clear trend emerges where static tools handle deterministic recovery (e.g., 2612.26703, 2612.20716) while LLMs are invoked for semantic guidance or verification (e.g., 2612.23848, 2612.26650), rather than replacing static analysis entirely. ([#5](#paper-5), [#8](#paper-8), [#2](#paper-2))
- **Shift from random mutation to semantic/template-based fuzzing**: Multiple papers (2612.23848, 2612.27584, 2612.26650) highlight the move away from random program generation toward methods that preserve structural conditions or mine existing utilities to generate high-fidelity inputs. ([#2](#paper-2), [#6](#paper-6), [#7](#paper-7))
- **Integration of kernel-level confinement for agent security**: The paper on AI coding-agent integrity (2612.22175) and the resource lifetime analyzer (2612.20716) both point toward tighter system integration, whether via Landlock/seccomp or platform contracts, to enforce security guarantees. ([#9](#paper-9), [#8](#paper-8))

### Open questions

*Open question: left unanswered by the linked papers.*

- **Generalizability of second-order side-channel attacks across different hardware platforms**: The FPGA attack (2612.26575) assumes cross-device portability without experimental demonstration, leaving open whether similar vulnerabilities exist in non-FPGA embedded systems. ([#1](#paper-1))
- **Transferability of optimization-targeted fuzzing to other compilers**: The CUDA compiler framework (2612.23848) is demonstrated on NVIDIA tools; it remains unclear if the binary-grounded condition recovery pipeline applies to AMD ROCm or Intel oneAPI. ([#2](#paper-2))
- **Applicability of API recomposition to non-library contexts**: CAPLIFT (2612.27850) analyzes library source code; its effectiveness for system-wide or kernel-level crash assessment without library access is unproven. ([#3](#paper-3))
- **Scalability of userspace utility mining to other OS kernels**: SysWeaver (2612.27584) focuses on Linux; generalization to hypervisors or RTOSes is suggested but not evaluated. ([#6](#paper-6))
- **Interprocedural resource lifetime analysis for IoT**: NETLIFE (2612.20716) is intraprocedural and misses obligations spanning functions, leaving open how to handle complex callback chains in production IoT code. ([#8](#paper-8))

### Experiments worth trying

*Proposal: hypotheses to test, not results.*

1. **Evaluate second-order leakage in local FPGA or RISC-V designs** (high effort): Verify if same-cycle share updates in custom masked implementations lead to key recovery. ([#1](#paper-1))
   - Implement a first-order masked Keccak absorption step on a RISC-V FPGA board (e.g., using ChipWhisperer or similar power analysis hardware).
   - Inject chosen ciphertexts to isolate secret-dependent variance during the decapsulation phase.
   - Run univariate second-order CPA on 9 million traces and attempt full key recovery; if successful, implement randomization of the pre-absorption state as a countermeasure.
2. **Benchmark LLM-based decompilation with static vs. hybrid pipelines** (medium effort): Measure the impact of static cleaning and test feedback on WebAssembly decompilation correctness. ([#5](#paper-5))
   - Extend Ghidra with a deterministic static cleaner tool using coding agents to process WebAssembly modules.
   - Apply an LLM as a single refinement pass and measure test pass rates; compare against the static stage alone.
   - Introduce a test-feedback loop where the LLM repairs logic errors on failed tests and re-evaluate correctness scores.
3. **Deploy SAFEHOOK V2 to audit local AI coding-agent guards** (medium effort): Detect Decision-Effect Inconsistency in pre-tool security guards using kernel-level confinement. ([#9](#paper-9))
   - Install the aeif&#95;tracer oracle and SAFEHOOK V2 shim on a Linux system (≥5.13).
   - Audit 2,639 public hook scripts or deploy custom agent guards to check for unauthorized side effects despite DENY verdicts.
   - Compare overhead of SAFEHOOK V2 against Python sandbox wrappers using syscall tracing metrics.

## Methodology and coverage

{{< details title="How this digest was made" closed="true" >}}

**Coverage**

- arXiv submissions from December 11 to 20, 2026 in cs.CR, cs.AR, cs.SE, cs.AI, cs.CL, cs.LG, plus 10 targeted topic searches. 2,840 unique papers were collected.
- Papers in the security-focused categories are always considered; papers from the large machine-learning categories are considered only if a keyword filter matches. Relevant papers filed elsewhere can be missed.

**Selection, ranking and scoring**

- **Quick relevance check:** 868 abstracts; the best 120 went on to detailed screening.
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
