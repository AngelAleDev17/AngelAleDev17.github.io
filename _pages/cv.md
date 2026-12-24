---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

{% assign cv = site.static_files | where: "path", "/files/cv.pdf" | first %}
{% if cv %}
[Download my CV (PDF)]({{ base_path }}/files/cv.pdf){: .btn .btn--primary}

<iframe src="{{ base_path }}/files/cv.pdf" title="CV" width="100%" height="800"></iframe>
{% else %}
My CV will be available here soon.
{% endif %}
