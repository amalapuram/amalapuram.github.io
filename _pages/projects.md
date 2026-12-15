---
layout: page
title: research
permalink: /research/
description: "AI security: securing agentic AI, AI for security operations, and ML-based threat detection."
nav: true
nav_order: 1
---

My research is on **AI security**, with a current focus on **securing LLM-based agentic AI systems** and **using AI agents to strengthen security operations**. As LLM agents gain the ability to read untrusted content, call tools and act autonomously, they open new attack surfaces; at the same time, Security Operations Centers need automation that analysts can trust. I work on both sides: making agentic AI robust against attack, and building agentic systems that detect, investigate and respond to threats. This builds on my earlier work on machine learning for network intrusion and malware detection.

<p class="text-muted">
Jump to:
<a href="#agentic">Agentic AI security &amp; AI for SOCs</a> ·
<a href="#nids">Adaptive network intrusion &amp; anomaly detection</a> ·
<a href="#malware">Malware detection under concept drift</a>
</p>

For the full, up-to-date list, see <a href="https://scholar.google.com/citations?user={{ site.scholar_userid }}" target="_blank" rel="noopener">Google Scholar</a>.

---

<h2 id="agentic">Agentic AI Security &amp; AI for Security Operations Centers <span class="badge badge-pill" style="background:var(--global-theme-color);color:#fff;font-size:0.5em;vertical-align:middle;">current focus</span></h2>

- **Security of LLM agents:** attacks on agentic AI systems, such as prompt injection, tool misuse and unsafe autonomous actions, and defenses that keep agents reliable when they process untrusted inputs.
- **Agentic AI for SOCs:** AI agents that assist analysts with alert triage, investigation and incident response, reducing alert fatigue while keeping humans in control.
- **Agentic network intrusion detection:** combining learned intrusion detectors with LLM agents that investigate, correlate and explain network alerts.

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
