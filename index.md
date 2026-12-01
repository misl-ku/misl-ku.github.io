---
---

{% include section.html size="wide" %}

<div class="hero">
<h1 class="display">Molecular Imaging Systems Laboratory</h1>
<p class="hero-sub">Department of Bio-convergence Engineering<br>Department of Bio Engineering<br>School of Biomedical Engineering, Korea University</p>
<figure class="hero-photo">
<img src="{{ 'images/photos/sliding_img_2604.jpg' | relative_url }}" alt="" width="843" height="480">
<figcaption>2026 Lab members</figcaption>
</figure>
</div>

{% include section.html %}

<div class="statement">
<p class="eyebrow">At MISL</p>
<p class="statement-text">The Molecular Imaging Systems Laboratory (MISL) was set up on March 2015 with the aim to research on technologies pertaining to radiation detectors and medical imaging systems (with focus on nuclear medicine and x-ray instrumentation) through fundamental research, active collaborations with various institutions and technology transfer to the industry.</p>
</div>

{% include section.html %}

<div class="prose-narrow">
<h2>About our lab</h2>
<p>Medical imaging such as X-ray and computed tomography (CT) provides us with the ability to look into a subject (human or animal) in-vivo for analysis (preclinical/clinical research and diagnosis of diseases) and medical intervention (treatment).</p>
<p>Molecular imaging is a branch of medical imaging that uses techniques to provide visual representations (images) of fundamental molecular pathways inside organisms for early detection and treatment of diseases and basic research. Particularly, nuclear medicine – a field of study that uses scanners including positron emission tomography (PET) and single photon emission tomography (SPECT) – is the representative molecular imaging technique utilizing gamma radiation emitting bio-tracers to elucidate cellular and subcellular functions in the human body.</p>
</div>

{% include section.html %}

<div class="block">
<h2>Research</h2>
<div class="area-cards">
<a class="area-card" href="{{ 'research/' | relative_url }}#detectors">
<div class="area-card-media"><img src="{{ 'images/research/psd1.png' | relative_url }}" alt="" width="934" height="600" loading="lazy"></div>
<p class="area-card-title">Radiation detector, system design and applications</p>
</a>
<a class="area-card" href="{{ 'research/' | relative_url }}#asic">
<div class="area-card-media"><img src="{{ 'images/research/circuit-board.jpg' | relative_url }}" alt="" width="999" height="668" loading="lazy"></div>
<p class="area-card-title">Application specific integrated circuit (ASIC) front-end electronics (analog and mixed signal) for radiation detectors</p>
</a>
<a class="area-card" href="{{ 'research/' | relative_url }}#crystals">
<div class="area-card-media"><img src="{{ 'images/research/czochralski.png' | relative_url }}" alt="" width="571" height="568" loading="lazy"></div>
<p class="area-card-title">Growth and search for new inorganic single crystal scintillators for nuclear medicine and radiation detectors</p>
</a>
</div>
<p class="more"><a href="{{ 'research/' | relative_url }}">Research →</a></p>
</div>

{% include section.html size="wide" %}

<div class="filmstrip">
<figure><img src="{{ 'images/photos/sliding_img_2405_cut.jpg' | relative_url }}" alt="" width="2000" height="939" loading="lazy"><figcaption>2024 Lab members</figcaption></figure>
<figure><img src="{{ 'images/photos/sliding_img_2307_cut.jpg' | relative_url }}" alt="" width="1440" height="726" loading="lazy"><figcaption>2023 Lab members</figcaption></figure>
<figure><img src="{{ 'images/photos/sliding_img_new1.jpg' | relative_url }}" alt="" width="2000" height="1237" loading="lazy"><figcaption>2020 Lab members</figcaption></figure>
<figure><img src="{{ 'images/photos/sliding_img_new2.jpg' | relative_url }}" alt="" width="2000" height="1321" loading="lazy"><figcaption>2020 Lab members</figcaption></figure>
<figure><img src="{{ 'images/photos/sliding_img1.jpg' | relative_url }}" alt="" width="2000" height="1018" loading="lazy"><figcaption>Intel FPGA Joint Lab</figcaption></figure>
<figure><img src="{{ 'images/photos/sliding_img2.jpg' | relative_url }}" alt="" width="725" height="316" loading="lazy"><figcaption>2017 Lab members</figcaption></figure>
<figure><img src="{{ 'images/photos/sliding_img3.jpg' | relative_url }}" alt="" width="725" height="316" loading="lazy"><figcaption>Lab presentation for highschool students</figcaption></figure>
<figure><img src="{{ 'images/photos/sliding_img4.jpg' | relative_url }}" alt="" width="2000" height="888" loading="lazy"><figcaption>2018 IEEE NSS/MIC</figcaption></figure>
</div>

<p class="more filmstrip-more"><a href="{{ 'team/' | relative_url }}">Team →</a></p>

{% include section.html %}

<div class="block">
<h2>MISL News</h2>
<div class="news-rows">
{%- for post in site.posts limit:3 -%}
<a class="news-row" href="{{ post.link | default: post.url | relative_url }}"{% if post.link %} target="_blank" rel="noopener"{% endif %}><span class="news-date">{% if post.dates %}{{ post.dates }}{% else %}{{ post.date | date: "%Y.%m.%d" }}{% endif %}</span><span class="news-title">{{ post.title }}</span></a>
{%- endfor -%}
</div>
<p class="more"><a href="{{ 'blog/' | relative_url }}">News →</a></p>
</div>

{% include section.html bg="alt" %}

<div class="memorial">
<img src="{{ 'images/photos/chrysanthemum.jpg' | relative_url }}" alt="" width="700" height="467" loading="lazy">
<h2>Commemorate</h2>
<p>It is with profound sadness that we share the tragic new that Dr. Pratiwi Eva, an alumni of this lab, passed on from COVID-19 related complications in Indonesia on 24 August 2021. She was with us from 2014 to 2020 during her MS/Ph.D period, during which showered us with kindness and positiveness. Although we are unable bid her farewell, Eva will be sorely missed. Please pray for her and her family.</p>
<p class="memorial-quote">"Goodbyes are not forever. Goodbyes are not the end. They simply mean We'll miss you, until we meet again - anonymous."</p>
</div>
