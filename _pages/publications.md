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
  <button type="button" class="btn btn-link p-0"
    onclick="document.getElementById('without-ai').scrollIntoView({behavior: 'smooth'});">
    Without AI assistance
  </button>
  &nbsp; | &nbsp;
  <button type="button" class="btn btn-link p-0"
    onclick="document.getElementById('with-ai').scrollIntoView({behavior: 'smooth'});">
    With AI assistance
  </button>
</p>
<br>

**Without AI assistance**
{: #without-ai}

<div class="publications">
{% bibliography -f papers -q @*[ai_assisted!=true] %}
</div>

**With AI assistance**
{: #with-ai}

<div class="publications">
{% bibliography -f papers -q @*[ai_assisted=true] %}
</div>
