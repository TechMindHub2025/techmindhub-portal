# December 23, 2026 • Engineering analysis

Original conceptual artwork generated as separate pairs using the built-in generator with each cover as the companion reference. No measured diagrams. Filenames, hashes and dimensions in the [release manifest](../releases/2026-12-23-six-systems-v1.json). Native wide covers and portrait explanations. Verify 352 and 260 px cards and centered 1200 × 630 previews before release.

## cloudflare-global-counter-lag

infrastructure · #426F94 / #EEF3F8 · Edge networks

Asynchronous edge counts can reduce distributed overload while leaving a burst window at the origin. Here is how to measure it.

Cover — Global Rate Limits. two widely separated edge outposts with asynchronous tick marks converging on one server, moody blue panoramic landscape.

Infographic — When counts travel. Local count • Shared updates • Local fallback. horizontal successive bands of a landscape reveal how outposts share delayed counts, bottom band shows an isolated outpost.

Alt text — Two edge sites share traffic observations across a landscape. Edge sites count locally, exchange updates and retain local enforcement during coordination failures.

Sources and limits in [article](../../src/content/posts/cloudflare-global-counter-lag.md) • https://blog.cloudflare.com/global-rate-limiting/

## cloud-sql-mysql-replica-readiness

infrastructure · #426F94 / #EEF3F8 · Cloud databases

Cloud SQL now supports blue-green upgrades with read pools and replicas. One distant reader can still hold up the writer transition.

Cover — The Last Replica. a balanced branching mobile of porcelain database cylinders with a single low hanging amber replica, strong negative space.

Infographic — Before switchover. Green primary only • Check every replica • Include read pools. vertical exploded view of a primary cylinder over a branching hierarchy of replicas and a pool, one amber leaf.

Alt text — A suspended database hierarchy highlights a single amber reader. A green primary stands apart from the existing reader hierarchy whose versions must be checked.

Sources and limits in [article](../../src/content/posts/cloud-sql-mysql-replica-readiness.md) • https://docs.cloud.google.com/sql/docs/release-notes • https://docs.cloud.google.com/sql/docs/mysql/about-blue-green-deployments

## ncc-ipv6-import-filters

infrastructure · #426F94 / #EEF3F8 · Hybrid networks

A small excluded range can disqualify a larger route in Google Cloud Network Connectivity Center. A worked example tests the import decision.

Cover — IPv6 Route Filters. overhead translucent nested blue rectangular sheets pass through a finely machined aperture, tiny amber corner.

Infographic — Which routes pass?. Inside include range • No excluded overlap • Import eligible. show a vertical sequence of nested translucent sheets fitted inside a frame, clearing an amber exclusion area.

Alt text — Nested transparent sheets pass through a metal frame. Import eligibility requires full inclusion and no overlap with an excluded range.

Sources and limits in [article](../../src/content/posts/ncc-ipv6-import-filters.md) • https://docs.cloud.google.com/network-connectivity/docs/network-connectivity-center/release-notes • https://docs.cloud.google.com/network-connectivity/docs/network-connectivity-center/concepts/spoke-filters-overview

## firehose-snowflake-exit

infrastructure · #426F94 / #EEF3F8 · Stream delivery

AWS has set two deadlines for the Snowflake destination. The producer type determines how to migrate and where to test recovery.

Cover — Changing Destinations. a single stream of luminous square records takes a new track at a railway switch, extreme low perspective.

Infographic — Rehearse the handoff. Copy a test stream • Match event IDs • Rehearse replay. top-down forked railway with matching square cargo on both tracks and a return loop, conceptual test plan.

Alt text — Luminous records follow a railway switch onto a new delivery path. A test stream branches for event ID comparison and replay testing.

Sources and limits in [article](../../src/content/posts/firehose-snowflake-exit.md) • https://aws.amazon.com/about-aws/whats-new/2026/12/aws-service-availability-updates/ • https://docs.aws.amazon.com/firehose/latest/dev/firehose-snowflake-end-of-support.html

## kubectl-kuberc-client-defaults

software · #80549E / #F5EFF8 · Developer tools

Stable kubectl preferences put confirmation prompts within reach. The recommended file can also change apply behavior for the same client.

Cover — Safer kubectl Defaults. large tactile purple confirmation key beneath a hinged transparent safety guard, macro side view.

Infographic — Preferences live locally. Opt in with kuberc • Confirm deletes • Check automation. open workstation vignette with guard, then separate automation machine with no guard, distinguish clients.

Alt text — A transparent guard protects a purple confirmation key. A workstation with a deletion prompt and a separate automation environment illustrate local preferences.

Sources and limits in [article](../../src/content/posts/kubectl-kuberc-client-defaults.md) • https://kubernetes.io/blog/2026/12/21/kubernetes-v1-38-kubectl-kuberc-stable/ • https://kubernetes.io/releases/

## bigquery-pipeline-lineage

software · #80549E / #F5EFF8 · Data engineering

BigQuery pipeline runs can succeed when catalog reporting fails. Trace one known table relationship to check the metadata path.

Cover — Missing Lineage. an intricate violet embroidered thread breaks between two paper data tables, bright still life.

Infographic — Trace one run. Enable reporting • Run a pipeline • Verify the link. vertical stitched path joining paper source and output tables through a loom with a final magnifier.

Alt text — A broken purple thread separates two tables. A thread links input and output tables through a pipeline and a magnified verification step.

Sources and limits in [article](../../src/content/posts/bigquery-pipeline-lineage.md) • https://docs.cloud.google.com/bigquery/docs/release-notes • https://docs.cloud.google.com/bigquery/docs/manage-pipelines
