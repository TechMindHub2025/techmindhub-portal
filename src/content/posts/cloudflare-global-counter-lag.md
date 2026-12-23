---
title: "Cloudflare’s Global Rate Limit Still Makes a Local Decision"
description: "Asynchronous edge counts can reduce distributed overload while leaving a burst window at the origin. Here is how to measure it."
excerpt: "Asynchronous edge counts can reduce distributed overload while leaving a burst window at the origin. Here is how to measure it."
pubDate: "2026-12-23T13:00:00Z"
status: "published"
canonical_id: "2026-12-23-cloudflare-global-counter-lag"
cover_card: "https://media.techmindhub.cc/posts/cloudflare-global-counter-lag-card-web-v1.webp"
cover_hero: "https://media.techmindhub.cc/posts/cloudflare-global-counter-lag-infographic-web-v1.webp"
cover_og: "https://media.techmindhub.cc/posts/cloudflare-global-counter-lag-og-web-v1.jpg"
card_alt: "Two edge sites share traffic observations across a landscape."
cover_alt: "Edge sites count locally, exchange updates and retain local enforcement during coordination failures."
domain: "infrastructure"
topic: "Edge networks"
tags: ["RateLimiting", "EdgeComputing", "TechMindHub"]
source_url: "https://blog.cloudflare.com/global-rate-limiting/"
---

A checkout service can be overloaded while every edge location is obeying its local traffic rule. Imagine a merchant integration whose requests originate in several regions. The server sees one customer drawing on a shared pool of database connections. Each edge sees only a fraction of that customer's work.

Cloudflare described its [global rate limiting design on December 21, 2026](https://blog.cloudflare.com/global-rate-limiting/). The feature is in early access for Advanced Rate Limiting customers. The distinction that matters for capacity planning is where the decision happens. A request still gets a local decision, even when the rule uses observations from around the world.

## The gap between increments and decisions

Consider Cloudflare's example of a rule allowing ten requests in ten seconds. Six arrive in San Francisco and six in London under the same counting key. Both local counters stay below ten. Their sum reaches twelve. Once the combined count is visible, a location can act on activity that took place elsewhere.

The arithmetic establishes why sharing counts helps. It cannot tell us which request will be the first to be rejected. A location records local increments immediately and receives aggregated information asynchronously through a hierarchy. A burst can cross the threshold while updates are still travelling. The origin may already have accepted the work by the time the next decision reflects it.

Cloudflare retains local enforcement. If a single location reaches the threshold on its own, it can act without waiting. During a coordination failure the system falls back to local counting. That preserves a useful defense while reintroducing the distributed traffic pattern that motivated the feature.

## Size the margin at the origin

Our first test would hold the counting key, total volume and application operation constant. Send a controlled workload to a test service through one location, then distribute it across locations. Repeat once with a gradual increase and once with synchronized bursts. Record admitted requests at the origin alongside edge decisions, queue depth and connection wait time. Align observations by request ID so retries do not disappear into an average.

The revealing interval starts when aggregate demand exceeds the intended allowance and ends when admissions subside. Count how much work actually entered during that interval. A hundred inexpensive cache hits and a hundred database exports have different implications for the same threshold. If expensive requests dominate, separate their budget or limit concurrent execution where the resource is allocated.

Use the global rule to reduce sustained excess traffic across locations. Keep an independent admission check for a resource that cannot tolerate an extra allocation. A replication delay becomes a service incident only if the receiving system has nowhere to put the work.
