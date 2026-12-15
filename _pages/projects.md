---
layout: page
title: research
permalink: /research/
description: Machine learning for security, from adaptive intrusion and malware detection to securing agentic AI.
nav: true
nav_order: 1
---

My research builds **machine learning systems that keep working as threats change**. Real security data shifts constantly: new attacks appear, benign behaviour drifts, labels are scarce or noisy, and classes are badly imbalanced. My work designs learning methods that hold up under these conditions, and increasingly asks how AI itself can be secured and put to work inside security operations.

<p class="text-muted">
Jump to:
<a href="#agentic">Agentic AI security &amp; AI for SOCs</a> ·
<a href="#nids">Adaptive network intrusion &amp; anomaly detection</a> ·
<a href="#malware">Malware detection under concept drift</a>
</p>

For the full, up-to-date list, see <a href="https://scholar.google.com/citations?user={{ site.scholar_userid }}" target="_blank" rel="noopener">Google Scholar</a>.

---

<h2 id="agentic">Agentic AI Security &amp; AI for Security Operations Centers <span class="badge badge-pill" style="background:var(--global-theme-color);color:#fff;font-size:0.5em;vertical-align:middle;">current focus</span></h2>

LLM-based agents now read email, browse the web, call tools and act on systems, which opens new attack surfaces such as prompt injection, tool misuse and unsafe autonomy. In parallel, Security Operations Centers are overwhelmed by alert volume. I study **how to secure agentic AI systems** and **how AI agents can safely automate SOC work**: detection, alert triage, investigation and response.

<p class="text-muted"><em>Work in progress. Publications coming soon.</em></p>

---

<h2 id="nids">Adaptive Network Intrusion &amp; Anomaly Detection</h2>

Network intrusion detectors trained once go stale as traffic and attacks evolve. My Ph.D. and follow-up work develop **continual learning** methods that learn new attacks without forgetting old ones, under **class imbalance**, **limited or noisy labels** and **open-world** conditions, and extend these ideas to anomaly detection in **O-RAN** deployments.

<div class="publications">
{% bibliography --query @*[area=nids] %}
</div>

---

<h2 id="malware">Malware Detection under Concept Drift</h2>

Malware families and benign apps change over time, so detectors degrade silently after deployment. I work on **drift-aware malware detection**: longitudinal benchmarks that measure the problem, semi-supervised and active learning that adapt on a small labelling budget, and **federated** detection for resource-constrained IoT devices.

<div class="publications">
{% bibliography --query @*[area=malware] %}
</div>
