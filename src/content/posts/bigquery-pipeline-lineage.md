---
title: "A Successful BigQuery Pipeline Can Leave a Gap in Lineage"
description: "BigQuery pipeline runs can succeed when catalog reporting fails. Trace one known table relationship to check the metadata path."
excerpt: "BigQuery pipeline runs can succeed when catalog reporting fails. Trace one known table relationship to check the metadata path."
pubDate: "2026-12-23T08:00:00Z"
status: "published"
canonical_id: "2026-12-23-bigquery-pipeline-lineage"
cover_card: "https://media.techmindhub.cc/posts/bigquery-pipeline-lineage-card-web-v1.webp"
cover_hero: "https://media.techmindhub.cc/posts/bigquery-pipeline-lineage-infographic-web-v1.webp"
cover_og: "https://media.techmindhub.cc/posts/bigquery-pipeline-lineage-og-web-v1.jpg"
card_alt: "A broken purple thread separates two tables."
cover_alt: "A thread links input and output tables through a pipeline and a magnified verification step."
domain: "software"
topic: "Data engineering"
tags: ["BigQuery", "DataLineage", "TechMindHub"]
source_url: "https://docs.cloud.google.com/bigquery/docs/release-notes"
---

A scheduled transformation finishes successfully. The destination table contains today's rows. An analyst opens the lineage graph to assess the impact of changing an upstream table and sees no connection. Treating the empty graph as evidence of independence would be a mistake.

In its [December 18, 2026 release notes](https://docs.cloud.google.com/bigquery/docs/release-notes), Google clarified that Knowledge Catalog lineage reporting for BigQuery pipelines is disabled by default. The reporting capability was announced on November 12. An existing pipeline can keep producing correct data while the catalog lacks the relationship an analyst expects.

## Two outcomes for one action

Google's [pipeline documentation](https://docs.cloud.google.com/bigquery/docs/manage-pipelines) defines the evidence at table level. An executed action can appear as a process linking the tables it read with the table it wrote. This reporting does not trace individual columns. A link from an orders table to a monthly report cannot establish that a particular customer field was copied into the report.

There is also a separate failure path. If the Data Lineage API is disabled, the execution identity lacks permission or a write quota is exhausted, reporting can fail while the pipeline continues. A dashboard built entirely from successful pipeline runs will miss that condition.

## Follow one known dependency

Choose a small action with an unambiguous source and destination. Record the fully qualified table names, the execution identity and the project in which the analyst views the graph. Check the Data Lineage API in both the pipeline and viewing projects. In the pipeline project, verify that the runtime identity has the Data Lineage Events Producer role. Google identifies this as the configured service account or, in its absence, the Dataform service agent.

Enable reporting in the pipeline's `workflow_settings.yaml`, preserving the rest of its configuration:

```yaml
lineage:
  enabled: true
```

Run the selected action and verify the output independently. Then inspect the catalog for the expected process and endpoints. An old link can make the graph look complete, so match the observation to the execution under review wherever the available metadata permits. Record unresolved timing separately from a confirmed reporting failure.

## Measure coverage with a denominator

For a recurring check, build a list of expected relationships from actions that actually executed. Count how many can be verified within the team's chosen observation window. Exclude skipped actions and flag ambiguous cases for review. This is a proposed operational measure, not a latency guarantee from Google.

When a link is missing, preserve the run identifier and check configuration, permissions and quota evidence before rerunning an expensive transformation. A rerun can reproduce the same metadata failure while adding another successful data job to the dashboard.
