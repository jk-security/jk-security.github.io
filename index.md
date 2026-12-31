---
layout: portfolio-home
title: "Technical Portfolio: Secure System Engineering"
introduction: >-
  Current technical work and deliberate upskilling across secure systems
  engineering, application security, distributed systems, cloud-native
  infrastructure, and governed AI-assisted development.
primary_action:
  label: Explore Projects
  route: /projects/
secondary_action:
  label: About the Technical Residency
  route: /about/#technical-residency
technical_decisions:
  - project: Member Portal
    title: Decrypt documents in the member’s browser
    summary: >-
      The captured response contained an encrypted envelope. The browser
      reported success, but I haven’t independently verified end-to-end decryption.
    route: /projects/mockco/member-portal/#key-decisions
  - project: Exposure Management Platform
    title: Keep the evidence behind the network map
    summary: >-
      NetMap stores each device’s observations separately from the graph.
      I can revise the mapping rules and rebuild the graph without
      collecting new data.
    route: /projects/vuln-checker/#how-netmap-builds-the-network-map
  - project: LogQ
    title: Keep agents running while the collector writes to disk
    summary: >-
      Agents send events without waiting for the collector to save them.
      This avoids storage delays, but a successful send cannot confirm
      that the event reached disk.
    route: /projects/agentic-development/logq/#key-decisions
residency:
  active_since: May 2026
  current_focus: Autonomous Organization Infrastructure
  current_focus_route: /projects/autonomous-organization-infrastructure/
  environment: Local VMs and Kubernetes
  status: Active
---

{% assign featured_projects = site.data.projects | where: "featured", true %}
{% assign standard_projects = site.data.projects | where: "featured", false %}

{% for project in featured_projects %}
  {% include project-card.html project=project %}
{% endfor %}

{% for project in standard_projects %}
  {% unless project.directory_only %}
    {% include project-card.html project=project %}
  {% endunless %}
{% endfor %}
