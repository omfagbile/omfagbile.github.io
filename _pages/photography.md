---
layout: page
permalink: /photography/
title: Photography
nav: true
nav_order: 3
---

A collection of my photographs.

{% assign photos = site.static_files | where_exp: "file", "file.path contains '/assets/img/photography/'" | sort: 'path' %}
<div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,250px),1fr));gap:1rem;align-items:start">
{% for photo in photos %}
{% if photo.extname == '.jpg' or photo.extname == '.jpeg' or photo.extname == '.png' or photo.extname == '.webp' %}
<a href="{{ photo.path | relative_url }}"><img src="{{ photo.path | relative_url }}" alt="{{ photo.basename | replace: '-', ' ' | escape }}" loading="lazy" style="width:100%;height:auto;display:block"></a>
{% endif %}
{% endfor %}
</div>
