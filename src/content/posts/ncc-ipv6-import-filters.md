---
title: "Why an IPv6 Exclusion Can Remove an Entire Hybrid Route"
description: "A small excluded range can disqualify a larger route in Google Cloud Network Connectivity Center. A worked example tests the import decision."
excerpt: "A small excluded range can disqualify a larger route in Google Cloud Network Connectivity Center. A worked example tests the import decision."
pubDate: "2026-12-23T11:00:00Z"
status: "published"
canonical_id: "2026-12-23-ncc-ipv6-import-filters"
cover_card: "https://media.techmindhub.cc/posts/ncc-ipv6-import-filters-card-web-v1.webp"
cover_hero: "https://media.techmindhub.cc/posts/ncc-ipv6-import-filters-infographic-web-v1.webp"
cover_og: "https://media.techmindhub.cc/posts/ncc-ipv6-import-filters-og-web-v1.jpg"
card_alt: "Nested transparent sheets pass through a metal frame."
cover_alt: "Import eligibility requires full inclusion and no overlap with an excluded range."
domain: "infrastructure"
topic: "Hybrid networks"
tags: ["IPv6", "CloudNetworking", "TechMindHub"]
source_url: "https://docs.cloud.google.com/network-connectivity/docs/network-connectivity-center/release-notes"
---

A network team wants to import an IPv6 aggregate while keeping one small subnet out of a branch office. It adds the aggregate to an include list and the subnet to an exclude list. The entire aggregate disappears. Under Google Cloud's Network Connectivity Center import rules, that can be the expected result.

The [December 18, 2026 release note](https://docs.cloud.google.com/network-connectivity/docs/network-connectivity-center/release-notes) marks IPv6 dynamic route support for hybrid spoke include and exclude filters generally available. The [filter reference](https://docs.cloud.google.com/network-connectivity/docs/network-connectivity-center/concepts/spoke-filters-overview) still carries Preview wording in places and lists Router appliance spokes as IPv4-only. The example below uses the Cloud VPN hybrid spoke import case. Verify the exact spoke type when planning a rollout.

## The route is the unit of selection

For a candidate hub route, ask whether one include range contains the whole prefix. Then ask whether any exclusion intersects that prefix. An overlap at the second step disqualifies the route even if the excluded addresses occupy a very small fraction of it.

Take the documentation prefix `2001:db8:1200::/48` as both the offered route and the include range. Exclude `2001:db8:1200:7::/64`. The aggregate passes containment and fails the overlap check. The filter does not construct a collection of replacement routes covering the remainder.

Now consider a separately offered `2001:db8:1200:8::/64`. It lies inside the include range and misses the exclusion. It qualifies under these filters. The seventh subnet, if offered separately as `:7::/64` within the same aggregate, still fails. Changing what the hub offers can therefore change reachability without a single edit to the spoke policy.

## Test the shape of the advertisement

Our review would start with a dump of candidate hub prefixes. For each one, record its covering include range, the first overlapping exclusion and the expected import result. Compare that table against the spoke's actual imported routes. Repeat with the advertisements that a backup path would supply. A secondary path advertising only a summary could lose destinations that worked as more-specific routes on the primary path.

If the goal is to keep the summary reachable while restricting traffic to a subnet, evaluate packet filtering separately. If the goal is to withhold the route, model the additional prefixes required upstream and check route capacity before decomposing a summary. In either case, verify return routing and test permitted and restricted destinations independently. An import decision describes a control-plane outcome. End-to-end reachability requires more evidence.
