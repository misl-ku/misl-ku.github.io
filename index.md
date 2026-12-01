---
---

# Molecular Imaging Systems Laboratory

Department of Bio-convergence Engineering<br>
Department of Bio Engineering<br>
School of Biomedical Engineering, Korea University

{% include section.html size="wide" %}

{%
  include figure.html
  image="images/photos/sliding_img_2604.jpg"
  caption="2026 Lab members"
%}

{% include section.html %}

## About our lab

{% capture text %}
Medical imaging such as X-ray and computed tomography (CT) provides us with the ability to look into a subject (human or animal) in-vivo for analysis (preclinical/clinical research and diagnosis of diseases) and medical intervention (treatment).

Molecular imaging is a branch of medical imaging that uses techniques to provide visual representations (images) of fundamental molecular pathways inside organisms for early detection and treatment of diseases and basic research.
Particularly, nuclear medicine – a field of study that uses scanners including positron emission tomography (PET) and single photon emission tomography (SPECT) – is the representative molecular imaging technique utilizing gamma radiation emitting bio-tracers to elucidate cellular and subcellular functions in the human body.
{% endcapture %}

{%
  include feature.html
  image="images/photos/sliding_img_2307.jpg"
  text=text
%}

## At MISL

{% capture text %}
The Molecular Imaging Systems Laboratory (MISL) was set up on March 2015 with the aim to research on technologies pertaining to radiation detectors and medical imaging systems (with focus on nuclear medicine and x-ray instrumentation) through fundamental research, active collaborations with various institutions and technology transfer to the industry.
{% endcapture %}

{%
  include feature.html
  image="images/photos/hanasciencehall.jpg"
  text=text
  flip=true
%}

{% include section.html %}

## In memoriam

{% include figure.html image="images/photos/chrysanthemum.jpg" width="300px" %}

**Commemorate**

It is with profound sadness that we share the tragic new that Dr. Pratiwi Eva, an alumni of this lab, passed on from COVID-19 related complications in Indonesia on 24 August 2021.
She was with us from 2014 to 2020 during her MS/Ph.D period, during which showered us with kindness and positiveness.
Although we are unable bid her farewell, Eva will be sorely missed.
Please pray for her and her family.

"Goodbyes are not forever. Goodbyes are not the end. They simply mean We'll miss you, until we meet again - anonymous."

{% include section.html %}

{%
  include feature.html
  image="images/photos/sliding_img1.png"
  link="research"
  title="Our Research"
  text="Radiation detectors and medical imaging systems, with focus on nuclear medicine and x-ray instrumentation."
%}

{%
  include feature.html
  image="images/photos/sliding_img_2405_cut.jpg"
  link="team"
  title="Our Team"
  text="Meet the MISL people."
  flip=true
%}

{%
  include feature.html
  image="images/photos/sliding_img4.png"
  link="research/publications"
  title="Publications"
  text="See our publications."
%}

{% include section.html %}

## Gallery

{% include figure.html image="images/photos/sliding_img_2405_cut.jpg" caption="2024 Lab members" %}
{% include figure.html image="images/photos/sliding_img_2307_cut.jpg" caption="2023 Lab members" %}
{% include figure.html image="images/photos/sliding_img_new1.jpg" caption="2020 Lab members" %}
{% include figure.html image="images/photos/sliding_img_new2.jpg" caption="2020 Lab members" %}
{% include figure.html image="images/photos/sliding_img1.png" caption="Intel FPGA Joint Lab" %}
{% include figure.html image="images/photos/sliding_img2.png" caption="2017 Lab members" %}
{% include figure.html image="images/photos/sliding_img3.jpg" caption="Lab presentation for highschool students" %}
{% include figure.html image="images/photos/sliding_img4.png" caption="2018 IEEE NSS/MIC" %}

{% include section.html %}

## Latest news

{% comment %}
  list.html에는 개수 제한 옵션이 없습니다. filter="" 처럼 빈 문자열을 주면 글이 모두 빠지므로 filter를 아예 쓰지 않습니다.
  최근 글만 보이려면 예: filter="date.year >= 2024"
{% endcomment %}

{% include list.html data="posts" component="post-excerpt" %}
