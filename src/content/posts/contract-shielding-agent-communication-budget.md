---
title: "Safe Multi-Agent Coordination Under a Finite Communication Budget"
description: "A research preprint proposes two-stage local shields that constrain broadcasts and physical actions under formal safety contracts."
excerpt: "Formal guarantees require the specified model, abstraction and compatible policies; they do not certify arbitrary agent deployments."
pubDate: "2026-12-02T06:00:00Z"
status: "published"
cover_card: "https://media.techmindhub.cc/posts/contract-shielding-agent-communication-budget-card-web-v1.webp"
cover_hero: "https://media.techmindhub.cc/posts/contract-shielding-agent-communication-budget-infographic-web-v1.webp"
cover_og: "https://media.techmindhub.cc/posts/contract-shielding-agent-communication-budget-og-web-v1.jpg"
card_alt: "Three agents coordinate through sparse, bounded signals inside a protected workspace."
cover_alt: "A conceptual two-phase shield checks messages, the shared budget and actions before continuation."
canonical_id: "2026-12-02-contract-shielding-agent-communication-budget"
tags: ["MultiAgentSystems", "FormalMethods", "SafetyShielding", "Communication", "TechMindHub"]
source_url: "https://arxiv.org/abs/2612.00538"
domain: "ai"
topic: "Multi-agent safety"
---

A team of autonomous agents cannot assume every member sees the full state of its environment. Broadcasting every observation might improve coordination, but communication itself can be limited. The [Contract-enabled Communication preprint](https://arxiv.org/abs/2612.00538), submitted November 30, studies this problem in cooperative decentralized partially observable Markov decision processes with a shared infinite-horizon safety objective and a strict team communication budget.

Its proposed **communication-aware contract shielding** works in two phases. A decentralized shield first masks independently chosen broadcasts so that the combinations allowed by each agent still respect the common budget and leave a safe continuation. After communication, the shield masks physical actions according to an episode-selected assume-guarantee contract. Each agent uses a finite summary of its own local history; the public communication and selected contract allow the team to track the remaining budget.

## Safety needs an information model

The key issue is compositionality. A locally sensible message or action can become unsafe in combination with other agents’ choices. The contract specifies obligations that make independently filtered choices compatible under the modeled environment. The authors characterize when a finite shield can preserve optimal safe return and quantify worst-case token usage for shielded policies using that finite memory.

Their experiments compare **18 algorithmic variants across seven communication-sensitive environments with up to ten agents**. This is evidence for the proposed approach within those benchmarks. The formal soundness claim is conditional: the abstraction must correctly represent the environment in the required sense, and deployed policies must obey the certified masks. If an agent’s sensors, transition model or communication assumptions fail in the real system, the theorem cannot simply be imported as an operational guarantee.

This research addresses learned multi-agent reinforcement-learning policies and formal shields. It does **not** demonstrate that arbitrary LLM agents are safe merely because they exchange fewer messages. A realistic deployment would need a defensible state abstraction, explicit safety specification, runtime enforcement and testing of failures in communication and sensing.

Source: [Contract-enabled Communication research preprint](https://arxiv.org/abs/2612.00538).
