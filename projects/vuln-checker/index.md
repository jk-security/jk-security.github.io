---
layout: page
title: Exposure Management Platform
subtitle: CVE matching and network mapping
permalink: /projects/vuln-checker/
description: >-
  Two modules in development match software to known vulnerabilities and
  map network relationships from endpoint observations.
---

I’m developing two modules to answer two questions. Which assets run software affected by a known vulnerability? Where do those assets sit on the network?

The design builds on my [Security Operations Platform](/projects/mockco/security-operations-platform/) work in MockCo, where analysts could trace a vulnerability finding back to the source inventory.

## How NetMap builds the network map

Windows and Linux agents report interfaces, IP addresses, routes and nearby devices. NetMap combines those observations into a graph in Neo4j. I keep the original snapshots so I can revise the rules for connecting devices and rebuild the map without collecting the data again.

The lab pipeline has loaded a simulated network into Neo4j. It runs in discrete steps.

## How CVE matching uses inventory

The matcher compares software inventory with the affected products and versions listed in CVE records. A product name can change between imports, so I kept the source record separate from an analyst’s correction.

| Event | Latest import | Name used for assessment |
|---|---|---|
| Initial import | Google Chrome | Google Chrome |
| Analyst edits the name | Google Chrome | Chrome |
| Next import | Chrome Browser | Chrome |
| Analyst releases the override | Chrome Browser | **Chrome Browser** |

The test checks both values after the second import. The analyst still sees “Chrome.” Releasing the override restores “Chrome Browser” without another import.

## Why I deferred Kubernetes packaging

I wanted to test each service independently before debugging deployment issues. For v0.2, I moved the lab to five native Python services built with FastAPI.

Software Inventory and CVE Inventory retain the source records. Matcher compares them. Decision Engine records recommendations and approvals. Each of these four services owns a database in one PostgreSQL cluster. The Web UI calls their APIs without database credentials.

I set the architecture and acceptance criteria. Coding agents wrote most of the code and automated tests.

**Lab status.** The example comes from `tests/test_revisions.py` in the v0.2 alpha (`next/v0.2`). The main branch remains at v0.1. Checks against existing lab data and host network access are pending. A separate preview used archived records. Live provider intake remains unverified.
