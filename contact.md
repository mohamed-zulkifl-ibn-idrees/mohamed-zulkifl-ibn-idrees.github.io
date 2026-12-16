---
layout: default
title: Contact
permalink: /contact/
---
<h1 class="page-title">Contact</h1>
<div class="prose">
  <p>For comments, corrections or opportunities, reach me here.</p>
  <ul>
    {% if site.email != "" %}<li>Email: <a href="mailto:{{ site.email }}">{{ site.email }}</a></li>{% endif %}
    {% if site.linkedin != "" %}<li>LinkedIn: <a href="{{ site.linkedin }}">{{ site.linkedin }}</a></li>{% endif %}
  </ul>
</div>
