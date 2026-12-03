---
layout: page
title: Publications
permalink: /publications/
nav: true
nav_order: 2
---

<link rel="stylesheet" href="{{ '/assets/css/publication-numbering.css' | relative_url }}">

{% include bib_search.liquid %}

## Journal articles

<div class="publications numbered-publications">
  {% bibliography --query @article %}
</div>
