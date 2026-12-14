<div align="center">

# PAXCORE4

### Deterministic Policy Enforcement and Decision Integrity Verification in AI-Driven Systems

**AITHERIX RESEARCH** · Research and Engineering

</div>

---

**Contents** · [Research problem](#11-context-of-the-research-problem) · [Inference and authorization](#12-separation-of-inference-and-authorization)

---

## 1. Introduction

### 1.1. Context of the Research Problem

Extending the functionality of language models to include interaction with external execution components represents a significant shift in the nature of the risks associated with artificial intelligence. 

Whereas the consequences of incorrect inference in systems restricted to content generation primarily concern the quality and reliability of the information produced, in agentic architectures the result of inference may initiate operations that modify the persistent state of the environment.

```mermaid
flowchart TD
    A[User or operational objective] --> B[AI model / agent]
    C[External context and data] --> B
    B --> D[Proposed tool call or action]
    D --> E[Application / tool interface]
    E --> F[External execution component]
    F --> G[(Persistent system state)]
    F -. Feedback .-> B
    classDef model fill:#173b49,stroke:#57a9b8,color:#ffffff
    classDef effect fill:#563b32,stroke:#bc927a,color:#ffffff
    class B,D model
    class G effect
```

*Figure 1. Representative interaction between an AI-driven component and operational infrastructure. Existing applications may incorporate additional authorization and validation mechanisms; the diagram isolates the causal path from inference to external effects rather than depicting a universal architecture.*

#### Two distinct categories of correctness

This shift necessitates a distinction between two categories of correctness: the semantic correctness of an action proposal and the procedural correctness of its authorization. 

The former concerns the suitability of an action in relation to the interpreted objective, whereas the latter concerns its compliance with applicable constraints, permissions and the state of the execution environment. 

> **Neither property logically entails the other.**

An action that is justified from the perspective of an operational objective may violate an applicable security policy, just as a formally admissible action need not achieve the intended outcome.

```mermaid
flowchart TD
    A[Proposed action] --> B[Semantic assessment]
    A --> C[Procedural assessment]
    B --> D[Is the action suitable for the objective?]
    C --> E[Is the action admissible under applicable constraints?]
    D --> F[Assessment of suitability]
    E --> G[Assessment of admissibility]
    classDef assessment fill:#173b49,stroke:#57a9b8,color:#ffffff
    class B,C assessment
```

*Figure 2. Conceptual distinction between semantic suitability and procedural admissibility. The two assessments concern different properties of the same proposed action; neither establishes the other.*

#### Research question

From the perspective of designing systems with heightened security requirements, the relevant question is therefore whether the admissibility of an operation can be determined without assuming the correctness of the process through which that operation was proposed.

PAXCORE4 addresses this problem at the level of system architecture, rather than through modification of the parameters of the generative model, restriction of its response space or intervention in the inference process.

---

### 1.2. Separation of Inference and Authorization

The architecture under consideration is founded on the assumption that the component initiating an operation does not constitute an authoritative source of information regarding its admissibility. 

In particular, a statement within a model-generated response asserting that specific security conditions have been satisfied is not treated as equivalent to independent confirmation that those conditions have actually been met.

#### Formal model

| Symbol | Definition |
| :---: | :--- |
| $a$ | Action proposal |
| $e$ | Set of evidentiary data |
| $s$ | System state relevant to the operation under consideration |
| $\pi_v$ | Security policy at version $v$ |

The authorization process may be represented as the function:

$$
F_{\pi_v}(a,e,s)=(d,r)
$$

where

$$
d\in\{\mathrm{ALLOW},\mathrm{DENY}\}
$$

and $r$ denotes the reason for the decision derived from the applied policy.

#### Determinism

The determinism of the process thus defined is expressed by the requirement that equivalent input data, an identical state relevant to the evaluation, and the same policy version yield equivalent outcomes:

$$
x_1=x_2\implies F_{\pi_v}(x_1)=F_{\pi_v}(x_2)
$$

where $x=(a,e,s)$.

#### Determinism and policy correctness

> **This property does not imply the correctness of the policy itself.**

 A deterministic evaluation mechanism may consistently produce incorrect decisions if the policy applied does not correspond to the security requirements of the process under consideration.

The distinction between the determinism of the evaluation mechanism and the semantic correctness of the policy is of fundamental importance to the methodology employed in the evaluation of PAXCORE4.

---

*AITHERIX RESEARCH — Research. Knowledge. Progress.*
