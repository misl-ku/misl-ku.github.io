---
title: Contact
nav:
  order: 5
  tooltip: Email, address, and location
---

# {% include icon.html icon="fa-regular fa-envelope" %}Contact

{% include button.html type="email" text="Prof: jungyeol@korea.ac.kr" link="mailto:jungyeol@korea.ac.kr" %}
{% include button.html type="email" text="Lab: parkcs@korea.ac.kr" link="mailto:parkcs@korea.ac.kr" %}
{% include button.html type="phone" text="+82-2-940-2804" link="tel:+82-2-940-2804" %}
{% include button.html type="address" tooltip="Our location on Google Maps" link="https://www.google.com/maps/search/?api=1&query=Hana%20Science%20Hall%2C%20Korea%20University%2C%20145%20Anam-ro%2C%20Seongbuk-gu%2C%20Seoul%2002841%2C%20Korea" %}

{% include section.html %}

## Address

Hana Science Hall B-261 and B-263, Korea University, 145, Anam-ro, Seongbuk-gu, Seoul, 02841, Korea

서울시 성북구 안암로 145 고려대학교 하나과학관 B동 261호, 263호 우)02841

<!-- 원본 contact.php의 Google 지도 마커 좌표: 37.58605, 127.02574 (zoom 16, title "MISL") -->

## Directions

**Subway**
: Anam Station, Subway Line No.6, Exit 4
: 지하철6호선 안암역. 4번출구.

**Bus**
: Blue: 273
: Green: 2115, 1111

## Links

- [School of Biomedical Engineering](https://bmeng.korea.ac.kr/main/main.html)
- [College of Health Science](http://chs.korea.ac.kr)

{% include section.html %}

## At Campus

{% capture col1 %}
{% include figure.html image="images/campus/hanasciencehall.jpg" caption="Hana Science Hall" %}
{% endcapture %}

{% capture col2 %}
{% include figure.html image="images/campus/inchon.jpg" caption="Korea Univ." %}
{% endcapture %}

{% capture col3 %}
{% include figure.html image="images/campus/junggwang.jpg" caption="Central Plaza" %}
{% endcapture %}

{% include cols.html col1=col1 col2=col2 col3=col3 %}
