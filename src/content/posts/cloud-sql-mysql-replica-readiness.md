---
title: "The Last Replica Can Block a Cloud SQL MySQL Switchover"
description: "Cloud SQL now supports blue-green upgrades with read pools and replicas. One distant reader can still hold up the writer transition."
excerpt: "Cloud SQL now supports blue-green upgrades with read pools and replicas. One distant reader can still hold up the writer transition."
pubDate: "2026-12-23T12:00:00Z"
status: "published"
canonical_id: "2026-12-23-cloud-sql-mysql-replica-readiness"
cover_card: "https://media.techmindhub.cc/posts/cloud-sql-mysql-replica-readiness-card-web-v1.webp"
cover_hero: "https://media.techmindhub.cc/posts/cloud-sql-mysql-replica-readiness-infographic-web-v1.webp"
cover_og: "https://media.techmindhub.cc/posts/cloud-sql-mysql-replica-readiness-og-web-v1.jpg"
card_alt: "A suspended database hierarchy highlights a single amber reader."
cover_alt: "A green primary stands apart from the existing reader hierarchy whose versions must be checked."
domain: "infrastructure"
topic: "Cloud databases"
tags: ["MySQL", "CloudSQL", "TechMindHub"]
source_url: "https://docs.cloud.google.com/sql/docs/release-notes"
---

The primary has passed the upgrade rehearsal. A reporting replica in another region still runs an earlier minor version. That single reader can decide whether a Cloud SQL for MySQL deployment can switch over, even when no customer writes go to it.

On [December 18, 2026](https://docs.cloud.google.com/sql/docs/release-notes), Google announced support for blue-green deployments on MySQL instances with read replicas and read pools. The [deployment guide](https://docs.cloud.google.com/sql/docs/mysql/about-blue-green-deployments) describes an important asymmetry. Cloud SQL builds a green copy of the primary. The existing read fleet continues serving against blue until the switch.

## What staging actually exercises

Logical replication keeps the staging primary synchronized as changes arrive. A compatibility test against green can exercise the proposed database version and the queries a reader would issue. It cannot reproduce the live distribution of connections across a read pool or the lag of a distant downstream replica. Those systems are still attached to production.

This matters when choosing an upgrade sequence. Every replica in the live hierarchy must be at least as new as the target, down to the minor version within a major release. The check includes cascades, cross-region readers and read pools. Cloud SQL does not perform those reader upgrades on the operator's behalf. Adding a read replica to green also prevents switchover.

The service revisits the hierarchy when an operator describes the deployment and when switching starts. A reader provisioned after the rehearsal can invalidate the earlier result. An unverifiable version can block progress just as an older one can. A deployment in `SWITCHOVER_NOT_READY` therefore warrants an inventory check alongside investigation of replication health.

## A runbook for two different transitions

First, draw the actual reader tree and record the observed version and application owner for each branch. Plan reader upgrades with enough remaining capacity to serve traffic. Exercise representative reads on upgraded readers while blue is still primary. This intermediate combination has to work in production before the final writer change.

Create the deployment through the Admin API, gcloud or Terraform. Google excludes console creation for a primary with readers, though the console can manage the deployment afterward. Recheck the inventory close to the switch and account for any provisioning automation that could change it.

At switchover the existing readers attach to the promoted primary and retain their connection identifiers. The former primary is left without readers. A healthy DNS lookup consequently says little about replication progress. Our acceptance test would write a uniquely identifiable record through the production writer and measure when each relevant read path returns it. Compare those delays with the application's consistency requirements before declaring the migration complete.
