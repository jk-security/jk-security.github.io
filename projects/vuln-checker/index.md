---
layout: page
title: Exposure Management Platform
subtitle: NetMap and Software Matching
status: Active
toc: true
permalink: /projects/vuln-checker/
description: >-
  Mapping network interfaces and matching installed software to known
  vulnerabilities when devices report at different times.
---

I’m building two modules to help analysts assess exposure.

- **NetMap** uses device reports to build a network map.
- **Software Matching** checks installed products and versions against known vulnerabilities.

The harder question is how long to trust an assessment when devices report at different times.

{% include page-toc.html %}

## NetMap

A PowerShell script for Windows and a Python script for Linux collect local interface details, IP addresses, routes and neighbor tables. I plan to package these scripts as endpoint agents.

### Testing with synthetic networks

The simulator generates repeatable snapshots for 10 to 1,000 devices, including workstations, servers and network appliances. I can vary the topology, change addresses and simulate missed reports. The same pipeline processes simulated and collected snapshots.

A lab run with **36 simulated devices** produced 46 interfaces and four network prefixes. Replaying the inputs added no duplicate observations or relationships.

{% include evidence-figure.html
   src="/assets/images/netmap/overview.png"
   link="/assets/images/netmap/overview.png"
   alt="Neo4j graph showing 36 simulated devices linked through 46 interfaces to four inferred network prefixes"
   caption="Blue nodes represent devices, teal nodes represent interfaces and red nodes represent network prefixes."
%}

### How the graph represents one device

NetMap links reporting devices to their interfaces and infers network prefixes from their addresses. I keep the original snapshots in an append-only event log so I can revise the mapping rules and rebuild the Neo4j graph.

{% include evidence-figure.html
   src="/assets/images/netmap/one-asset.png"
   link="/assets/images/netmap/one-asset.png"
   alt="Neo4j graph of a simulated server with eth0 on 10.0.0.0/20 and br-syn1 on 10.0.48.0/20"
   caption="One simulated server has interfaces on two networks. The graph alone can’t tell us whether the server forwards traffic between them."
%}

## Software Matching

The matcher checks vendor, product and version against the criteria in a CVE record. A similar product name alone can’t establish that an installation is affected.

One synthetic advisory covers versions from 1.0 up to, but excluding, 2.0. The matcher flags version 1.5 as affected and 2.0 as unaffected. When the installed version is missing, the result stays **unresolved**.

## Data freshness

A device stops reporting. Did it leave the network, or did collection fail?

NetMap records when each network attachment was last observed. A late report can’t overwrite newer properties. The graph still retains old attachments. I’m working out when to retire them.

Software Matching tracks which inventory, CVE records and analyst decisions each assessment used. If those inputs change, it marks the result out of date until an analyst runs a new assessment.

I set the architecture and acceptance criteria. Coding agents write most of the software and automated tests.
