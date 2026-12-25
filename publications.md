---
layout: homepage
title: Selected Publications
permalink: /publications/
nav_key: publications
---

{% include books.md %}

<h2 id="publications">Selected Publications</h2>

<p>A selection of my publications is listed below. Please see <a href="{{ site.google_scholar | escape }}" target="_blank" rel="noopener">my Google Scholar profile</a> for the complete and most up-to-date list.</p>

<ol class="citation-list">
{% for item in site.data.publications.recent %}
  <li>{{ item.citation }}</li>
{% endfor %}
</ol>
