---
title: Projects
nav:
  order: 4
  tooltip: Research projects
---

# {% include icon.html icon="fa-solid fa-wrench" %}Projects

{% include section.html %}

## Ongoing Projects

{% include list.html component="card" data="projects" filter="group == 'ongoing'" style="small" %}

{% include section.html %}

## Completed Projects

{% include list.html component="card" data="projects" filter="group == 'completed'" style="small" %}
