# Project: A Zero-Trust Policy Proxy and Anomaly Detection Gateway for MCP

# 1. Introduction

The Model Context Protocol (MCP) provides a standardized interface through which Large Language Model (LLM) agents can discover and interact with external tools, services, and data sources. Although this architecture improves interoperability and enables more capable AI applications, it also introduces security risks associated with untrusted tool descriptions, external content, tool invocation parameters, and server responses.

Unlike conventional applications, LLM agents may interpret external content as instructions and use it to determine subsequent actions. As a result, an attacker may influence an agent without directly modifying the original user request. Examples include tool poisoning, indirect prompt injection, unauthorized tool invocation, privilege escalation, and sensitive information exfiltration.

Recent research has investigated these risks through threat modeling, security benchmarks, runtime inspection, semantic detection, and structured control of tool execution.

This literature review examines six relevant studies: MCP-GUARD, ShieldMCP, MCP Threat Modeling, MCPTox, MindGuard, and IPIGuard. The objective is to identify their contributions and limitations and determine how they inform the design of our proposed Zero-Trust MCP Security Gateway.

# 2. Related Work

## 2.1 MCP-GUARD: Multi-Stage Defense-in-Depth

Research problem

MCP-enabled agents are exposed to adversarial instructions through interactions with external tools. Traditional filtering approaches may detect explicit malicious patterns but struggle with context-dependent and semantically disguised attacks.

Proposed approach

Xing et al. propose MCP-GUARD, a multi-stage defense framework combining lightweight static scanning, neural detection, and an LLM-based arbitration mechanism.

The system first identifies suspicious content using inexpensive checks. More complex cases are evaluated using learned semantic representations, and an arbitration stage combines the available detection signals.

The authors also introduce MCP-AttackBench, a benchmark containing more than 70,000 attack-related samples designed to support systematic evaluation.

Evaluation and findings

The study reports 96.01% accuracy for its fine-tuned E5-based adversarial-prompt detector. This result supports the usefulness of semantic detection, although it should not be interpreted as an end-to-end security guarantee for arbitrary MCP deployments.

Limitations and relevance

MCP-GUARD demonstrates the value of layered inspection but does not, by itself, establish that semantic detection is sufficient for enforcing application-specific authorization requirements.

Our project draws on its layered-defense principle while proposing to combine static detection with explicit RBAC/ABAC authorization and inspection of both tool calls and returned content.

Reference: [1]

## 2.2 ShieldMCP: Runtime Security for MCP Tool Interactions

Research problem

Malicious MCP servers and poisoned tool content may influence agent behavior through tool descriptions, invocation parameters, and tool responses. Defenses must inspect these interactions without requiring substantial changes to existing clients and servers.

Proposed approach

Yergattikar presents ShieldMCP, a runtime security framework operating as a transparent proxy between MCP clients and servers.

Its inspection pipeline includes:

* Validation of tool descriptions and metadata.
* Examination of outbound tool-call parameters.
* Inspection of incoming tool responses.
* Structural and semantic security checks.

The framework also provides an interactive demonstration environment for observing attack scenarios and defense decisions.

Evaluation and findings

The EMNLP 2026 demonstration paper reports evaluation on 487 attack scenarios and 200 benign scenarios across 40 MCP servers. Its default rule-based backend achieves an 8.6% attack success rate on the evaluated scenarios, with median additional latency below 20 ms.

The authors also report that a fine-tuned classifier performs strongly on in-distribution examples but does not reliably generalize to paraphrased, multilingual, or encoded attacks.

Limitations and relevance

ShieldMCP is especially relevant because its transparent proxy architecture and bidirectional inspection overlap substantially with our proposed design.

Therefore, our project cannot claim that bidirectional MCP inspection is a new concept. Instead, we will investigate how explicit Zero-Trust authorization, semantic alignment with the original user request, cross-call monitoring, and auditable policy decisions can be integrated and evaluated within a unified gateway.

References: [2], [3]

## 2.3 MCP Threat Modeling and Tool Poisoning Vulnerabilities

Research problem

MCP introduces several interacting components with different trust assumptions. Security failures may occur when external tools, client applications, language models, or authorization services exchange information without adequate validation.

Proposed approach

Huang et al. analyze MCP security using the STRIDE and DREAD frameworks.

STRIDE identifies threat categories including spoofing, tampering, repudiation, information disclosure, denial of service, and elevation of privilege.

DREAD supports risk assessment using damage potential, reproducibility, exploitability, affected users, and discoverability.

The analysis considers six components: the MCP host, MCP client, LLM, MCP server, external data stores, and authorization server.

Findings

The study provides a structured basis for identifying trust boundaries and examining how prompt injection and tool poisoning can affect MCP-based applications.

Limitations and relevance

Threat modeling identifies potential vulnerabilities and security requirements, but it is not a substitute for implementing and experimentally evaluating a complete runtime defense.

Our project uses this work to guide the definition of attacker capabilities, trust boundaries, security policies, and reproducible attack scenarios.

Reference: [4]

## 2.4 MCPTox: Benchmarking Tool Poisoning

Research problem

Tool poisoning occurs when an attacker embeds malicious instructions in tool metadata, particularly tool descriptions. These instructions may influence an agent’s decisions even before the poisoned tool is executed.

Earlier examples of tool poisoning were difficult to compare systematically because they often relied on isolated attack demonstrations.

Proposed approach

Wang et al. introduce MCPTox, a benchmark based on 45 real-world MCP servers and 353 authentic tools.

The published benchmark contains 1,348 malicious test cases across ten risk categories. The authors evaluate 20 LLM agents to investigate their susceptibility to poisoned tool metadata.

Evaluation and findings

The study reports attack success rates reaching 72.8% for one evaluated model, demonstrating that tool poisoning can significantly affect agent behavior.

The findings also suggest that ordinary model-level safety mechanisms do not consistently prevent malicious actions induced by poisoned tool descriptions.

Limitations and relevance

MCPTox primarily serves as an attack benchmark rather than a complete runtime defense framework.

It is directly relevant to our proposed tool registration and metadata inspection module. Its attack scenarios may also inform the construction of malicious MCP tools in our reproducible test environment.

We will investigate which MCPTox scenarios can be adapted to our architecture and evaluation setup.

Reference: [5]

## 2.5 MindGuard: Decision-Level Detection of Tool Poisoning

Research problem

A tool poisoning attack may affect an agent’s decision-making process without requiring the poisoned tool itself to execute. Consequently, defenses that monitor only completed tool executions may miss the source of an attack.

Proposed approach

Wang et al. introduce MindGuard, which examines decision dependencies to detect and attribute tool poisoning.

The approach constructs a Decision Dependence Graph (DDG), using attention-derived signals to represent relationships between concepts involved in an agent’s tool-selection decisions.

Graph-based analysis is then used to identify suspicious dependencies and attribute potential poisoning sources.

Evaluation and findings

The authors report average precision of approximately 94–99% for detecting poisoned invocations and attribution accuracy of approximately 95–100% in their evaluated settings, with processing times below one second.

Limitations and relevance

MindGuard’s approach depends on access to suitable internal model signals. Such access may not be available when using proprietary or externally hosted LLM agents.

Our proposed gateway instead aims to evaluate observable information available at the MCP communication boundary, including the user request, tool metadata, invocation parameters, and interaction history.

MindGuard motivates our investigation of decision-related anomalies, but we do not propose to reproduce its internal attention-based graph mechanism.

Reference: [6]

## 2.6 IPIGuard: Tool Dependency Graph-Based Protection

Research problem

Indirect prompt injection occurs when malicious instructions embedded in external data influence an LLM agent’s behavior.

Even when an agent is performing a legitimate task, untrusted tool responses may cause it to invoke additional tools or perform actions outside the user’s original intention.

Proposed approach

An et al. propose IPIGuard, which models an agent’s intended task execution as a Tool Dependency Graph (TDG).

The framework separates action planning from interactions with untrusted external content. Tool execution is constrained by the planned dependency structure, reducing the possibility that injected instructions trigger unauthorized tool calls.

Evaluation and findings

The authors evaluate IPIGuard using the AgentDojo benchmark and report an improved balance between task effectiveness and resistance to indirect prompt injection.

Limitations and relevance

IPIGuard requires a structured execution-planning mechanism, which may not be directly compatible with every existing MCP client.

Our proposed approach focuses on enforcement at the MCP proxy boundary rather than replacing the agent’s planning architecture.

However, IPIGuard provides an important conceptual foundation: a tool invocation should be consistent with the authorized task, not merely syntactically valid.

Reference: [7]

# 3. Comparative Analysis

The reviewed studies address different parts of the MCP and LLM-agent security problem.

Study	Primary Focus	Main Approach	Relevance to Our Project
MCP-GUARD	Malicious instruction detection	Static, neural, and LLM-based layered detection	Multi-stage threat inspection
ShieldMCP	Runtime MCP security	Transparent proxy and bidirectional validation	Proxy architecture and response inspection
MCP Threat Modeling	Security risk identification	STRIDE and DREAD analysis	Trust boundaries and threat scenarios
MCPTox	Tool poisoning evaluation	Real-world MCP attack benchmark	Malicious tool test cases
MindGuard	Poisoned decision detection	Attention-based decision dependence graphs	Decision-level anomaly analysis
IPIGuard	Indirect prompt injection prevention	Tool Dependency Graph enforcement	Task-intent consistency

## 3.1 Key Observations

Layered defense is important. MCP-GUARD and ShieldMCP indicate that multiple inspection mechanisms can complement one another. Static rules can identify recognizable patterns, while semantic methods can examine more complex threats.

Tool metadata is a security-sensitive input. MCPTox and MindGuard demonstrate that tool poisoning can influence agent decisions before a malicious tool is executed. This motivates inspection during tool discovery, not only at invocation time.

Authorization and semantic safety are different concerns. A tool call may appear semantically reasonable but still violate an explicit permission policy. Conversely, a permitted tool may be invoked with parameters that do not match the user’s intention.

Runtime enforcement must consider performance. Proxy-based defenses introduce additional processing into tool interactions. Their practical usefulness depends on both security effectiveness and acceptable latency.

Existing approaches differ in their integration assumptions. Some inspect MCP traffic, while others require access to model internals or changes to the agent’s planning process. This distinction matters when designing a gateway intended to work with existing MCP clients and servers.

# 4. Research Gap

The reviewed literature provides substantial progress in detecting tool poisoning, preventing indirect prompt injection, and securing MCP communication.

However, the studies emphasize different security mechanisms, evaluation settings, and deployment assumptions. This creates an opportunity to investigate how complementary mechanisms behave when integrated into a single, independently deployed MCP gateway.

Our project focuses on four research questions:

RQ1 — Policy enforcement: How effectively can an MCP proxy enforce explicit RBAC/ABAC authorization policies before tool execution?

RQ2 — Semantic intent alignment: Can a low-latency local language model identify tool invocations that are inconsistent with the original user request while preserving legitimate task execution?

RQ3 — Integrated security inspection: How does combining tool metadata inspection, static checks, authorization, semantic analysis, and response filtering affect attack detection and false-positive rates?

RQ4 — Security-performance trade-off: What additional latency and throughput degradation result from these security controls, individually and in combination?

These questions define a proposed evaluation direction rather than a claim that no existing system provides similar functionality.

In particular, ShieldMCP already demonstrates a closely related proxy-based defense. A meaningful contribution from our project must therefore be established through a precise implementation comparison, reproducible experiments, and clearly identified differences in policy semantics or evaluation methodology.

# 5. Relevance to Our Proposed System

## 5.1 Proposed Architecture

Our system will place a security gateway between an MCP client and one or more MCP servers.

The gateway will inspect communication at three principal stages:

Tool discovery: Inspect tool metadata and descriptions before they are exposed to the agent.

Tool invocation: Evaluate tool-call permissions, suspicious parameter patterns, and semantic alignment with the original user request.

Tool response: Inspect returned content for malicious instructions and potential sensitive-data exposure before forwarding it to the client.

The proposed decision engine will combine the results of these checks to produce an ALLOW, BLOCK, or REVIEW outcome, according to defined policies.

## 5.2 Proposed Security Components

The system is planned to include:

* A bidirectional MCP proxy.
* Tool registration and metadata inspection.
* Zero-Trust RBAC/ABAC authorization.
* Regex-based and heuristic threat detection.
* Local-model semantic intent alignment.
* Tool response inspection and filtering.
* Cross-call anomaly monitoring.
* Security decision logging and human review.

These components represent the intended architecture. Their effectiveness and compatibility must be demonstrated experimentally.

##  5.3 Evaluation Plan

A reproducible MCP environment will be developed with at least three benign tools and two malicious or poisoned tools.

The evaluation will consider attacks involving tool poisoning, indirect prompt injection, unauthorized tool invocation, and sensitive-data exfiltration.

Proposed metrics include:

* Attack Success Rate (ASR).
* Detection precision and recall.
* False-positive rate.
* Secret leakage rate.
* End-to-end tool-call latency.
* Throughput degradation.
* Legitimate task completion rate.

Where feasible, individual security modules will be disabled in controlled ablation experiments to estimate their contributions.

The applicability of existing benchmarks, including MCPTox, BIPIA, and Garak, will be investigated before selecting the final evaluation suite.

## 5.4 Expected Contribution

The expected contribution of this project is an experimentally evaluated integration of Zero-Trust policy enforcement and semantic security inspection at the MCP communication boundary.

The project will examine whether combining deterministic authorization rules with semantic intent analysis improves the security of tool-using agents, and what performance and usability costs accompany that combination.

The final contribution will be determined by the implemented system and measured results, rather than by architectural claims alone.

# 6. Conclusion

Research on MCP security demonstrates that tool-using LLM agents face threats that cannot be addressed solely through conventional input filtering or model-level safety mechanisms.

MCP-GUARD demonstrates layered detection, ShieldMCP provides a closely related runtime proxy architecture, MCPTox establishes realistic tool poisoning evaluation scenarios, MindGuard examines poisoned decisions, and IPIGuard constrains task execution to reduce indirect prompt injection. MCP threat modeling research provides a structured foundation for identifying risks and trust boundaries.

Building on these studies, our project proposes a Zero-Trust MCP Security Gateway that integrates authorization, static inspection, semantic intent alignment, response filtering, and auditable security decisions.

The central objective is to evaluate the effectiveness and performance of this integration under reproducible benign and malicious MCP scenarios.

# 7. References

[1] W. Xing et al., “MCP-Guard: A Multi-Stage Defense-in-Depth Framework for Securing Model Context Protocol in Agentic AI,” Findings of ACL, 2026. https://arxiv.org/abs/2508.10991

[2] S. Yergattikar, “Securing the Tool Layer: A Threat Taxonomy and Runtime Defense Framework for Model Context Protocol Deployments,” ACL Industry Track, 2026. https://doi.org/10.18653/v1/2026.acl-industry.58

[3] S. Yergattikar, “ShieldMCP: An Interactive System for Runtime Security of Model Context Protocol Tool Calls,” EMNLP System Demonstrations, 2026. https://doi.org/10.18653/2026.emnlp-demos.20

[4] C. Huang, X. Huang, N. P. Tran, and A. M. Fard, “Model Context Protocol Threat Modeling and Analysis of Vulnerabilities to Prompt Injection with Tool Poisoning,” Journal of Cybersecurity and Privacy, vol. 6, no. 3, article 84, 2026. https://doi.org/10.3390/jcp6030084

[5] Z. Wang et al., “MCPTox: A Benchmark for Tool Poisoning on Real-World MCP Servers,” Proceedings of AAAI, vol. 40, no. 42, pp. 35811–35819, 2026. https://doi.org/10.1609/aaai.v40i42.40895

[6] Z. Wang et al., “MindGuard: Tracking, Detecting, and Attributing MCP Tool Poisoning Attack via Decision Dependence Graph,” arXiv:2508.20412, 2025. https://arxiv.org/abs/2508.20412

[7] H. An et al., “IPIGuard: A Novel Tool Dependency Graph-Based Defense Against Indirect Prompt Injection in LLM Agents,” EMNLP, pp. 1023–1039, 2025. https://doi.org/10.18653/v1/2025.emnlp-main.53