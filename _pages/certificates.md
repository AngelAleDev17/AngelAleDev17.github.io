---
layout: archive
title: "Certificates"
permalink: /certificates/
author_profile: true
---

{% include base_path %}

{% assign certificates = site.static_files | where_exp: "file", "file.path contains '/files/certificates/'" | where: "extname", ".pdf" | sort: "name" %}
{% if certificates.size > 0 %}
<ul>
{% for file in certificates %}
  <li><a href="{{ base_path }}{{ file.path | uri_escape }}">{{ file.basename | replace: "-", " " | replace: "_", " " }}</a></li>
{% endfor %}
</ul>
{% else %}
My certificates will be available here soon.
{% endif %}
