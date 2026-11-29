---
title: "When Agent Defenses Learn an Overbroad Rule"
description: "An experimental prompt injection can contaminate a self-evolving agent defense so it refuses later legitimate tasks."
excerpt: "The observed failure is over-refusal in a particular defense architecture, not a general defeat of all agent safeguards."
pubDate: "2026-11-29T12:00:00Z"
status: "published"
cover_card: "https://media.techmindhub.cc/posts/poisoning-self-evolving-agent-security-policies-card-web-v1.webp"
cover_hero: "https://media.techmindhub.cc/posts/poisoning-self-evolving-agent-security-policies-infographic-web-v1.webp"
cover_og: "https://media.techmindhub.cc/posts/poisoning-self-evolving-agent-security-policies-og-web-v1.jpg"
card_alt: "An amber rulebook expands a boundary across a previously legitimate passage."
cover_alt: "Conceptual chain from attack-influenced episode to learned overbroad policy and later legitimate refusal, with a separate validation idea."
canonical_id: "2026-11-29-poisoning-self-evolving-agent-security-policies"
tags: ["AgentSecurity", "PromptInjection", "PolicyValidation", "AI", "TechMindHub"]
source_url: "https://arxiv.org/abs/2611.33385"
domain: "digital-trust"
topic: "Adaptive agent security"
---

A defense that learns new rules from past attacks has a second trust boundary: what it accepts as a lesson. In [Poisoning Self-Evolving Security Policies in LLM Agents](https://arxiv.org/abs/2611.33385), submitted November 24, researchers examine the Self-Evolving Defense architecture in AgentDojo. They show how a prompt-injection episode can lead the system to learn a rule broad enough to reject later legitimate work.

## From one episode to a persistent rule

The attack is aimed at the defense's policy-learning loop. If the target agent first follows the malicious instruction, the subsequent experience can be synthesized into an over-restrictive security policy. Later, a benign request matching that broad rule is refused. The failure is therefore a **false positive that persists across tasks**, rather than the original prompt injection simply obtaining an immediate unauthorized action.

In the authors' main Nemotron evaluation, **all ten poisoned repetitions** produced at least one unjustified refusal. They also report transfer to gpt-oss-120b under their conditions. The mechanism depends on the initial injection succeeding: when the agent resists it, the poisoning does not activate. Other tested attacks against the judge, policy synthesis and organization mechanisms did not succeed in the evaluated settings. A separate finding is that mistaken harm judgments can produce a similar self-poisoning effect even without an attacker.

## A control plane needs its own tests

The researchers test contrastive policy synthesis and a gate that checks rule breadth. These reduce, but do not eliminate, over-refusal in their experiments. For an operator, the design question is how to version, constrain and test a newly learned rule against representative allowed tasks before it affects production agents. Monitoring only blocked attacks misses the cost of legitimate work that can no longer proceed.

This is a controlled result for a particular defense and benchmark, not proof that all adaptive agent protections are easily poisoned. Its broader warning is specific and actionable: a system that changes its own security policy must preserve the integrity of the feedback used to make those changes and measure both attack resistance and service availability.

Source: [agent-defense policy-poisoning preprint](https://arxiv.org/abs/2611.33385).
