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

<div class="publications">

{% bibliography %}

</div>


<!-- {% include bib_search.liquid %}

[Without AI assistance](/publications/){: onclick="document.getElementById('without-ai').scrollIntoView(); return false;"}
&nbsp;&nbsp; | &nbsp;&nbsp;
[With AI assistance](/publications/){: onclick="document.getElementById('with-ai').scrollIntoView(); return false;"}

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

-->
