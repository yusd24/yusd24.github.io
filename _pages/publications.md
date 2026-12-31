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

<h5>**Without AI assistance**</h5>

<div class="publications">
{% bibliography -f papers -q @*[ai_assisted!=true] %}
</div>

<h5>**With AI assistance**</h5>

<div class="publications">
{% bibliography -f papers -q @*[ai_assisted=true] %}
</div>
