---
layout: single
title: "CV"
permalink: /resume/
excerpt: "CV of Yifan Li, a UIUC MCS student focused on AI infrastructure, foundation model, efficient retrieval, and scalable model serving."
author_profile: true
redirect_from:
  - /cv/
---

**{{ site.name }}** · Master of Computer Science student at UIUC

I focus on AI infrastructure and machine learning systems, spanning foundation model training and optimization, efficient retrieval, and scalable model serving.

{% assign cv_path = '/files/cv.pdf' %}
{% assign cv_pdf = site.static_files | where: 'path', cv_path | first %}
{% if cv_pdf %}
<a class="btn" href="{{ cv_path | relative_url }}">View CV (PDF)</a>
{% else %}
<details>
  <summary class="btn">View CV (PDF)</summary>
  <p>Coming soon</p>
</details>
{% endif %}
