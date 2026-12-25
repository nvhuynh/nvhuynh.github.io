{% assign page_version = site.time | date: '%s' %}
{% for item in site.data.navigation %}
<a href="{{ item.url | relative_url }}?v={{ page_version }}"{% if page.nav_key == item.key %} aria-current="page"{% endif %}>{{ item.title }}</a>
{% endfor %}
