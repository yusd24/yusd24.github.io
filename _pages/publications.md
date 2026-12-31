---
layout: page
permalink: /publications/
title: Publications
description: Publications by categories in reversed chronological order. 
nav: true
nav_order: 2
---

<!-- _pages/publications.md -->

<!-- Bibsearch Feature -->

{% include bib_search.liquid %}

<br>
<p>
  <a href="#without-ai"
     onclick="document.getElementById('without-ai').scrollIntoView({behavior: 'smooth'}); return false;">
    Without AI assistance
  </a>
  &nbsp; | &nbsp;
  <a href="#with-ai"
     onclick="document.getElementById('with-ai').scrollIntoView({behavior: 'smooth'}); return false;">
    With AI assistance
  </a>
</p>
<br>

**Without AI assistance**

<div class="publications">
{% bibliography -f papers -q @*[ai_assisted!=true] %}
</div>

**With AI assistance**

<div class="publications">
{% bibliography -f papers -q @*[ai_assisted=true] %}
</div>
