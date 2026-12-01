---
layout: page
title: Projects
permalink: /projects/
description: Our lab specialises in leveraging statistical machine learning and Bayesian statistics across diverse fields, with a strong focus on clinical and environmental AI applications. 
  We are dedicated to pioneering innovative machine learning techniques and creating impactful solutions to address critical challenges in dentistry and oral health, biodiversity, and computational statistics. 
nav: true
nav_order: 3
display_categories: [Projects]
horizontal: false
---

## Currently funded projects

- **[Horizon Europe](https://cordis.europa.eu/project/id/101286740)**, _[BioFACTORy: fully automated cell and tissue-engineered bioimplant production for orocraniofacial regeneration](https://www.kcl.ac.uk/news/new-european-project-to-improve-bone-regenerative-therapy)_, €8.1M (King's share €1.05M), 2026 to 2030. King's PI: [Yunpeng Li](https://yunpengli.ac/).
- **[The MPS Foundation](https://www.thempsfoundation.org/)**, _[Trustworthy AI-supported dental record self-auditing and risk mitigation](https://www.thempsfoundation.org/our-research/article/ai-supported-dental-record-self-auditing)_, £199K, 2026 to 2027. PI: [Yunpeng Li](https://yunpengli.ac/), [Owen Addison](https://www.kcl.ac.uk/people/owen-addison).
- **[NERC Innovation in Environmental Monitoring](https://www.ukri.org/news/uk-invests-in-monitoring-of-natural-environment/)**, _[HumBug II: enabling large-scale acoustic monitoring for invasive insect species](https://humbug.ox.ac.uk/the-humbug-ii-project)_, £599K, 2024 to 2027. PI: [Yunpeng Li](https://yunpengli.ac/).
- **[Innovate UK Growth Catalyst Investor Partnerships](https://www.kcl.ac.uk/news/university-spin-out-becertain-raises-1.7-million-to-bring-clinical-grade-ai-to-dental-diagnostics)**, £700K, 2026 to 2027. PI: [Yunpeng Li](https://yunpengli.ac/), [Owen Addison](https://www.kcl.ac.uk/people/owen-addison), [Yongxin Yang](https://scholar.google.com/citations?user=F7PtrL8AAAAJ&hl=en).

## Past funded projects

- **[NIHR Invention for Innovation (i4i) Product Development Award](https://fundingawards.nihr.ac.uk/award/NIHR204566)**, _[Development and pre-market evaluation of AI-assisted dental disease detection with radiography](https://www.kcl.ac.uk/news/dentists-could-soon-have-a-new-ai-co-pilot-to-detect-tooth-decay)_, £1.75M, 2023 to 2026. PI: [Yunpeng Li](https://yunpengli.ac/). Co-PI: [Owen Addison](https://www.kcl.ac.uk/people/owen-addison).

<!-- pages/projects.md -->
<div class="projects">
<h2 class="category" style="margin-top: 4rem; text-align: left;">Selected research topics</h2>
{% if site.enable_project_categories and page.display_categories %}
  <!-- Display categorized projects -->
  {% for category in page.display_categories %}
  <!-- uncomment to restore display category -->
  <!-- <a id="{{ category }}" href=".#{{ category }}">
    <h2 class="category">{{ category }}</h2>
  </a> -->
  {% assign categorized_projects = site.projects | where: "category", category %}
  {% assign sorted_projects = categorized_projects | sort: "importance" %}
  <!-- Generate cards for each project -->
  {% if page.horizontal %}
  <div class="container">
    <div class="row row-cols-1 row-cols-md-2">
    {% for project in sorted_projects %}
      {% include projects_horizontal.liquid %}
    {% endfor %}
    </div>
  </div>
  {% else %}
  <div class="row row-cols-1 row-cols-md-2">
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
  {% endif %}
  {% endfor %}

{% else %}

<!-- Display projects without categories -->

{% assign sorted_projects = site.projects | sort: "importance" %}

  <!-- Generate cards for each project -->

{% if page.horizontal %}

  <div class="container">
    <div class="row row-cols-1 row-cols-md-2">
    {% for project in sorted_projects %}
      {% include projects_horizontal.liquid %}
    {% endfor %}
    </div>
  </div>
  {% else %}
  <div class="row row-cols-1 row-cols-md-3">
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
  {% endif %}
{% endif %}
</div>
