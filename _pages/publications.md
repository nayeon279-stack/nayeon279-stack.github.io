---
layout: page
title: Publications
permalink: /publications/
nav: true
nav_order: 2
---

{% include bib_search.liquid %}

## Journal articles

<div class="publications">
  {% bibliography --query @article %}
</div>

## Conference abstracts

<div class="publications">
  {% bibliography --query @inproceedings %}
</div>
