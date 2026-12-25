---
layout: homepage
title: Selected Publications
permalink: /publications/
nav_key: publications
---

<p class="callout">For a full and up-to-date list of my publications, please see <a href="{{ site.google_scholar | escape }}" target="_blank" rel="noopener">my Google Scholar profile</a>.</p>

{% include books.md %}

<h2 id="publications">Selected Publications</h2>

<ol class="citation-list">
{% for item in site.data.publications.recent %}
  <li>{{ item.citation }}</li>
{% endfor %}
</ol>
