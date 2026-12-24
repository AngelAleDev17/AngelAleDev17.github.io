---
layout: archive
title: "Certificates"
permalink: /certificates/
author_profile: true
---

{% include base_path %}

{% assign certificates = site.static_files | where_exp: "file", "file.path contains '/files/certificates/'" | where: "extname", ".pdf" | sort: "name" | reverse %}
{% if certificates.size > 0 %}
<ul>
{% for file in certificates %}
  {% assign parts = file.basename | split: "-" %}
  {% assign title = file.basename %}
  {% if parts.size > 2 and parts[0].size == 4 and parts[1].size == 2 %}
    {% assign date_prefix = parts[0] | append: "-" | append: parts[1] | append: "-" %}
    {% assign title = file.basename | remove_first: date_prefix %}
  {% endif %}
  <li><a href="{{ base_path }}{{ file.path | uri_escape }}">{{ title | replace: "-", " " | replace: "_", " " }}</a></li>
{% endfor %}
</ul>
{% else %}
My certificates will be available here soon.
{% endif %}
