---
title: CTF Archive
icon: fas fa-flag
order: 5
---

Earlier training notes are preserved here as an educational archive, separate from the [defensive engineering research]({{ '/research/' | relative_url }}). The original article URLs remain unchanged.

These materials concern authorized practice environments only. Do not apply testing techniques to systems without explicit permission.

{% assign platforms = 'HackTheBox,TryHackMe' | split: ',' %}
{% for platform in platforms %}
  {% assign notes = site.categories[platform] %}
  {% if notes and notes.size > 0 %}
<h2>{% if platform == 'HackTheBox' %}Hack The Box{% else %}TryHackMe{% endif %}</h2>
<ul>
  {% for post in notes %}
  <li><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a> <span class="text-muted">({{ post.date | date: "%B %Y" }})</span></li>
  {% endfor %}
</ul>
  {% endif %}
{% endfor %}
