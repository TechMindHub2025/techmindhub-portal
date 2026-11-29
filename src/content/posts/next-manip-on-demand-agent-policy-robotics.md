---
title: "Next-Manip Lets a Robot Call an AI Agent Only When Needed"
description: "Next-Manip assigns routine manipulation to a learned policy and invokes a reasoning agent when task context demands it."
excerpt: "Physical tabletop trials support the design, but do not establish safety or reliability in open industrial environments."
pubDate: "2026-11-29T11:00:00Z"
status: "published"
cover_card: "https://media.techmindhub.cc/posts/next-manip-on-demand-agent-policy-robotics-card-web-v1.webp"
cover_hero: "https://media.techmindhub.cc/posts/next-manip-on-demand-agent-policy-robotics-infographic-web-v1.webp"
cover_og: "https://media.techmindhub.cc/posts/next-manip-on-demand-agent-policy-robotics-og-web-v1.jpg"
card_alt: "Conceptual robot hand moving an object with an occasional reasoning signal."
cover_alt: "Storyboard of routine control, change detection, on-demand agent reasoning and resumed execution."
canonical_id: "2026-11-29-next-manip-on-demand-agent-policy-robotics"
tags: ["RobotManipulation", "AgenticSystems", "AdaptiveInference", "PhysicalAI", "TechMindHub"]
source_url: "https://arxiv.org/abs/2611.32533"
domain: "robotics"
topic: "On-demand robot reasoning"
---

A learned robot policy can perform precise familiar motions efficiently, while a general-purpose AI agent may reason through unexpected conditions at greater inference cost. [Next-Manip](https://arxiv.org/abs/2611.32533), submitted November 24, combines those strengths by deciding when the agent is needed instead of running it at every decision point.

## A controller between two executors

The proposed **Agent Invocation Controller** is a lightweight classifier that selects between the manipulation policy and the reasoning agent using observations and task demands. A second component, **Task Dynamics Context**, compresses changes observed in example trajectories into references that help the controller and agent understand the task. The allocation decision is itself an engineering subsystem: invoking too often wastes time and compute, while invoking too late can leave the robot stuck or unsafe.

The authors tested two simulation benchmarks and four physical tabletop tasks on an xArm7 platform. In their physical comparison, the same underlying fine-tuned policy was used with and without collaboration; each method had **20 trials per task**. The paper reports average task success rising from **28.75% for policy-only execution to 77.50% with Next-Manip** across those four tasks. That is an author-reported result on a defined tabletop protocol, not a general success rate for arbitrary robots. The study also measures reduced agent inference use in its evaluated settings.

## Where the handoff becomes difficult

A task can change between observations. A controller must decide whether the policy can continue, whether the agent should replan and how to return control without an unsafe discontinuity. Real deployments would need explicit latency limits, failure detection, recovery behavior, collision avoidance and human oversight. Success on sorting and pickup tasks does not validate operation around people or at industrial scale.

The important architectural idea is selective computation. Use the efficient policy for routine fine control and reserve expensive reasoning for states that warrant it. The preprint offers evidence that such a handoff can improve selected manipulation tasks; it remains an experimental framework awaiting broader robustness and safety evaluation.

Source: [Next-Manip research preprint](https://arxiv.org/abs/2611.32533).
