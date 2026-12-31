---
layout: page
title: Exposure Management Platform
subtitle: Inventory revisions and analyst overrides
permalink: /projects/vuln-checker/
description: >-
  How a field-level override preserves an analyst's correction while new
  inventory evidence arrives.
---

## What happens when a new import contradicts an analyst?

I designed the Exposure Management Platform to assess software inventory against known vulnerabilities. Analysts need to correct product names without losing the original evidence. I kept the latest import and the analyst's decision separate for each field.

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

The [Security Operations Platform](/projects/mockco/security-operations-platform/) shows how a receiving service decides which records to accept across a trust boundary.
