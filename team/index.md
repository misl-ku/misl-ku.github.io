---
title: Team
nav:
  order: 3
photos:
  - image: images/photos/2024-karp-conference.jpg
    caption: KARP Conference 2024
  - image: images/photos/2024-nss-mic-conference.jpg
    caption: NSS/MIC Conference 2024
  - image: images/photos/2024-lab-members.jpg
    caption: Lab members 2024
  - image: images/photos/2023-lab-members.jpg
    caption: Lab members 2023
  - image: images/photos/2022-karp-conference.jpg
    caption: KARP Conference 2022
  - image: images/photos/2022-iworid-conference.jpg
    caption: iWORiD Conference 2022
  - image: images/photos/2019-kns-conference.jpg
    caption: KNS Conference 2019
  - image: images/photos/2019-kosombe-conference.jpg
    caption: KOSOMBE Conference 2019
  - image: images/photos/2018-nss-mic-conference.jpg
    caption: NSS/MIC Conference 2018
  - image: images/photos/2017-iworid.jpg
    caption: iWoRiD 2017
  - image: images/photos/lab-members-1.jpg
    caption: Lab members
  - image: images/photos/lab-members-2.jpg
    caption: Lab members
  - image: images/photos/2016-nss-mic-conference-1.jpg
    caption: NSS/MIC Conference 2016
  - image: images/photos/2016-nss-mic-conference-2.jpg
    caption: NSS/MIC Conference 2016
  - image: images/photos/2016-nss-mic-conference-3.jpg
    caption: NSS/MIC Conference 2016
  - image: images/photos/2016-nss-mic-conference-4.jpg
    caption: NSS/MIC Conference 2016
  - image: images/photos/2016-nss-mic-conference-5.jpg
    caption: NSS/MIC Conference 2016
---

{% comment %}
원본: misl.korea.ac.kr/people.php (2026-12-01 확인). 제목·라벨·문장은 원본 그대로입니다.
구성원 정보는 _members/*.md (position, order, degree, year, current 등)에 있습니다.
{% endcomment %}

# Team

<p class="pg-lead">Group members, from undergraduates to Ph.D. students, have diverse academic background, ranging from Biomedical Engineering, radiologic science, Electronic Engineering to Computer Science.</p>

<figure class="tm-cover">
<img src="{{ 'images/photos/2026-lab-members.jpg' | relative_url }}" alt="Lab members 2026">
<figcaption>Lab members 2026</figcaption>
</figure>

<div class="tm-teams">
<div class="tm-team"><p class="tm-team-label">Hardware Team</p><p class="tm-team-text">Medical imaging instrumentations such as ultrasonic detectors, ASIC front-end electronics, scintillation crystals and radiation detectors.</p></div>
<div class="tm-team"><p class="tm-team-label">Software Team</p><p class="tm-team-text">Signal processing, Monte Carlo simulation and imaging reconstruction.</p></div>
<div class="tm-team"><p class="tm-team-label">Crystal Growth Team</p><p class="tm-team-text">Growth and search for new inorganic single crystal scintillators for nuclear medicine and radiation detectors.</p></div>
</div>

## Professor

{% include member-hero.html %}

## Research Professor

{% include member-grid.html roles="research-professor" %}

## Student

### Ph.D. Students

{% include member-grid.html roles="integrated,phd" %}

### M.S. Students

{% include member-grid.html roles="ms" %}

## Alumni

### Ph.D.

{% include alumni-list.html roles="phd,integrated" %}

### M.S.

{% include alumni-list.html roles="ms" %}

## Group Photos

{% include photo-grid.html photos=page.photos %}
