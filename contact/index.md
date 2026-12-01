---
title: Contact
nav:
  order: 5
campus:
  - image: images/campus/hanasciencehall.jpg
    caption: Hana Science Hall
  - image: images/campus/inchon.jpg
    caption: Korea Univ.
  - image: images/campus/junggwang.jpg
    caption: Central Plaza
---

{% comment %}
원본: misl.korea.ac.kr/contact.php (2026-12-01 확인). 라벨(ADDRESS, PHONE, E-MAIL, SUBWAY, BUS, LINKS,
AT CAMPUS)과 문장은 원본 그대로입니다. 내용은 _includes/contact-block.html에 있습니다.
{% endcomment %}

# Contact

{% include contact-block.html %}

## At Campus

{% include photo-grid.html photos=page.campus %}
