---
title: Team
nav:
  order: 3
  tooltip: About our team
---

# {% include icon.html icon="fa-solid fa-users" %}Team

Group members, from undergraduates to Ph.D. students, have diverse academic background, ranging from Biomedical Engineering, radiologic science, Electronic Engineering to Computer Science.

**Hardware Team**: Medical imaging instrumentations such as ultrasonic detectors, ASIC front-end electronics, scintillation crystals and radiation detectors.

**Software Team**: Signal processing, Monte Carlo simulation and imaging reconstruction.

**Crystal Growth Team**: Growth and search for new inorganic single crystal scintillators for nuclear medicine and radiation detectors.

{% include section.html %}

## Professor

{% include list.html data="members" component="portrait" filter="role == 'principal-investigator'" %}

## Research Professors

{% include list.html data="members" component="portrait" filter="role == 'research-professor' and group != 'alum'" %}

## Students

{% include list.html data="members" component="portrait" filter="role == 'integrated' and group != 'alum'" %}
{% include list.html data="members" component="portrait" filter="role == 'phd' and group != 'alum'" %}
{% include list.html data="members" component="portrait" filter="role == 'ms' and group != 'alum'" %}

{% include section.html %}

## Alumni

{% include list.html data="members" component="portrait" filter="role == 'phd' and group == 'alum'" %}
{% include list.html data="members" component="portrait" filter="role == 'ms' and group == 'alum'" %}

{% include section.html %}

## Group Photos

{% capture content %}
{% include figure.html image="images/photos/2026-lab-members.jpg" caption="Lab members 2026" %}
{% include figure.html image="images/photos/2024-karp-conference.jpg" caption="KARP Conference 2024" %}
{% include figure.html image="images/photos/2024-nss-mic-conference.jpg" caption="NSS/MIC Conference 2024" %}
{% include figure.html image="images/photos/2024-lab-members.jpg" caption="Lab members 2024" %}
{% include figure.html image="images/photos/2023-lab-members.jpg" caption="Lab members 2023" %}
{% include figure.html image="images/photos/2022-karp-conference.jpg" caption="KARP Conference 2022" %}
{% include figure.html image="images/photos/2022-iworid-conference.jpg" caption="iWORiD Conference 2022" %}
{% include figure.html image="images/photos/2019-kns-conference.jpg" caption="KNS Conference 2019" %}
{% include figure.html image="images/photos/2019-kosombe-conference.jpg" caption="KOSOMBE Conference 2019" %}
{% include figure.html image="images/photos/2018-nss-mic-conference.jpg" caption="NSS/MIC Conference 2018" %}
{% include figure.html image="images/photos/2017-iworid.jpg" caption="iWoRiD 2017" %}
{% include figure.html image="images/photos/lab-members-1.jpg" caption="Lab members" %}
{% include figure.html image="images/photos/lab-members-2.jpg" caption="Lab members" %}
{% include figure.html image="images/photos/2016-nss-mic-conference-1.jpg" caption="NSS/MIC Conference 2016" %}
{% include figure.html image="images/photos/2016-nss-mic-conference-2.jpg" caption="NSS/MIC Conference 2016" %}
{% include figure.html image="images/photos/2016-nss-mic-conference-3.jpg" caption="NSS/MIC Conference 2016" %}
{% include figure.html image="images/photos/2016-nss-mic-conference-4.jpg" caption="NSS/MIC Conference 2016" %}
{% include figure.html image="images/photos/2016-nss-mic-conference-5.jpg" caption="NSS/MIC Conference 2016" %}
{% endcapture %}

{% include grid.html style="square" content=content %}