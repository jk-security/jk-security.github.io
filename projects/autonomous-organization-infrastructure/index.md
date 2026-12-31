---
layout: page
title: Autonomous Organization Infrastructure
status: Active
permalink: /projects/autonomous-organization-infrastructure/
description: >-
  Testing delegation, workload isolation and recovery for persistent AI agents on Kubernetes.
---

I’m building a local Kubernetes environment where AI agents can delegate tasks, keep a record of their work and resume after an interruption.

## What happens when a worker restarts?

A worker can stop after it starts a task but before it reports the result. I keep the task queue and event history on persistent storage so a replacement worker can determine what happened before continuing.

## What the lab demonstrated

The lab tests covered task delegation, recovery after a VM reboot and isolation of storage and network access. Two simulated departments also shared a gateway for model requests. That test used synthetic workloads. Supervised live inference is a separate step.

I set the architecture and acceptance criteria. Coding agents wrote most of the software and tests.
